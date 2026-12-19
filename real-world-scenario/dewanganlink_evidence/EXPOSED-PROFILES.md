# Exposed Profiles — dewanganlink.in

> **Generated:** 2026-12-19 | **Source:** `api=ver_pproved_list` (single unauthenticated GET) | **Total:** 175 profiles

No last name field exists in the API response — only `firstname` is returned. No contact details (phone/email) are exposed either. The table below shows every field the endpoint hands to an unauthenticated visitor.

## Reproduction

```bash
curl -s "https://dewanganlink.in/matro/admin/plug/api/?api=ver_pproved_list" | jq '.data'
```

## Exposed Members

| # | UserID | First Name | Gender | Age | Marital Status | Gotra | Contact City | Location City | Education | Photo |
|---|--------|-----------|--------|-----|----------------|-------|-------------|---------------|-----------|-------|
| 1 | DL2525 | vikas | Male | 30 | Unmarried | Barabudhiya | Raipur | Raipur | B. Com | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2525/profile/profile_754_1797404618.jpg) |
| 2 | DL2516 | GARIMA | Female | 26 | Unmarried | लिमजा | Raipur | Raipur | BBA, PGDCA | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_744_1797176905.jpg) |
| 3 | DL2505 | Nidhi | Female | 29 | Unmarried | Rajapuja | Durg | Durg | M.Com | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_733_1797065781.jpg) |
| 4 | DL2504 | Nishita | Female | 27 | Unmarried | Bhelwa | Bhilai | Bhilai | PGDCA, B.A | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_732_1796741299.jpg) |
| 5 | DL2502 | maheshwari | Female | 30 | Unmarried | Pareta | Rajnandgoan | Rajnandgoan | PGDCA | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_730_1796736796.jpg) |
| 6 | DL2499 | POOJA | Female | 32 | Unmarried | Hadau | Mungeli | Mungeli | MA | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_727_1797686345.jpg) |
| 7 | DL2491 | DRISHANT | Male | 30 | Unmarried | Bankura/Runbankura | Durg | Durg | M.Com, PGDCA | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2491/profile/profile_719_1796456921.jpg) |
| 8 | DL2483 | BHUPIKA | Female | 27 | Unmarried | Dhaketa | Durg | Durg | — | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_711_1796260511.jpg) |
| 9 | DL2482 | Pooja | Female | 32 | Unmarried | Lenjwar | — | Bhilai | PGDCA, M.Com | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_710_1796263200.jpg) |
| 10 | DL2479 | Hitesh | Male | 26 | Unmarried | Hadau | Baloda Bazar - Bhatapara | Baloda Bazar - Bhatapara | BCA | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2479/profile/profile_707_1796045406.jpeg) |
| 11 | DL2475 | HINA | Female | 26 | Unmarried | Tarar | — | Durg | MSc | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_703_1796301938.jpg) |
| 12 | DL2472 | Sakshi | Female | 31 | Unmarried | Hadau | — | Raipur | — | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_700_1796263014.jpg) |
| 13 | DL2466 | Purva | Female | 26 | Unmarried | Bhelwa | Balod | Balod | MSc, B.Ed, PGDCA | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_694_1795700298.jpg) |
| 14 | DL2453 | Muskan | Female | 26 | Unmarried | Nevera | Korba | Korba | — | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_681_1795457407.jpg) |
| 15 | DL2449 | Sachin | Male | 28 | Unmarried | सोनपरेता / कुकुरपरेता / परेता | Raipur | Raipur | MBA/PGDM | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_677_1795188199.jpg) |
| 16 | DL2447 | Abhishek | Male | 31 | Unmarried | Gharkatta | Raipur | Raipur | MBA/PGDM | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2447/profile/profile_675_1795087097.jpg) |
| 17 | DL2424 | Garima | Female | 27 | Unmarried | Barabudhiya | Durg | Durg | — | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_652_1794754937.jpg) |
| 18 | DL2423 | Gangaprasad (GP) | Male | 35 | Unmarried | Rajapuja | Rajnandgoan | Rajnandgoan | — | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2423/profile/profile_651_1794490481.jpg) |
| 19 | DL2420 | Saket | Male | 29 | Unmarried | सोनपरेता / कुकुरपरेता / परेता | Balod | Balod | BE/B.Tech, MSc, B.Ed | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2420/profile/profile_648_1794379706.jpg) |
| 20 | DL2419 | Sourabh | Male | 30 | Unmarried | Bhelwa | — | Bilaspur | ME/M.Tech, BE/B.Tech | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2419/profile/profile_647_1794373278.webp) |
| 21 | DL2417 | Ayush | Male | 26 | Unmarried | Dhaketa | Raigarh | Raigarh | MBA/PGDM | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2417/profile/profile_645_1794248311.jpg) |
| 22 | DL2416 | Yukti | Female | 28 | Unmarried | Tarar | Durg | Durg | BE/B.Tech | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_644_1794472348.jpg) |
| 23 | DL2414 | ONISHA | Female | 28 | Unmarried | Dhaketa | Durg | Durg | B.Tech, MA, B.Ed, MSc | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2414/profile/profile_642_1794199568.jpg) |
| 24 | DL2413 | Kiran | Female | 29 | Unmarried | Nandanwar/Nanhewar | Mungeli | Mungeli | MSc | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_641_1794574356.jpg) |
| 25 | DL2410 | Laxmi | Female | 24 | Unmarried | Tarar | Balod | Balod | Higher Secondary School | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_638_1794037840.jpg) |
| 26 | DL2395 | Shilpa | Female | 30 | Unmarried | Bhelwa | Bhilai | Bhilai | PGDCA, BE/B.Tech | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_623_1793284175.jpg) |
| 27 | DL2388 | Tejaswini | Female | 34 | Unmarried | Bangra/Banger | Raipur | Raipur | — | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_616_1793175544.jpg) |
| 28 | DL2387 | Vaishali | Female | 30 | Unmarried | नेवरा | Raipur | Raipur | BE/B.Tech | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_615_1792930078.jpg) |
| 29 | DL2382 | Jagriti | Female | 26 | Unmarried | Dhaketa | Durg | Durg | MSc | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_610_1792862548.jpg) |
| 30 | DL2378 | Anisha | Female | 25 | Unmarried | Kumhar/Kumhariya | Sakti | Sakti | D.Ed, MA, Diploma | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2378/profile/profile_606_1793558643.jpg) |
| 31 | DL2370 | Kriti | Female | 27 | Unmarried | Dhaketa | Raipur | Raipur | B.Tech | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_598_1792314484.jpg) |
| 32 | DL2365 | LALIT | Male | 29 | Unmarried | Nandanwar/Nanhewar | Raipur | Raipur | MSc | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2365/profile/profile_593_1791967377.jpeg) |
| 33 | DL2362 | Raj | Male | 28 | Unmarried | Dhaketa | Hyderabad | Hyderabad | B.Tech | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2362/profile/profile_590_1791824263.jpg) |
| 34 | DL2357 | Kirti | Female | 32 | Unmarried | Lenjwar | Kondagoan | Kondagoan | B.Sc Nursing | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_585_1791440930.jpg) |
| 35 | DL2347 | jyoti | Female | 34 | Unmarried | Kosaria/Sonkosaria | Raipur | Raipur | M.Com | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_575_1790733066.jpg) |
| 36 | DL2345 | PRAGATI | Female | 26 | Unmarried | Nevera | Raipur | Raipur | B.Ed, MSc | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_573_1790731200.jpg) |
| 37 | DL2344 | Vinita | Female | 28 | Unmarried | Pareta | Raipur | Raipur | MSc | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_572_1790733157.jpg) |
| 38 | DL2342 | Nikita | Female | 28 | Unmarried | Dhaketa | Durg | Durg | MSc, B.Ed | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_570_1793536319.jpg) |
| 39 | DL2341 | Anukul | Male | 26 | Unmarried | Limja | Bhilai | Bhilai | BE/B.Tech | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_569_1790513658.jpg) |
| 40 | DL2337 | Vivek | Male | — | Unmarried | Nevera | Korba | Korba | MBA/PGDM | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2337/profile/profile_565_1790218056.png) |
| 41 | DL2336 | Prafull | Male | 31 | Unmarried | Hadau | Raipur | Raipur | MBA/PGDM | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2336/profile/profile_564_1790181790.jpg) |
| 42 | DL2334 | Tushank | Male | 27 | Unmarried | Hadau | Raipur | Raipur | ME/M.Tech, B.Arch | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2334/profile/profile_562_1790177662.jpeg) |
| 43 | DL2331 | Rahul | Male | 32 | Unmarried | लिमजा | Jagdalpur | Jagdalpur | ME/M.Tech | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2331/profile/profile_559_1791116839.jpg) |
| 44 | DL2327 | Praveen | Male | 32 | Unmarried | Kosaria/Sonkosaria | Balod | Balod | BE/B.Tech | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2327/profile/profile_555_1789815994.jpg) |
| 45 | DL2325 | Sneha | Female | 35 | Unmarried | Dhaketa | Bilaspur | Bilaspur | Interior Designing, B.Arch | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2325/profile/profile_553_1789742324.png) |
| 46 | DL2324 | Dheeraj | Male | 29 | Unmarried | Dhaketa | Raipur | Raipur | B.A, Polytechnic | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2324/profile/profile_552_1789646459.jpg) |
| 47 | DL2321 | Moksh | Male | 28 | Unmarried | लिमजा | Balod | Balod | MSc, B.Ed, MA, UGC NET | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2321/profile/profile_549_1789559469.jpg) |
| 48 | DL2319 | Tripti | Female | 32 | Unmarried | Nevera | Rajnandgoan | Rajnandgoan | Diploma, MA | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_547_1789265393.jpg) |
| 49 | DL2316 | Divya | Female | 25 | Unmarried | Dhaketa | Balod | Balod | B.A | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2316/profile/profile_544_1796148902.png) |
| 50 | DL2313 | SUMEET | Male | 29 | Unmarried | Hadau | Bhilai | Bhilai | BE/B.Tech | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2313/profile/profile_541_1789052328.jpeg) |
| 51 | DL2289 | AYUSHI | Female | 26 | Unmarried | Pareta | Bhilai | Bhilai | BE/B.Tech | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_517_1787802744.jpg) |
| 52 | DL2284 | rohitesh | Male | 31 | Unmarried | Dhaketa | Rajnandgoan | Rajnandgoan | NET, SET, BE/B.Tech, MA | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_512_1787803791.jpg) |
| 53 | DL2279 | Chetna | Female | 27 | Unmarried | Tarar | Balod | Balod | — | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_507_1787495132.jpg) |
| 54 | DL2276 | Bhupendra | Male | 28 | Unmarried | Nevera | Durg | Durg | MA, Diploma, Other | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2276/profile/profile_504_1787297299.jpg) |
| 55 | DL2273 | Roshan | Male | 25 | Unmarried | Pareta | Raipur | Raipur | B. Com | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2273/profile/profile_501_1787074739.jpg) |
| 56 | DL2265 | Saket | Male | 33 | Unmarried | Pareta | Raipur | Raipur | BE/B.Tech, ME/M.Tech | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2265/profile/profile_493_1786722867.jpg) |
| 57 | DL2264 | Soumya | Female | 25 | Unmarried | Dhaketa | Raipur | Raipur | B.Tech | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_492_1786558417.jpg) |
| 58 | DL2259 | Bhawna | Female | 30 | Unmarried | Dhaketa | Dhamtari | Dhamtari | BL/LLB | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_487_1786952727.jpg) |
| 59 | DL2258 | Vidya | Female | 24 | Unmarried | Barabudhiya | Chandrapur MH | Chandrapur MH | BA LLB, ML/LLM | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_486_1786286214.jpg) |
| 60 | DL2257 | Pratish | Male | 29 | Unmarried | Nevera | Bilaspur | Bilaspur | Data Science | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2257/profile/profile_485_1786257176.jpeg) |
| 61 | DL2256 | Anmol | Male | 34 | Unmarried | Bhurra/Burra | Bhilai | Bhilai | MBA/PGDM, B.Tech | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2256/profile/profile_484_1796309458.jpg) |
| 62 | DL2254 | Chetali | Female | 26 | Unmarried | Limja | Rajnandgoan | Rajnandgoan | B.Sc Nursing | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_482_1785992708.jpg) |
| 63 | DL2252 | Agrata | Female | 28 | Unmarried | Pareta | Durg | Durg | MBA/PGDM | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_480_1785778006.jpg) |
| 64 | DL2248 | Naresh | Male | 35 | Unmarried | Nikhar | Raipur | Raipur | M.Com | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2248/profile/profile_476_1785610662.jpg) |
| 65 | DL2246 | Trisha | Female | 31 | Unmarried | Gokhale/Gokha | Jangjir-Champa | Jangjir-Champa | BE/B.Tech | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_474_1785580234.jpg) |
| 66 | DL2245 | Ritu | Female | 30 | Unmarried | Pareta | Raipur | Raipur | BE/B.Tech | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_473_1785580077.jpg) |
| 67 | DL2242 | Mamta | Female | 29 | Unmarried | Dhaketa | — | Bilaspur | PGDCA, BCA, MA | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_470_1785434157.jpg) |
| 68 | DL2241 | Dr Ruby | Female | 28 | Unmarried | Pareta | Bhilai | Bhilai | BAMS | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_469_1785423307.jpg) |
| 69 | DL2237 | Avinash | Male | 33 | Unmarried | Barabudhiya | Raipur | Jagdalpur | B. Com | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2237/profile/profile_465_1785268127.jpg) |
| 70 | DL2233 | Shubham | Male | 25 | Married | Lenjwar | — | Balod | — | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2233/profile/profile_461_1785131934.webp) |
| 71 | DL2228 | SAKSHI | Female | 27 | Unmarried | Dhaketa | Raipur | Raipur | BBA, B.Lib / BLibSc | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_456_1785126837.jpg) |
| 72 | DL2226 | Mamta | Female | 29 | Unmarried | Hadau | Jangjir-Champa | Jangjir-Champa | BE/B.Tech, Diploma | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_454_1784996994.jpg) |
| 73 | DL2224 | Sunil | Male | 36 | Unmarried | Hadau | Korba | Korba | BE/B.Tech | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2224/profile/profile_452_1784968350.jpeg) |
| 74 | DL2223 | Dhaneshwar | Male | 31 | Unmarried | Dhaketa | Bhilai | Bhilai | ME/M.Tech | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2223/profile/profile_451_1784909050.jpg) |
| 75 | DL2222 | Harshwardhan | Male | — | Unmarried | Hadau | — | Durg | MBA/PGDM | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_450_1784964291.jpg) |
| 76 | DL2221 | ID Jaishree | Female | 26 | Unmarried | Hadau | Raipur | Raipur | Interior Designing, M.Des, B.Des | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_449_1784962579.jpg) |
| 77 | DL2216 | Aswan | Male | 37 | Unmarried | Limja | Bilaspur | Balod | — | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2216/profile/profile_444_1784741257.jpg) |
| 78 | DL2215 | SUDHANSHU | Male | 30 | Unmarried | Nevera | Dhamtari | Dhamtari | MD/MS | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_443_1784738231.jpg) |
| 79 | DL2213 | Chhaya | Female | 27 | Unmarried | Bhelwa | — | Durg | BE/B.Tech | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2213/profile/profile_441_1790960146.jpeg) |
| 80 | DL2212 | Yogendra | Male | 27 | Unmarried | Tarar | — | Raipur | BJMC, MSW | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2212/profile/profile_440_1785993412.webp) |
| 81 | DL2211 | Bhumika | Female | 27 | Unmarried | धकेता | — | Rajnandgoan | D.Ed, BCS, MA | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_439_1784655568.jpg) |
| 82 | DL2209 | Chandrakanta | Female | 32 | Unmarried | Pareta | Durg | Durg | BE/B.Tech | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_437_1784655938.jpg) |
| 83 | DL2208 | PRATIKSHA | Female | 38 | Unmarried | Bhelwa | Bhilai | Bhilai | BE/B.Tech | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_436_1784656098.jpg) |
| 84 | DL2207 | PRANAY | Male | 32 | Unmarried | Narayanwansi | Raipur | Raipur | MBA/PGDM, BE/B.Tech | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2207/profile/profile_435_1784476036.jpeg) |
| 85 | DL2203 | sameer | Male | 31 | Unmarried | Pareta | Raipur | Raipur | — | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2203/profile/profile_431_1784443132.jpg) |
| 86 | DL2202 | Sakshi | Female | 27 | Unmarried | Pareta | Raipur | Raipur | MJMC | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2202/profile/profile_430_1784440891.jpeg) |
| 87 | DL2201 | Yikeshwar Dewangan | Male | 30 | Unmarried | Tarar | Durg | Balod | MSc | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2201/profile/profile_429_1784438623.png) |
| 88 | DL2194 | Narendra | Male | 26 | Unmarried | Narayanwansi | — | Durg | B.A | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2194/profile/profile_422_1784339204.jpg) |
| 89 | DL2193 | Deepali | Female | 27 | Unmarried | Dhaketa | Bemetara | Bemetara | PGDCA, D.Ed, MSc, BS | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2193/profile/profile_421_1784340439.jpg) |
| 90 | DL2191 | Saurabh | Male | 26 | Unmarried | Gurra | Bilaspur | Bilaspur | MSc, CS | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2191/profile/profile_419_1784286075.jpg) |
| 91 | DL2190 | Nishesh | Male | 26 | Unmarried | Gokhale/Gokha | Jangjir-Champa | Jangjir-Champa | MBBS/BDS, MD/MS | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2190/profile/profile_418_1784214598.jpg) |
| 92 | DL2189 | Gitesh | Male | 35 | Unmarried | Lenjwar | Raipur | Raipur | Diploma | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2189/profile/profile_417_1784224089.jpg) |
| 93 | DL2185 | Bijaylaxmi | Female | 28 | Unmarried | Sonkusare | — | Raigarh | M.Com | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_413_1784291260.jpg) |
| 94 | DL2184 | Lucky | Male | 28 | Unmarried | Nandanwar/Nanhewar | Nuapada OD | Bangalore | MBA/PGDM | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2184/profile/profile_412_1784137466.webp) |
| 95 | DL2183 | Bulbul | Female | 27 | Unmarried | Nevera | Bhilai | Bhilai | M.Pharma | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_411_1784824841.jpg) |
| 96 | DL2181 | Naveen | Male | 29 | Unmarried | सोनपरेता / कुकुरपरेता / परेता | — | Balod | MSW | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2181/profile/profile_409_1784047159.jpg) |
| 97 | DL2179 | Omkareshwar | Male | 26 | Unmarried | कोसरिया / सोनकोसरिया | Sakti | Sakti | D.Pharma, BCS, PGDCA | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2179/profile/profile_407_1784013666.jpg) |
| 98 | DL2178 | Khilesh | Male | 34 | Unmarried | Dhaketa | Raipur | Khairagarh-Chuikhadan-Gandai | BE/B.Tech | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2178/profile/profile_406_1783975569.jpg) |
| 99 | DL2173 | Dhanesh | Male | 24 | Unmarried | Tarar | — | — | PGDCA, B.Lib / BLibSc | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2173/profile/profile_322_1783366434.jpeg) |
| 100 | DL2171 | Rishabh | Male | 31 | Unmarried | Nevera | — | — | BE/B.Tech | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2171/profile/profile_315_1787417078.png) |
| 101 | DL2170 | Venupriya | Female | 28 | Unmarried | Bhelwa | Jangjir-Champa | — | BE/B.Tech | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_305_1783601839.jpg) |
| 102 | DL2169 | DR SHIVANGI | Female | 28 | Unmarried | Pareta | — | — | — | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_294_1783015290.jpg) |
| 103 | DL2168 | HEMANSHU | Male | 27 | Unmarried | Khatki | Bhilai | Bhilai | B.Arch | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2168/profile/profile_293_1784305958.png) |
| 104 | DL2164 | SAURABH | Male | 28 | Unmarried | Pareta | — | Raipur | MBA/PGDM | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2164/profile/profile_189_1782477821.jpeg) |
| 105 | DL2158 | Sudhir | Male | 31 | Unmarried | Lenjwar | — | Nagpur | BE/B.Tech | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2158/profile/profile_169_1782186460.jpeg) |
| 106 | DL2157 | Kheelesh | Male | 32 | Unmarried | Pareta | — | Durg | ME/M.Tech | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_168_1782150147.jpg) |
| 107 | DL2154 | Vijay Laxmi( Vinni) | Female | 25 | Unmarried | Lenjwar | Dhamtari | Russia | MSc, BCA | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_165_1782034985.jpg) |
| 108 | DL2152 | Bharat | Male | 30 | Unmarried | Nevera | — | Nagpur | BE/B.Tech | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2152/profile/profile_163_1782016472.jpg) |
| 109 | DL2151 | Apurva | Female | 27 | Unmarried | Pareta | — | Nagpur | BE/B.Tech | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_162_1782035151.jpg) |
| 110 | DL2150 | Shristi | Female | 26 | Unmarried | Dhaketa | Raigarh | Durg | MCA, BCA | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_161_1782035298.jpg) |
| 111 | DL2149 | Vinay | Male | 31 | Unmarried | Hadau | Bilaspur | Nagpur | I.T.I. | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2149/profile/profile_160_1781858111.jpg) |
| 112 | DL2147 | Pooja | Female | 31 | Unmarried | Hadau | Dhamtari | Nagpur | MSc | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_158_1781797691.jpg) |
| 113 | DL2145 | Asit | Male | 32 | Unmarried | Bhelwa | — | Durg | M.Com, PGDCA | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2145/profile/profile_156_1781752135.jpeg) |
| 114 | DL2139 | Sneha | Female | 35 | Unmarried | Dhaketa | Jangjir-Champa | Durg | B.Arch | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_150_1785129019.jpg) |
| 115 | DL2136 | Poornima | Female | 31 | Unmarried | Pareta | — | Durg | BCA | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_147_1781363430.jpg) |
| 116 | DL2135 | Devika | Female | 26 | Unmarried | Pareta | — | Durg | M.Com | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_146_1781339402.jpg) |
| 117 | DL2132 | Sonal | Female | 26 | Unmarried | Bhelwa | — | Nagpur | BBA | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_143_1781228343.jpg) |
| 118 | DL2130 | Dumesh | Male | 30 | Unmarried | Dhaketa | — | — | BHMS, PG.Diploma, Diploma, MA, Other | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2130/profile/profile_141_1781082628.png) |
| 119 | DL2128 | Ankit | Male | 29 | Unmarried | Barabudhiya | — | Durg | Other | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2128/profile/profile_139_1781029568.jpeg) |
| 120 | DL2127 | ANIL | Male | 31 | Unmarried | Barabudhiya | — | Nagpur | UGC NET, SET, M.Com | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2127/profile/profile_138_1781019139.jpg) |
| 121 | DL2126 | Deepti | Female | 22 | Unmarried | Hadau | — | Nagpur | — | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_137_1781333119.jpg) |
| 122 | DL2125 | Roshan | Male | 34 | Unmarried | Nevera | — | Nagpur | MSc | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2125/profile/profile_136_1780946639.jpg) |
| 123 | DL2122 | Vidhi | Female | 32 | Unmarried | Hadau | — | Russia | — | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_133_1780882444.jpg) |
| 124 | DL2121 | Vinita | Female | 41 | Unmarried | Rajapuja | — | Durg | M.Com, PGDCA | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_132_1781333855.jpg) |
| 125 | DL2116 | Bhupendra | Male | 47 | Divorced | Narayanwansi | Jangjir-Champa | Durg | PGDCA | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2116/profile/profile_127_1780730883.jpg) |
| 126 | DL2111 | Paurash | Male | 28 | Unmarried | Lenjwar | Dhamtari | Durg | MCA, BCA | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2111/profile/profile_122_1781337677.jpeg) |
| 127 | DL2109 | NITISH | Male | 31 | Unmarried | Khatki | — | Durg | MBA/PGDM | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2109/profile/profile_120_1780754861.jpeg) |
| 128 | DL2105 | KHUSHBOO | Female | 35 | Divorced | Tarar | — | Nagpur | M.Com, PGDCA | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2105/profile/profile_116_1780293716.jpg) |
| 129 | DL2103 | Aarti | Female | 27 | Unmarried | sonwani/Pawar | Sakti | Durg | B.Sc Nursing | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_114_1780223479.jpg) |
| 130 | DL2102 | Priti | Female | 26 | Unmarried | Hadau | Baloda Bazar - Bhatapara | — | — | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_113_1780220392.jpg) |
| 131 | DL2101 | Mehul | Male | 26 | Unmarried | Barabudhiya | Dhamtari | Nagpur | BE/B.Tech | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2101/profile/profile_112_1780169942.jpg) |
| 132 | DL2100 | Diksha | Female | 27 | Unmarried | Dhaketa | — | Nagpur | B.Tech | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_111_1791090053.jpg) |
| 133 | DL2099 | NEHA | Female | 29 | Unmarried | Dhaketa | Dhamtari | Raipur | BE/B.Tech, MBA/PGDM | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_110_1780141363.jpg) |
| 134 | DL2097 | Nishikant | Male | 34 | Unmarried | Nevera | — | Durg | BE/B.Tech | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2097/profile/profile_108_1780125962.jpg) |
| 135 | DL2096 | Yash | Male | 28 | Unmarried | Dhaketa | — | Nagpur | B.Tech | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2096/profile/profile_107_1780126479.jpg) |
| 136 | DL2095 | Ravi Kumar | Male | 33 | Unmarried | Nevera | Bilaspur | Durg | BE/B.Tech, PGDCA | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_106_1780146241.jpg) |
| 137 | DL2094 | ROHIT | Male | 32 | Unmarried | Nandanwar/Nanhewar | Bilaspur | Russia | BCA | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2094/profile/profile_105_1779994000.jpeg) |
| 138 | DL2092 | Nilesh | Male | 29 | Unmarried | Dhaketa | Bangalore | Russia | Other | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2092/profile/profile_103_1779908987.jpeg) |
| 139 | DL2089 | Rishabh | Male | 28 | Unmarried | Nevera | — | Nagpur | BE/B.Tech | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2089/profile/profile_100_1779768218.jpg) |
| 140 | DL2088 | Anuj | Male | 35 | Unmarried | Kosaria/Sonkosaria | Jangjir-Champa | Durg | — | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2088/profile/profile_99_1779709393.jpg) |
| 141 | DL2087 | Sandhya | Female | 29 | Unmarried | Hadau | Khairagarh-Chuikhadan-Gandai | Nagpur | B.Sc Nursing | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2087/profile/profile_98_1779707159.jpg) |
| 142 | DL2086 | Divya | Female | 26 | Unmarried | हडा़हू | — | Russia | BE/B.Tech | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2086/profile/profile_97_1779637993.jpeg) |
| 143 | DL2083 | Bholeshwar | Male | 29 | Unmarried | Lenjwar | Bemetara | Nagpur | MSc, B.Ed, PGDCA, MA | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_94_1779905582.jpg) |
| 144 | DL2082 | Pragati | Female | 32 | Unmarried | Tarar | Durg | — | M.Com | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_93_1786015879.jpg) |
| 145 | DL2081 | YASHWANT | Male | 34 | Unmarried | Barabudhiya | Narayanpur | Durg | MD/MS | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2081/profile/profile_92_1779509449.jpg) |
| 146 | DL2080 | Sapna | Female | 29 | Unmarried | Tarar | Balod | Russia | M.Sc Nursing | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_91_1779530538.jpg) |
| 147 | DL2078 | Pragya | Female | 26 | Unmarried | Tarar | — | Durg | MSc | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_89_1780223967.jpg) |
| 148 | DL2077 | Ashish | Male | 30 | Unmarried | Bangra/Banger | — | Nagpur | BE/B.Tech | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2077/profile/profile_88_1779531821.jpg) |
| 149 | DL2076 | Geetesh | Male | 28 | Unmarried | Nevera | Jangjir-Champa | US | Data Science, BE/B.Tech | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2076/profile/profile_87_1779208452.jpg) |
| 150 | DL2075 | Sanjeev | Male | 32 | Unmarried | Pareta | — | Durg | BE/B.Tech | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2075/profile/profile_86_1779206262.jpg) |
| 151 | DL2072 | Naveen | Male | 30 | Unmarried | Limja | Hyderabad | US | BE/B.Tech | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2072/profile/profile_83_1779128654.jpg) |
| 152 | DL2071 | Pragati | Female | 33 | Unmarried | Dhaketa | Balod | Durg | B.Tech, B.Ed, MA, MSc, PGDCA | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_82_1780224418.jpg) |
| 153 | DL2070 | YOGITA | Female | 27 | Unmarried | Lenjwar | Khairagarh-Chuikhadan-Gandai | Russia | MSc, B.Ed | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_81_1778866803.jpg) |
| 154 | DL2069 | Soumya | Female | 28 | Unmarried | sonwani/Pawar | — | Mumbai | MBBS/BDS | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_80_1780224911.jpg) |
| 155 | DL2068 | Prateek | Male | 31 | Unmarried | Nevera | — | Durg | M.Com | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2068/profile/profile_79_1778839927.jpg) |
| 156 | DL2067 | Chetna | Female | 26 | Unmarried | Pareta | — | Nagpur | B. Com | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2067/profile/profile_78_1781543508.jpg) |
| 157 | DL2065 | Renuka | Female | 28 | Unmarried | Nandanwar/Nanhewar | — | Mumbai | BE/B.Tech | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2065/profile/profile_76_1778764250.jpg) |
| 158 | DL2061 | Swapnil | Male | 29 | Unmarried | Dhaketa | — | Durg | MBA/PGDM | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2061/profile/profile_72_1778731290.png) |
| 159 | DL2059 | VIDYA | Female | 28 | Unmarried | Dhaketa | — | Nagpur | MA | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_70_1780225535.jpg) |
| 160 | DL2057 | Dheeraj | Male | 34 | Unmarried | Hadau | — | — | BE/B.Tech | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2057/profile/profile_68_1779260044.jpg) |
| 161 | DL2053 | PRACHI | Female | 28 | Unmarried | Pareta | Raipur | Nagpur | M.Com | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_64_1780225763.jpg) |
| 162 | DL2052 | Yashwant | Male | — | Unmarried | Pareta | Raipur | Russia | M.Com | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2052/profile/profile_63_1778599757.jpeg) |
| 163 | DL2049 | Geeta | Female | 30 | Unmarried | Dhaketa | Dhamtari | Russia | B.EI.Ed, SET, MSc, BCS | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_60_1784656754.png) |
| 164 | DL2047 | RAJ | Male | 35 | Unmarried | Bhurra/Burra | — | Russia | MBA/PGDM | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2047/profile/profile_58_1779134612.png) |
| 165 | DL2044 | Kriti | Female | 28 | Unmarried | Bangra/Banger | Delhi NCR | Nagpur | BE/B.Tech | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_55_1780226007.jpg) |
| 166 | DL2042 | Shubham | Male | 33 | Unmarried | Bhelwa | Raipur | Nagpur | BE/B.Tech | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2042/profile/profile_53_1778469065.jpg) |
| 167 | DL2041 | Prashant | Male | 32 | Unmarried | Lenjwar | Raipur | Nagpur | M.Com | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2041/profile/profile_52_1778437832.jpg) |
| 168 | DL2040 | Gokul | Male | 32 | Unmarried | Nevera | Raipur | — | MBA/PGDM, Diploma | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2040/profile/profile_51_1782207103.jpg) |
| 169 | DL2038 | Jitendra | Male | 27 | Widowed | Tarar | Raipur | Durg | ME/M.Tech, BE/B.Tech | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2038/profile/profile_49_1778549031.jpeg) |
| 170 | DL2037 | Bhitika | Female | 30 | Unmarried | Tarar |  | Russia | BE/B.Tech | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2037/profile/profile_48_1780678152.webp) |
| 171 | DL2030 | KAJAL(POOJA) | Female | 30 | Unmarried | Pareta | Raipur | Durg | MSc, B.Ed | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_41_1780226456.jpg) |
| 172 | DL2029 | Ankit  | Male | 28 | Unmarried | Lenjwar | Raipur | US | ML/LLM | None |
| 173 | DL2013 | Adarsh | Male | 29 | Unmarried | Dhaketa | Raipur | — | B.Tech | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/DL2013/profile/profile_24_1775835368.jpeg) |
| 174 | DL2010 | Prachi | Female | 28 | Unmarried | गोषा / गोखा | Russia | Mumbai | B.Sc | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_14_1780223796.jpg) |
| 175 | DL2009 | Ankush | Male | 30 | Unmarried | बाराबुधिया | Durg | Nagpur | M.Tech | [View Photo](https://dewanganlink.in/matro/admin/plug/uploads/profile_photos/profile_13_1780224331.jpg) |
