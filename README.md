# Mirzaimg v3

Mohd Sohail Baig ki apni Roman Urdu image coding zubaan.

App: https://mohdsohailbaig786-lab.github.io/mirzaimg/

Yeh deterministic drawing language hai, AI image model nahin. Lafz shapes, Urdu/Roman text aur posters banate hain. Koi server, paid API, sign-up, music, tracking code ya watermark nahin. Drawing aur photo processing browser mein hoti hai. V3 mein Noto Nastaliq Urdu Google Fonts CDN se load hota hai; font na mile to Arabic-capable serif fallback rehta hai. Pehli baar font ke liye internet chahiye. Photo/script server par upload nahin hote.

## Shuru kaise karein
Size chuno, phir har line par aik hukm likho. Preview khud badalta hai. PNG mehfooz karo se asli canvas size ka PNG milega. Script aur size is browser ke localStorage mein rehte hain. Photo sirf memory mein rehti hai; refresh par dobara chunni hogi.

## V3 — Urdu aur qudrat

| Kaam | Misaal | Doosre lafz / note |
|---|---|---|
| Urdu text | Urdu likho "صبر اور شکر" sunehra upar size 80 | Actual Urdu haroof likho; quotes behtar |
| Undo | wapas | hatavo, hatao, undo |
| Clear | sab saaf karo | saaf sab kar do; purana clear/saaf bhi |
| Sun | suraj banao sunehra | sooraj, sun |
| Cloud | badal bana do safed | baadal, cloud |
| Tree | darakht banao hara neeche | darakhat, tree |
| Mountains | pahad banao neela neeche | pahar, mountain, mountains |
| Rain | barish karo neela | baarish, rain |
| Mix | rang milao laal safed | safed laal rang milaao, rang mix red white |
| Garland | jhalar laga do sunehra | jhaalar, bunting, garland |

Nature shapes ke rang, size aur jagah v1/v2 ki tarah badal sakte hain: suraj bana do bada upar dayein, neela badal kardo, pahad banao x 540 y 800 size 200. Darakht ki pattiyan chune hue rang ki, tana bhoora hota hai. Barish 24 scattered drops ka aik group hai. Jhalar default mein upar 9 flags lagata hai; size/y aur neeche/beech bhi chalte hain.

### Urdu font aur captions
Urdu likho actual Urdu script render karta hai, Roman Urdu ko translate nahin karta. Canvas direction RTL hai. Noto Nastaliq Urdu 700 font Google Fonts se load hota hai, fallback Noto Naskh Arabic/serif hai. Font status editor ke upar dikhta hai. Font load hone par preview dobara banta hai. PNG se pehle font ke liye bounded wait hota hai; network fail ho to fallback aur uska status saaf dikhta hai. Urdu ke liye font thora bara aur lines ke darmiyan zyada faasla rakho.

Urdu + Roman Shorts button size aur paired caption script dono set karta hai:

~~~text
background kala
border banao sunehra
chaand banao sunehra x 540 y 280 size 90
Urdu likho "صبر اور شکر" sunehra y 650 size 100
text likho "SABR AUR SHUKR" safed y 900 size 64
mod banao sunehra y 1060 size 180
Urdu likho "ہر حال میں شکر" sunehra y 1260 size 65
text likho "Har haal mein shukr." safed y 1460 size 38
~~~

### Undo aur rang milana
Wapas/hatavo aakhri drawn shape, text, border ya photo item hata deta hai. Repeated group aik item hai, is liye poora group hatega. Background/gradient ko undo se nahin hataya jata. Koi item na ho to friendly error. Sab saaf karo sab pehle ke items aur pending mix mita kar kaala canvas reset karta hai.

Rang milao do pehchane named colors ko 50:50 RGB channel average karta hai (paint/pigment simulation nahin). Laal + safed = #f6a9a9. Mix sirf agle shape/text/border par lagta hai aur us line ke rang ko override karta hai; background/gradient/photo mix ko consume nahin karte. Agla mix pehle pending mix ko replace karta hai. Koi bhi rang v2 ki tarah mojood hai.

## V1 ke tamam 13 hukm

| Hukm | Misaal | Aliases |
|---|---|---|
| background | background kala | bg, pasmanzar |
| gradient | gradient laga do neela gulabi | rangdhalan |
| circle | sunehra circle bana do | gola, daera, daira |
| rectangle | rectangle banao hara | mustateel |
| square | square kardo laal | chokor, chaukor |
| ellipse | oval banao gulabi | ellipse, baizvi |
| line | line kheencho sunehra | lakeer, lakir |
| star | star banao sunehra | sitara, sitaara |
| heart | dil banao gulabi | heart |
| triangle | triangle banao neela | tikon, tikona |
| text | text likhho "Salaam" safed | likho, likhho, likhdo, likhna |
| border | border laga do sunehra | frame, hashiya |
| clear | canvas saaf kar do | clear, reset, mitado |

## V2 advanced batch bhi mojood

- Chaand/moon/crescent, heera/diamond, phool/flower, mod/curve: normal banao/bana do/kardo, rang/size/position modifiers.
- Square banao laal, phir agli line square ghumao 45. Rotation aakhri shape ko ghumati hai, nayi shape nahin banati. Ghumao -30 bhi; had -3600 se 3600. Naam diya ho to last shape wohi honi chahiye.
- Circle banao laal halka = 45% opacity. Halka 30 agli line par bhi. 0–100 feesad, ya 0–1 decimal.
- Star banao sunehra saaya, ya agli line saaya. Kaala drop shadow roshan background par saaf nazar aata hai.
- Circle banao koi bhi rang; ya agli line koi bhi rang. Session-seeded random hue editing ke darmiyan stable rehta hai; reload par seed badalta hai.
- Text likho SALAAM bada 100; ya text likho "SALAAM" size 100.
- 5 star banao, teen circle chhote, star banao 5 baar. Aik/ek se das tak number words aur 1–50 digits. Repeat grid auto layout use karta hai, explicit x/y se pehle. Text ke numbers repeat nahin bante.
- Photo picker se 12 MB tak image chuno, phir photo dalo bada beech mein. Aspect ratio rehta hai; size half-width hai. Rotation, halka, saaya bhi. Browser PNG/JPG aasani se kholta hai. Photo hatao memory/file selection saaf karta hai. Photo server par nahin jati.

## Rang, size aur jagah
Rang: kala/black, safed/white, sunehra/gold, laal/red, neela/blue, hara/green, gulabi/pink; #RRGGBB bhi normal drawings ke liye. Mix mein do named colors lazmi. Default rang sunehra; gradient mein do rangon ki tarteeb matter karti hai.

Bada, chhota, darmiyana; beech mein, upar, neeche, dayein, bayein. Do positions mila sakte hain. Numeric x 540 y 350 size 120 bhi. Coordinates selected canvas ki width/height tak, size 1 se sab se bare pehlu tak. Circle size radius, text size font pixels, border size motai; baqi shapes mein size half-width ke qareeb. Edge par bara item kat sakta hai. Lamba text available width par fit hota hai.

Canvas dropdown: Square 1080x1080, Shorts 1080x1920, Wide 1920x1080. Named positions adjust hoti hain, numeric pixels khud adjust karo. PNG isi selected size ka hota hai. Purane examples aur naye Shorts/nature examples one tap par hain.

## Parser ka andaaz
Circle banao, circle bana do, circle kardo, circle bana sunehra, sunehra circle banao sab chalte hain. Extra spaces, uppercase aur aam punctuation/filler lafz qabool. Anjaan lafz par dostana error; ghalat line skip hoti hai aur baqi script chalti hai. Aik line par aik hukm. Quotes mein commands/rang ke lafz text hi rehte hain. // se shuru line comment. Had 200 lines aur har line 500 harf.

## Naya batch kaise jorein
Sab app code index.html mein, bina build tool ke.
1. COMMANDS config mein unique id, names/aliases, example aur label joro. Help list khud update hoti hai.
2. Normal drawing ka case live render(o) switch mein joro. Colors/mods/text/x/y/size/rotation/opacity/shadow milte hain.
3. Special syntax parseLine (v3 wrapper), parseV2 (advanced) mein; stable parseV1 core ko be-wajah na badlo. COLORS, MODS, FILLERS aur NUMBER_WORDS apni wazeh sections hain.
4. update scene, undo, pending color mix aur last-shape operations sambhalta hai. Purane renderV1/updateV1 reference hain, live UI unhein nahin chalata.
5. Self-tests aur phone rendering/PNG dobara check karo. Urdu font load event aur download wait text ko fallback se final font par redraw karte hain.

## Repeatable parser checks
Browser console: Mirzaimg.selfTest() = v1 224; Mirzaimg.advancedTest() = v2 66; Mirzaimg.natureTest() = v3 120. Live v3 par sab 410/410 passed. Yeh parser assertions hain; actual drawing, undo, mixed color, photo aur font glyphs ka visual test alag hai. 390x844 phone viewport target hai; physical Redmi hardware test nahin.

## Hosting
Existing GitHub Pages: main branch, / (root). Index aur README edit/commit karo; deployment ke baad canonical app check karo. Koi paid API key nahin. Sirf optional Google Fonts CSS/font files external dependency hain; baqi app inline client-side hai.
