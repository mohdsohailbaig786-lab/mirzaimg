# Mirzaimg v2

Mohd Sohail Baig ki apni Roman Urdu image coding zubaan.

**App:** https://mohdsohailbaig786-lab.github.io/mirzaimg/

Yeh AI model nahin aur training/API ki zaroorat nahin: yeh lafzon ko samajhne wala deterministic parser aur canvas renderer hai. Shapes, alfaaz aur posters browser mein bante hain. Koi server, paid API, signup, tracking, music ya watermark nahin. Internet pehli baar Pages se file kholne ke liye chahiye; index.html download karke locally bhi khol sakte hain.


## V2 — advanced batch

V1 ke tamam 13 hukm mojood hain. Naye shapes: `chaand banao`, `heera banao`, `phool banao`, `mod banao` (curved line). Har shape ke saath rang, bada/chhota, upar/neeche/dayein/bayein aur numeric x/y/size chalte hain.

- **Ghumao:** `square banao laal` phir agli line `square ghumao 45`. Aakhri shape rotate hoti hai; sirf naam likhne se nayi shape nahin banti. `ghumao -30` bhi. Degree ki had -3600 se 3600. Naam diya ho to aakhri shape usi naam ki honi chahiye.
- **Halka:** `circle banao laal halka` (45% opacity), ya `halka 30` agli line par aakhri shape ke liye. 0–100 feesad; 0–1 decimal bhi same line par. Background ke upar rang blend hota hai.
- **Saaya:** `star banao sunehra saaya`, ya agli line `saaya`. Kaale saaye ko roshan background par dekhein.
- **Koi bhi rang:** `circle banao koi bhi rang`, ya agli line `koi bhi rang`. Session ka random seed istemal hota hai, is liye type karte waqt rang be-wajah nahin chamakta; reload par naya seed milta hai.
- **Text pixels:** `text likho SALAAM bada 100`; ya `text likho "SALAAM" size 100`. Default font sizes v1 jaise hain; canvas ki chaudai ke mutabiq lamba text fit hota hai.
- **Repeat:** `5 star banao`, `teen circle chhote`, `star banao 5 baar`, `do heera banao`. Aik se das ke Roman Urdu lafz aur 1–50 digits. Shapes grid mein barabar bantti hain; repeat par automatic layout x/y position se pehle aata hai. Text ke andar numbers repeat nahin bante.
- **Photo:** file picker se apni image chuno (12 MB tak), phir `photo dalo bada beech mein`. Size aadhi width hai, photo ka aspect ratio rehta hai. Harf/rang ki tarah rotation, halka aur saaya bhi lag sakta hai. File server par nahin jati; refresh par photo dobara chunni hoti hai. PNG/JPG sab se aasaan hain; browser doosre image formats khol sake to woh bhi. Photo hatao se memory/file selection saaf hoti hai.

### Canvas formats
Drawing se pehle dropdown mein Square 1080x1080, Shorts 1080x1920 ya Wide 1920x1080 chuno. PNG ke asli dimensions yahi hote hain. Size aur script is browser mein yaad rehte hain. Named positions naye canvas ke hisaab se adjust hoti hain; numeric x/y asli pixels hain. Shorts yaad-dihani button size aur script dono ek tap mein badalta hai.

```text
background kala
border laga do sunehra
chaand banao sunehra upar
star banao sunehra x 775 y 345 size 35
text likho "FIKR-E-AKHIRAT" sunehra y 890 size 76
text likho "Har din aik nayi shuruat" safed y 1030 size 42
mod banao sunehra y 1210 size 150
text likho "Neki ka aik qadam, aaj." safed neeche chhota
```

### V2 ko extend / test karein
`COMMANDS` mein drawing ids/aliases; `NUMBER_WORDS` mein repeat lafz; `parseLine` mein advanced modifiers; `parseV1` purana stable core; naya `render` drawing; `update` scene aur last-shape operations sambhalta hai. `renderV1` / `updateV1` purane reference functions hain, live UI unhein nahin chalata. Browser console mein `Mirzaimg.selfTest()` (original 224 checks) aur `Mirzaimg.advancedTest()` (66 advanced checks) chalayein. Advanced checks mein aliases/order/messy spacing, modifiers, repeats, numeric font aur invalid inputs shamil hain. Photo ke liye asli file picker aur PNG download bhi manually test karein.

## Shuru kaise karein
App kholo, har line par aik hukm likho. Tasveer khud badalti hai. PNG mehfooz karo dabao: 1080 x 1080 ki tasveer milegi. Script sirf apne browser ke localStorage mein save hoti hai, upload nahin hoti.

```text
background kala
border laga do sunehra
star banao sunehra upar chhota
text likho "FIKR-E-AKHIRAT" sunehra beech mein
line kheencho sunehra neeche
```

## v1 ke 13 hukm
| Hukm | Misaal | Doosre lafz |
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

## Lafz aur tarteeb
`circle banao`, `circle bana do`, `circle kardo`, `circle bana sunehra`, `sunehra circle banao` sab chalte hain. Uppercase, extra spaces, ! aur aam Roman Urdu filler lafz bhi qabool hain. Yeh general chat AI nahin; waqai anjaan lafz par dostana error deta hai. Aik line mein do drawing hukm na milayein. Ghalat line skip hoti hai, baqi script chalti rehti hai.

Rang: kala/black, safed/white, sunehra/gold, laal/red, neela/blue, hara/green, gulabi/pink. `#RRGGBB` bhi. Gradient mein pehla aur doosra rang usi tarteeb mein. Default rang sunehra. Background aur gradient poora canvas bharte hain aur pehle ki drawing dhak dete hain. `clear` nayi kaali tasveer banata hai.

Jagah: beech mein, upar, neeche, dayein, bayein; inhen mila sakte hain. Size: bada, chhota, darmiyana. Zyada control: `circle banao x 540 y 350 size 120`. Coordinates chune hue canvas ki width/height tak; size 1 se canvas ke sab se bare pehlu tak. Circle ka size radius, text ka size font pixels, border ka size motai hai. Baqi shapes ka size aadhi chaudai ke qareeb hai. Bohat bada size ya edge par shape canvas se kat sakta hai.

Text ko quotes mein rakhna behtar hai: `text likho "sunehra circle" safed`. Quotes ke andar rang/hukm ke lafz bhi text hi rehte hain. Seedha `text likho Salaam` bhi chalega. Numeric modifiers ke sath quotes behtar hain; text likho SALAAM bada 100 bhi chalta hai. Text aik line mein available chaudai par fit hota hai. `//` se shuru line comment hai. 200 lines aur har line 500 harf ki had.

## Naya hukm kaise jorein — batch by batch
Sab code `index.html` mein hai; kisi build tool ya library ki zaroorat nahin.
1. Script ke shuru mein `COMMANDS` config dhoondo (EXTEND HERE). Naya unique `id`, `names` (aliases), `example`, `label` joro. Help panel khud update hoga.
2. `render(o)` ke switch mein usi id ka case joro aur canvas drawing likho. Parser har hukm ko colors, mods, text, x, y, size deta hai.
3. Naye rang `COLORS`, naye size/jagah lafz `MODS`, aur be-zarar extra lafz `FILLERS` mein joro. Anjaan lafzon ko chupane ke liye har lafz filler na banao.
4. `selfTest()` generic variations har naye hukm par khud chalata hai. Us mein special input aur expected-result cases bhi joro. `EXAMPLES` mein 3 one-tap scripts hain.
5. Browser console mein `Mirzaimg.selfTest()` chalao. Phone width 390px par drawing aur PNG dobara dekho.

## Tests
Built-in repeatable parser suite: **224/224 passed** (18 December 2026): 12 phrasings x 13 commands = 156, 40 alias checks, 9 invalid-line checks, 3 blank/comment checks, 16 full-example lines. Is mein uppercase, messy spacing, punctuation, word order, banao/bana do/kardo/dalo/laga do, size/position aur numeric modifiers shamil hain. Yeh result model training ka dawa nahin: actual parser tests hain.

Phone preview target: 390 x 844. Canvas 1080 x 1080. Actual Redmi 8 hardware test nahin hua; modern Android Chrome mein standard Canvas 2D, Blob aur localStorage istemal hote hain.

## Hosting
GitHub Pages: Settings > Pages > Deploy from a branch > main > / (root). `index.html` edit aur commit karo; Pages nayi version deploy karega. Koi external font, CDN dependency ya API key nahin.
