# Mirzaimg

Mohd Sohail Baig ki apni Roman Urdu image coding zubaan.

**App:** https://mohdsohailbaig786-lab.github.io/mirzaimg/

Yeh AI model nahin aur training/API ki zaroorat nahin: yeh lafzon ko samajhne wala deterministic parser aur canvas renderer hai. Shapes, alfaaz aur posters browser mein bante hain. Koi server, paid API, signup, tracking, music ya watermark nahin. Internet pehli baar Pages se file kholne ke liye chahiye; index.html download karke locally bhi khol sakte hain.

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

Jagah: beech mein, upar, neeche, dayein, bayein; inhen mila sakte hain. Size: bada, chhota, darmiyana. Zyada control: `circle banao x 540 y 350 size 120`. Coordinates 0–1080; size 1–1080. Circle ka size radius, text ka size font pixels, border ka size motai hai. Baqi shapes ka size aadhi chaudai ke qareeb hai. Bohat bada size ya edge par shape canvas se kat sakta hai.

Text ko quotes mein rakhna behtar hai: `text likho "sunehra circle" safed`. Quotes ke andar rang/hukm ke lafz bhi text hi rehte hain. Seedha `text likho Salaam` bhi chalega. Numeric modifiers ke sath text quotes mein lazmi. Text aik line mein available chaudai par fit hota hai. `//` se shuru line comment hai. 200 lines aur har line 500 harf ki had.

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
