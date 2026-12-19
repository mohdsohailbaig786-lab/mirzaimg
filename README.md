# Mirzaimg v4

Mohd Sohail Baig ki apni Roman Urdu image coding zubaan.

App: https://mohdsohailbaig786-lab.github.io/mirzaimg/

Client-side canvas app: koi server, paid API, sign-up, music ya watermark nahin. Yeh deterministic drawing parser hai, AI image model nahin. Sirf optional Noto Nastaliq Urdu font Google Fonts se load hota hai. Drawing, photo aur scripts apne browser mein rehte hain.

## Shuru karo
Canvas size chuno, har line par aik hukm likho; preview khud badalta hai. PNG mehfooz karo asli selected size ka PNG deta hai. Aik line par aik hukm. Banao/bana do/kardo/laga do, word order, extra spaces, uppercase aur aam filler lafz supported hain. Anjaan lafzon par friendly error; baqi valid lines chalti rehti hain. Quotes text ke liye behtar hain. // comment line hai. Had: 200 lines, har line 500 harf.

## V4 — Islamic set aur effects

| Kaam | Misaal | Aliases / matlab |
|---|---|---|
| Mosque | masjid banao sunehra neeche bada | mosque; dome aur minarets, no faces |
| Hanging lantern | qandil bana do sunehra upar | kandil, lantern |
| Open book | kitab banao sunehra | kitaab, book; decorative open book, koi sacred text nahin |
| Glow | text likho YAQEEN sunehra chamak | glow, roshni; shape par bhi |
| Outline | text likho YAQEEN kinaara | kinara, outline; sirf text/Urdu |
| Gold text | sona likho "YAQEEN" | goldtext; gold-gradient fill |
| Mirror | aaina | aina, mirror; last item ki reflected copy |
| Duplicate | copy karo | duplicate, naqal; default 40px offset |
| Copy at pixels | copy karo x 700 y 900 | selected canvas ke andar coordinates |
| Snow | barf girti hai safed | snow; 30 scattered flakes |
| Leaves | patte banao hara | pattay, leaves; 30 scattered leaves |
| Named script | script bachao "Meri Masjid" | Enter se save; ya Saved scripts button |

Chamak/kinaara usi line par ya agli line par last item ko lagte hain. Glow selected rang ka halo hai; saaya kaala drop-shadow hai. Dono diye hon to glow ka shadow effect pehle aata hai. Sona likho actual Urdu haroof ke saath ho to Nastaliq text bhi bana sakta hai. Sona likho Roman Urdu ko translate nahin karta.

Aaina original ko rakhta hai aur canvas ki vertical middle line ke doosri taraf horizontally flipped copy banata hai. Center ka item center par overlap kar sakta hai; test ke liye bayein/dayein use karo. Copy original rakhta hai; x/y na do to 40 pixels aage/neeche. Repeated group ki copy poore group ko duplicate karti hai. Effects copy mein rehte hain. Wapas last copy hata sakta hai.

### Masjid Shorts example
Masjid Urdu Shorts button yeh 1080x1920 script aur size set karta hai:

~~~text
background kala
border banao sunehra
qandil banao sunehra x 220 y 230 size 65 chamak
aaina
masjid banao sunehra x 540 y 720 size 250 chamak
Urdu likho "یقین اور امید" sunehra y 1170 size 80
sona likho "YAQEEN AUR UMEED" y 1400 size 59 kinaara
text likho "Har nayi subah, aik nayi umeed." safed y 1590 size 32
~~~

## Apni scripts bachao, kholo, mitao
Editor ke neeche Apni scripts / Saved scripts kholo. Naam likho aur Script bachao / Save dabao. Ya script mein script bachao "Meri Masjid" likhkar us line par Enter dabao. Button ke naam field ko khaali rakho to aakhri save-command ka naam use hota hai. Preview redraw save ko khud execute nahin karta, taa-ke adhure naam aur font redraw par library overwrite na ho.

Kholo button script aur canvas format wapas lata hai. Mitao sirf woh saved entry delete karta hai; current editor nahin mitata. Same naam par explicitly save karne se overwrite hota hai. 20 scripts, har naam 1–60 harf aur har script 100,000 harf tak. Storage full/band ho to friendly message. Photo image file library mein save nahin hoti. Browser data clear karne, private browsing khatam karne ya device badalne par local scripts kho sakti hain. Koi cloud sync nahin.

## Purane commands sab mojood

| V1 hukm | Misaal / aliases |
|---|---|
| background | background kala; bg, pasmanzar |
| gradient | gradient laga do neela gulabi; rangdhalan |
| circle | sunehra circle bana do; gola, daera, daira |
| rectangle | rectangle banao hara; mustateel |
| square | square kardo laal; chokor, chaukor |
| ellipse | oval banao gulabi; baizvi |
| line | line kheencho sunehra; lakeer, lakir |
| star | star banao sunehra; sitara, sitaara |
| heart | dil banao gulabi |
| triangle | triangle banao neela; tikon, tikona |
| text | text likhho "Salaam" safed; likho, likhdo, likhna |
| border | border laga do sunehra; frame, hashiya |
| clear | canvas saaf kar do; clear, reset, mitado |

V2: chaand/moon/crescent, heera/diamond, phool/flower, mod/curve, photo dalo. Square banao laal phir square ghumao 45 aakhri shape ko ghumata hai; naam match hona chahiye. Degree -3600 se 3600. Halka (45%) ya halka 30; saaya. Koi bhi rang session-seeded random hue deta hai. Text likho SALAAM bada 100 bhi. Repeats: 5 star banao, teen circle chhote, star banao 5 baar; had 50, automatic grid explicit x/y se pehle.

Photo picker se 12 MB tak browser-readable image chuno, phir photo dalo bada beech mein. Aspect ratio rehta hai, size half-width. Rotation/opacity/shadow chalte hain. Photo server par nahin jati; refresh par dobara chuno. Photo hatao memory selection saaf karta hai.

V3: Urdu likho "صبر اور شکر" sunehra upar size 80; suraj/sooraj, badal/baadal, darakht/darakhat, pahad/pahar, barish/baarish, jhalar/jhaalar. Nature items rang/size/jagah accept karte hain. Tree tana bhoora, pattiyan selected rang ki. Barish 24 scattered drops, jhalar 9 flags.

Urdu actual Urdu script hai, translation nahin. RTL aur Noto Nastaliq Urdu 700 Google Fonts se, Noto Naskh Arabic/serif fallback. Font status editor par. Font load par redraw aur PNG se pehle bounded wait hota hai. Urdu ke liye bara font aur lines mein zyada faasla rakho.

Wapas/hatavo/hatao/undo last drawn item hata dete hain; repeat group atomic, background/gradient excluded. Sab saaf karo scene aur pending mix reset karta hai. Rang milao laal safed do named colors ka 50:50 RGB average hai (#f6a9a9), paint/pigment simulation nahin. Sirf next shape/text/border ko rang milta hai, us line ke rang ko override karta hai; background/gradient/photo mix consume nahin karte.

## Rang, size aur jagah
Kala/black, safed/white, sunehra/gold, laal/red, neela/blue, hara/green, gulabi/pink; normal drawing mein #RRGGBB bhi. Bada, chhota, darmiyana; beech mein, upar, neeche, dayein, bayein. Numeric x 540 y 350 size 120 bhi. Coordinates canvas ke pixels, size kam az kam 1. Circle size radius; text size font pixels; border size motai; baqi shapes half-width ke qareeb. Edge par bara item kat sakta hai. Lamba text available width mein fit hota hai.

Square 1080x1080, Shorts 1080x1920, Wide 1920x1080. Named positions adjust, numeric pixels khud adjust karo. Script aur format localStorage mein autosave hote hain; named library alag hai. Purane aur naye examples one tap par hain.

## Naya batch kaise jorein
Sab code index.html mein. COMMANDS config mein unique id, names, example, label. Help list automatic. Live render(o) switch mein drawing case, paintText mein text effects. ParseLine v4 wrapper; parseV3, parseV2 aur stable parseV1 pehle ke layers. COLORS, MODS, FILLERS, NUMBER_WORDS alag sections. Update scene, mirror/copy, undo, pending mix sambhalta hai. Library helpers explicit save/load/delete sambhalte hain. Purane renderV1/updateV1 reference hain, live UI unhein nahin chalata.

## Tests aur hosting
Console: Mirzaimg.selfTest() v1 224; advancedTest() v2 66; natureTest() v3 120; islamicTest() v4 100. Pehle 410 regression checks aur 100 naye parser checks hain. Drawing, glow, mirror/copy, font glyphs, local save/reload/delete aur PNG dimensions phone viewport par alag verify karo. Target 390x844; physical Redmi test nahin.

GitHub Pages main / root se deploy hota hai. No build step, server ya paid key. Optional Google Fonts hi external font dependency hai. Drawing aur saved scripts is device/browser mein rehte hain.


## V5 — tasbeeh, manzar aur apna size

- `tasbeeh banao sunehra bada`: daanon ka halqa aur tassel. x/y, size, rang sab chalte hain.
- `raat banao`, `subah banao`, `chaand raat banao`: poora simple manzar. Iske baad apna text/shape upar lagao.
- `circle banao sunehra dhabedar`: dhariyan. `square banao laal bindiyan`: dots. Akela `dhabedar` ya `bindiyan` agle shape par lagta hai.
- `sabse peeche` / `sabse aage`: aakhri banaye item ki layer badlo; pasmanzar se neeche nahin.
- `size karo 1200 900`: custom PNG canvas. Har taraf 128–4096 pixels, kul 8,388,608 pixels tak (phone ki memory bachane ke liye). Teen presets bhi hain.
- `gradient likho "SHUKR" sunehra laal`: do-rangi text. Urdu haroof quotes mein bhi de sakte hain.
- Nayi misaal: **Raat aur tasbeeh Shorts**.

Naye hukm parseLine ke V5 section mein hain; drawing render/renderScene mein aur tasbeeh COMMANDS config mein. Purana parser alag parseV4 mein barkarar hai.


## V5 speed aur accuracy pass

- Typing par 120ms ka chhota waqfa; be-wajah canvas dobara nahin banta.
- Har unique line + canvas size ka parse cache hota hai. Cache se fresh copies milti hain, is liye mix/rotate dusri lines ko kharab nahin karte.
- Wohi script/size/photo/font ho to redraw skip. Sirf naya item jura ho to wohi paint; purana item badle, undo/layer/size/photo/font badle to zaroori full redraw. Pattern tiles bhi reuse hoti hain.
- Decimal x/y/size ab theek rehte hain. Layer badalne ke baad copy/rotate/undo aakhri banaye item ko target karte hain. Clear pending mix aur pattern bhi hatata hai.
- Custom size command picker se aage hota hai: script mein size karo ho to woh final dimensions dega.
- PNG file name mein dimensions aur waqt shamil hain.

### Tests aur measurement
Browser console: selfTest, advancedTest, natureTest, islamicTest, batch5Test aur await Mirzaimg.accuracyTest(). In sab ko Mirzaimg object par call karo. Accuracy suite chaar canvas formats (square, Shorts, wide, custom 1200x900), aliases, mixed modifiers, unknown words, long lines, comments, quotes, decimals, repeats/undo/layers aur cache invalidation check karti hai. Photo render checks ke liye pehle photo chuno. Yeh tests script/format ko aakhir mein wapas rakhte hain.

390x844 browser viewport, 1080x1080 canvas, 63-line script, 12 repeated 5-star groups, 48 circles, uploaded photo aur text: 25 iterations, pehli 5 warmup nikaal kar 20 ka median. CPU parse + Canvas drawing-command submission time, GPU paint/PNG encoding nahin; physical Redmi 8 measurement nahin. Baseline vs optimized: script-change 1.50 -> 0.60ms (0.90ms / 60% kam); unchanged 1.20 -> <0.10ms (timer par 0); append-shape 1.50 -> 0.20ms (1.30ms / taqreeban 87% kam). Device/browser ke mutabiq natije badlenge.


## Bari scripts: responsiveness pass

500 se zyada expanded items hon to drawing hidden staging canvas mein taqreeban 4ms ke chunks mein hoti hai. Purani preview tab tak nazar aati hai; nayi typing purana job cancel kar sakti hai. Sirf sabse naya result lagta hai. Status ban rahi hai se ban gayi hota hai. PNG button drawing mukammal hone ka intezar karta hai. Circle/star/ellipse/triangle ki Path2D geometry bounded cache mein reuse hoti hai. Koi naya drawing command nahin jora gaya.

111-line stress script: 2,880 patterned repeated shapes, 97 photo placements, text; uploaded 263,555-byte PNG; 390x844 viewport, 1080x1080 canvas. 12 runs, 3 warmups nikaal kar median9:
- Pehle synchronous update: 5.50ms. Naye build ka update dispatch: taqreeban 1.40ms.
- Timer responsiveness probe: 22.00 -> 5.40ms; maximum 23.40 -> 6.80ms. Yeh actual keyboard latency nahin, event-loop scheduling ka proxy hai.
- Naye build ka poora staged result: median22.90ms, slices taqreeban4ms. Purane synchronous command submission ke5.50ms se completion tez nahin; browser ko beech mein input process karne ka waqt dene ki wajah se wall time barhta hai. Is trade-off ko chhupaya nahin gaya. GPU completion/PNG encoding shamil nahin; physical Redmi8 test nahin. Device par numbers badlenge.

Final checks: 3,009/3,009 pass. Pehle224+66+120+100+86 tests, aur await Mirzaimg.deepAccuracyTest() ke2,413 checks (is mein accuracyTest bhi shamil hai; dono ko double-count na karo). Photo checks ke liye pehle photo chuno. Deep tests mein chaar canvas formats, heavy cancellation, latest edit wins, resize, geometry cache, aur12 rapid input events ko aik debounced job mein jorna verify hota hai.


## V6 · Marhala A (19 behtariyan)

['mota likho "SABR" sunehra','jhuka likho "Shukr"','gol likho "ALHAMDULILLAH"','khatt badlo serif','text likho "YAQEEN" faasla 8','list likho "Sabr | Shukr | Dua"','text likho "Sukoon" saaya','waqt likho','circle banao gehra laal','circle banao roshan hara','star banao jamuni','tree banao bhura','moon banao chaandi','rang badlo jamuni','sarkao x 20 y -30','bada karo','chhota karo','photo ghumao 30','photo ki shakal circle']

Misaal mein quoted text apne alfaaz se badlo. List mein | ya \n se nayi line. Khatt badlo serif / round / handwriting / sans agli Roman text par; Urdu Nastaliq apni jagah. Sarkao x/y relative pixels; bada/chhota default 1.25 guna, optional factor 0 se bara aur 10 tak. Photo ki shakal circle/star/heart aur photo ghumao degree; pehle photo chuno. Gehra 30% shade, roshan 30% tint. Font internet na ho to serif/cursive/system fallback rehta hai.

Test: Mirzaimg.verifyPhases() tamam pehle ke suites aur naye checks chalata hai. Photo ke 4 checks ke liye synthetic non-face fixture istemal hota hai, asli photo wapas restore hoti hai.


## V6 · Marhala B (16 behtariyan)

- `titli banao`
- `machli banao`
- `parinda banao`
- `gubbara banao`
- `raasta banao`
- `bijli banao`
- `mor banao`
- `shaam banao`
- `fajr banao`
- `barsaat banao`
- `bahar banao`
- `andhera banao`
- `dhund banao`
- `roshni banao`
- `perda banao` ke saath koi rang do.
- `jhilmil banao`

Mor banao ab peacock silhouette hai; purani muri lakeer ke liye mod / curve banao istemal karo. Internal curve id compatibility ke liye qayam hai. Jaan-daron mein chehre/ankhen nahin. Jhilmil preview ki halki twinkle reduced-motion mein band; PNG static rehta hai. Worker sparkles ki geometry banata hai; Worker na ho ya ?fallback=1 ho to wohi geometry main thread par. Pehle wali parser, pattern aur geometry caches aur heavy-scene chunking qayam hain.

Is marhale mein 3,009 purane checks + 586 naye checks = 3,595/3,595 pass (synthetic non-face photo fixture shamil).


## V6 · Marhala C (15 editor behtariyan)

36. Dobara: script mein wapas ke baad dobara se woh item wapas.
37. Editor mein line numbers aur scroll-sync gutter.
38. Error button par tap se us line ka selection.
39. Typing ke dauran hukm ki tajaveez; suggestion par tap se line bhar jati hai.
40. TXT mehfooz karo: script ki .txt file.
41. TXT kholo: 100 KB tak .txt; purane browser mein FileReader fallback.
42. line hatao 3: teesri line aur yeh delete directive khud hat jata hai; 1–200 ki had.
43. Script copy karo; Share button native Web Share jab milay, warna clipboard/Copy selection fallback.
44. Canvas par do ungli pinch zoom; aik ungli pan jab zoom ho. Zoom +, Zoom −, Fit bhi hain.
45. Poora preview: native fullscreen, na milay to CSS fullscreen. Band button ya Escape.
46. Wapas/Dobara editor buttons aur Ctrl+Z/Ctrl+Shift+Z. Yeh typing history hai; script ka wapas/dobara drawn-item history hai.
47. Tasveeri madad gallery: har hukm ke saath chhoti canvas misaal, idle waqt mein banti hai.
48. Counter: expanded items aur grouped scenes ki ginti (scene aik group hai).
49. Saved scripts mein naya naam likho, Naam badlo dabao. Duplicate naam mana hai.
50. Koi bhi tasveer banao: tayari shuda achhe manzaron mein se random idea. Faces/music/watermark nahin.

### Naya technical dhang, purane phone ka rasta

UI aur persistence ES module mein alag scope mein hain; purana parser/render API compatibility bridge se qayam hai. IndexedDB library ko localStorage ki purani scripts se migrate/merge karta hai. Local copy bhi rehti hai; IndexedDB na ho ya na khul sake to localStorage; dono band hon to save error saaf nazar aata hai. Yeh device-local data hai, online sync nahin. requestIdleCallback na ho to setTimeout. Optional Google Fonts na aayen to system/serif/cursive fallbacks; Urdu ka pehla Nastaliq setup nahin badla.

1,000 se zyada simple expanded items (circle/square/star + background, bina advanced styling) ke liye Worker vector scene tayyar karta hai; main canvas par aik atomic image paint hoti hai. Worker unavailable/failed ho, ya scene supported subset se bahar ho, to pehle ka cancellable chunked Canvas renderer chalta hai. Photo/text/pattern scenes ka asal renderer aur bounded parser/pattern/geometry caches qayam hain. OffscreenCanvas lazmi dependency nahin. Worker ki purani job nayi typing ko overwrite nahin karti.

URL ke aakhir mein ?fallback=1 lagao: Worker, IndexedDB, Web Share, modern clipboard, requestIdleCallback aur native fullscreen ke alternate raste test hote hain. Pointer zoom buttons bhi hamesha rehte hain.

### Verification

Browser console mein: await Mirzaimg.verifyPhases(); phir await Mirzaimg.verifyEditor(). Pehla 3,725 checks (3,009 asal regression +716 naye), doosra 92 UI/storage/worker checks. Jama 3,817/3,817 (100%) final build mein normal aur forced fallback dono par pass. Phone viewport 390x844, horizontal overflow nahin. Is mein synthetic non-face photo fixture, autocomplete, error jump, pinch/reset, random scenes, gallery, temporary save/rename/delete, heavy-worker result aur stale-job cancellation shamil hain. Physical Redmi 8 hardware par measurement ka daawa nahin. Test saved script ko restore karta hai aur temporary library entry mita deta hai.


### Lafzon ki tarteeb aur text case

Final grammar pass mein 57 mazeed checks: rang jamuni badlo / badlo rang jamuni, khatt serif badlo / badlo round khatt, karo bada, kar do chhota, photo star ki shakal, aur shakal heart photo ki. Naye text styles unquoted alfaaz ka asal letter-case bhi bachate hain. Purane filler rules qayam: exact alfaaz ke liye quotes behtar hain. Mor karo / mor kar do bhi peacock banate hain. Final jama: 3,009 purane +716 naye parser/render checks +92 editor/storage/worker checks =3,817/3,817.
