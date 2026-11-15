# WEP — Wired Equivalent Privacy (Deprecated)

> **Layer 2 · Data Link** | No fixed port | IEEE 802.11 (original 1997)

## What Is WEP?

WEP was the first security layer for 802.11 Wi-Fi, ratified in 1997. It aimed to match the confidentiality of a wired network. It uses RC4 stream cipher with a shared static key (40-bit or 104-bit). WEP is completely broken — attackers can recover the key in under a minute by collecting enough IV-bearing frames. All modern hardware and software replaced it with WPA, WPA2, and WPA3.

| Property | Value |
|----------|-------|
| Layer | Data Link (Layer 2) |
| Standard | IEEE 802.11 (1997) |
| Cipher | RC4 stream cipher |
| Key sizes | 40-bit or 104-bit (plus 24-bit IV) |
| IV length | 24 bits (reused after ~5000 frames) |
| Auth modes | Open System, Shared Key |
| Status | **Deprecated** — broken by design |
| Defined In | IEEE 802.11-1997, retired in 802.11-2012 |

---

## Network Simulation

![WEP Network Simulation](imgs/wep-simulation.gif)

Client and AP exchange 802.11 Probe, Auth, and Association frames. For Shared Key auth AP sends a cleartext challenge; client encrypts it with the WEP key and sends it back. Data frames carry a 24-bit IV prepended in plaintext, followed by RC4-ciphertext and a 4-byte ICV (CRC-32) integrity check.

## Sequence Diagram

![WEP Sequence Diagram](imgs/wep-sequence.png)

---

## Step-by-Step Walkthrough

### Step 1 · Probe and Association

Client locates the AP and requests to join:

```
Client → Broadcast:  Probe Request  (wildcard or target SSID)
AP     → Client:     Probe Response (SSID, BSSID, WEP capability bit set)
```

AP announces WEP in the RSN/Privacy bit of its beacon and probe response.

### Step 2 · Authentication

**Open System Authentication** (most common despite the name being misleading):

```
Client → AP:  Authentication Request  (Algorithm: Open System, Seq 1)
AP     → Client: Authentication Response (Seq 2, Status: 0x0000 = success)
```

No credential check at this stage — any client passes. The key is only verified once a data frame arrives with the wrong ICV.

**Shared Key Authentication** (less common, actually weaker):

```
Client → AP:  Authentication Request  (Algorithm: Shared Key, Seq 1)
AP     → Client: Challenge Text        (128 bytes plaintext, Seq 2)
Client → AP:  Encrypted Challenge      (RC4(IV, Key) XOR challenge, Seq 3)
AP     → Client: Authentication OK     (Seq 4, Status: 0x0000)
```

Transmitting the same data in both cleartext and ciphertext exposes the RC4 keystream for that IV — giving attackers a known-plaintext window.

### Step 3 · Association

```
Client → AP:  Association Request  (SSID, supported rates, WEP capability)
AP     → Client: Association Response (AID, status 0x0000)
```

### Step 4 · WEP Frame Encryption

Each data frame encrypted with RC4:

```
Plaintext MSDU
  ↓
ICV = CRC32(MSDU)         ← 4-byte integrity check
Seed = IV (24-bit) + Key (40 or 104-bit)
Ciphertext = RC4(Seed) XOR (MSDU + ICV)

802.11 Frame:
[ MAC Header | IV (3 bytes) | Key ID (1 byte) | Ciphertext | FCS ]
```

The 24-bit IV is unique per frame but sent in plaintext. With only 2²⁴ (~16 million) possible IVs, busy networks exhaust the space in hours and start reusing them.

### Step 5 · Decryption at Receiver

```
Seed = IV (from frame header) + Pre-shared Key
Plaintext = RC4(Seed) XOR Ciphertext
Verify: CRC32(Plaintext) == ICV
```

If ICV mismatches, frame is silently dropped. No replay protection exists.

---

## Why WEP Fails

| Weakness | Detail |
|----------|--------|
| **IV reuse** | 24-bit IV space exhausted in hours on a busy AP; reused IVs reveal RC4 keystream relations |
| **Static key** | Same WEP key used for every frame, every device, indefinitely |
| **Weak ICV** | CRC-32 is linear and non-cryptographic; can be forged without knowing the key |
| **RC4 weak IVs** | Certain IV values leak key bytes — the original FMS/KoreK attack exploits this |
| **Known-plaintext leak** | Shared Key auth hands the attacker one full RC4 keystream block per auth |
| **No MIC** | No real message integrity code; bit-flip attacks modify ciphertext predictably |

**PTW attack (Pyshkin-Tews-Weinmann, 2007):** recovers a 104-bit key with ~40,000 captured frames (~1 minute on a loaded AP) using a statistical bias in RC4 that correlates IV bytes with key bytes.

---

## Deprecation Timeline

| Year | Event |
|------|-------|
| 1997 | WEP ratified in IEEE 802.11 |
| 2001 | FMS paper — RC4 weak IV attack published |
| 2003 | WPA introduced as emergency interim fix |
| 2004 | WPA2 (IEEE 802.11i) ratified — AES-CCMP replaces RC4 |
| 2007 | PTW attack — full key recovery in <1 minute |
| 2012 | WEP removed from IEEE 802.11 standard |
| 2014 | Wi-Fi Alliance stops certifying WEP devices |

---

## Security Considerations

| Issue | Why It Matters |
|-------|---------------|
| **Never use WEP** | Key recovery takes under a minute with passive capture; no active attack required |
| **Static key management** | No per-session keys — compromising one device exposes all traffic past and future |
| **No forward secrecy** | Capturing traffic today and cracking the key later decrypts all archived frames |
| **Upgrade path** | WPA2-Personal with a strong passphrase (20+ chars) is the minimum; WPA3-SAE preferred |

**Mitigation:** Replace any WEP AP immediately. Modern APs support WPA2 and WPA3 via firmware; consumer APs sold after 2006 universally support WPA2. If hardware cannot be upgraded, replace it.

---

*See also: [lesson-29-wifi-wpa2.md](lesson-29-wifi-wpa2.md) for WPA2, [lesson-30-wpa3.md](lesson-30-wpa3.md) for WPA3, [lesson-31-radius.md](lesson-31-radius.md) for 802.1X enterprise auth.*
