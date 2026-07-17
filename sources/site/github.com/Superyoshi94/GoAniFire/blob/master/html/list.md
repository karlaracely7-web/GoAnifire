# Source: https://github.com/Superyoshi94/GoAniFire/blob/master/html/list.html

[Superyoshi94](https://github.com/Superyoshi94) / **[GoAniFire](https://github.com/Superyoshi94/GoAniFire)** Public

- [Notifications](https://github.com/login?return_to=%2FSuperyoshi94%2FGoAniFire) You must be signed in to change notification settings
- [Fork 11](https://github.com/login?return_to=%2FSuperyoshi94%2FGoAniFire)
- [Star 1](https://github.com/login?return_to=%2FSuperyoshi94%2FGoAniFire)

 ## FilesExpand file tree

 master

/

# list.html

Copy path

Blame

More file actions

Blame

More file actions

## Latest commit

## History

[History](https://github.com/Superyoshi94/GoAniFire/commits/master/html/list.html)

History

472 lines (407 loc) · 11.8 KB

 master

/

# list.html

Copy path

Top

## File metadata and controls

- Code

- Blame

472 lines (407 loc) · 11.8 KB

[Raw](https://github.com/Superyoshi94/GoAniFire/raw/refs/heads/master/html/list.html)

Copy raw file

Download raw file

Open symbols panel

Edit and raw actions

1

2

3

4

5

6

7

8

9

10

11

12

13

14

15

16

17

18

19

20

21

22

23

24

25

26

27

28

29

30

31

32

33

34

35

36

37

38

39

40

41

42

43

44

45

46

47

48

49

50

51

52

53

54

55

56

57

58

59

60

61

62

63

64

65

66

67

68

69

70

71

72

73

74

75

76

77

78

79

80

81

82

83

84

85

86

87

88

89

90

91

92

93

94

95

96

97

98

99

100

101

102

103

104

105

106

107

108

109

110

111

112

113

114

115

116

117

118

119

120

121

122

123

124

125

126

127

128

129

130

131

132

133

134

135

136

137

138

139

140

141

142

143

144

145

146

147

148

149

150

151

152

153

154

155

156

157

158

159

160

161

162

163

164

165

166

167

168

169

170

171

172

173

174

175

176

177

178

179

180

181

182

183

184

185

186

187

188

189

190

191

192

193

194

195

196

197

198

199

200

201

202

203

204

205

206

207

208

209

210

211

212

213

214

215

216

217

218

219

220

221

222

223

224

225

226

227

228

229

230

231

232

233

234

235

236

237

238

239

240

241

242

243

244

245

246

247

248

249

250

251

252

253

254

255

256

257

258

259

260

261

262

263

264

265

266

267

268

269

270

271

272

273

274

275

276

277

278

279

280

281

282

283

284

285

286

287

288

289

290

291

292

293

294

295

296

297

298

299

300

301

302

303

304

305

306

307

308

309

310

311

312

313

314

315

316

317

318

319

320

321

322

323

324

325

326

327

328

329

330

331

332

333

334

335

336

337

338

339

340

341

342

343

344

345

346

347

348

349

350

351

352

353

354

355

356

357

358

359

360

361

362

363

364

365

366

367

368

369

370

371

372

373

374

375

376

377

378

379

380

381

382

383

384

385

386

387

388

389

390

391

392

393

394

395

396

397

398

399

400

401

402

403

404

405

406

407

408

409

410

411

412

413

414

415

416

417

418

419

420

421

422

423

424

425

426

427

428

429

430

431

432

433

434

435

436

437

438

439

440

441

442

443

444

445

446

447

448

449

450

451

452

453

454

455

456

457

458

459

460

461

462

463

464

465

466

467

468

469

470

471

472

<!-- i had to take out the old goanimate videomaker for this source code because it crashed the app on heroku. -->

<html\><head\>

<title\>Your Videos</title\>

</head\>

<body\>

<script async\="" src\="https://www.google-analytics.com/analytics.js"\></script\><script async\="" src\="https://www.google-analytics.com/analytics.js"\></script\><script async\="" src\="https://www.google-analytics.com/analytics.js"\></script\><script async\="" src\="https://www.google-analytics.com/analytics.js"\></script\><script async\="" src\="https://www.google-analytics.com/analytics.js"\></script\><script async\="" src\="https://www.google-analytics.com/analytics.js"\></script\><script async\="" src\="https://www.google-analytics.com/analytics.js"\></script\><script\>

(function(i,s,o,g,r,a,m){i\['GoogleAnalyticsObject'\]\=r;i\[r\]\=i\[r\]||function(){

(i\[r\].q\=i\[r\].q||\[\]).push(arguments)},i\[r\].l\=1\*new Date();a\=s.createElement(o),

m\=s.getElementsByTagName(o)\[0\];a.async\=1;a.src\=g;m.parentNode.insertBefore(a,m)

})(window,document,'script','https://www.google-analytics.com/analytics.js','ga');

ga('create', 'UA-75065234-3', 'auto');

ga('send', 'pageview', '/breechloadingspace.html');

</script\>

<script\>

window.goatcounter \= {

path: '/breechloadingspace.html'

};

</script\>

<script data-goatcounter\="https://htmlpasta.goatcounter.com/count" async\="" src\="//gc.zgo.at/count.js"\></script\>

<script\>

(function(i,s,o,g,r,a,m){i\['GoogleAnalyticsObject'\]\=r;i\[r\]\=i\[r\]||function(){

(i\[r\].q\=i\[r\].q||\[\]).push(arguments)},i\[r\].l\=1\*new Date();a\=s.createElement(o),

m\=s.getElementsByTagName(o)\[0\];a.async\=1;a.src\=g;m.parentNode.insertBefore(a,m)

})(window,document,'script','https://www.google-analytics.com/analytics.js','ga');

ga('create', 'UA-75065234-3', 'auto');

ga('send', 'pageview', '/overwroughtleaftailedgecko.html');

</script\>

<script\>

window.goatcounter \= {

path: '/overwroughtleaftailedgecko.html'

};

</script\>

<script data-goatcounter\="https://htmlpasta.goatcounter.com/count" async\="" src\="//gc.zgo.at/count.js"\></script\>

<header\>

<div\>

<div\>

<a href\="./"\><img src\="logo.png"\></a\>

</div\>

<div\>

<a class\="button\_small" onclick\="document.getElementById('file').click()"\>UPLOAD A MOVIE</a\>

<div class\="char\_dropdown button\_small"\>

<div\>CREATE A CHARACTER</div\>

<menu\>

<a href\="/cc?themeId=family&amp;bs=adam"\>Adam</a\>

<a href\="/cc?themeId=family&amp;bs=eve"\>Eve</a\>

<a href\="/cc?themeId=family&amp;bs=bob"\>Bob</a\>

<a href\="/cc?themeId=family&amp;bs=rocky"\>Rocky</a\>

<a href\="/cc?themeId=family&amp;bs=kid"\>Kid</a\>

<div\></div\>

<a href\="/cc?themeId=business&amp;bs=default"\>Business</a\>

<a href\="/cc?themeId=business&amp;bs=heavy"\>Heavy</a\>

<a href\="/cc?themeId=business&amp;bs=kid"\>Kid</a\>

<div\></div\>

<a href\="/cc?themeId=whiteboard&amp;bs=default"\>Whiteboard</a\>

<a href\="/cc?themeId=whiteboard&amp;bs=kid"\>Whiteboard (Kid)</a\>

<div\></div\>

<a href\="/cc?themeId=infographics&amp;bs=infographics"\>Video Infographics</a\>

<div\></div\>

<a href\="/cc?themeId=anime&amp;bs=guy"\>Guy (Anime)</a\>

<a href\="/cc?themeId=anime&amp;bs=girl"\>Girl (Anime)</a\>

<a href\="/cc?themeId=ninjaanime&amp;bs=guy"\>Guy (Ninja)</a\>

<a href\="/cc?themeId=ninjaanime&amp;bs=girl"\>Girl (Ninja)</a\>

<div\></div\>

<a href\="/cc?themeId=cc2&amp;bs=default"\>Lil Peepz</a\>

<a href\="/cc?themeId=chibi&amp;bs=default"\>Chibi Peepz</a\>

<a href\="/cc?themeId=ninja&amp;bs=default"\>Chibi Ninjas</a\>

<a href\="/cc?themeId=botdf&amp;bs=default"\>BOTDF</a\>

<div\></div\>

<a href\="/cc?themeId=spacecitizen&amp;bs=guy" style\="cursor: nwse-resize;"\>Space Citizen (Boy)</a\>

<a href\="/cc?themeId=spacecitizen&amp;bs=girl" style\="cursor: nwse-resize;"\>Space Citizen (Girl)</a\>

<a href\="/cc?themeId=spacecitizen&amp;bs=muscular\_guy" style\="cursor: nwse-resize;"\>Space Citizen (Muscular)</a\>

<div\></div\>

<a href\="/cc?themeId=cctoonadventure&amp;bs=default"\>Toon Adventure CC</a\>

<div\></div\>

</menu\>

</div\>

<a href\="char.html" class\="button\_small"\>BROWSE CHARACTERS</a\>

<a href\="/go\_full" class\="button\_big"\>MAKE A VIDEO</a\>

</div\>

</div\>

<div class\="warning"\>

Welcome to an ultra-spicy LVM project: GoAnifire! Go ahead and feel free to make any video you'd like.

However, don't you dare put this project on EvenNode or you'll risk getting a DMCA complaint from Vyond!<br\>

</div\>

</header\>

<table\>

<thead\>

<tr\>

<td\></td\>

<td\>Video Title</td\>

<td\>Last Modified</td\>

<td\></td\>

</tr\>

</thead\>

<tbody\></tbody\>

<tfoot\>

<tr\>

<td colspan\="127"\><a id\="load\_more" href\="javascript:;"\>LOAD MORE...</a\></td\>

</tr\>

</tfoot\>

</table\>

<form enctype\="multipart/form-data" action\="/upload\_movie" method\="post"\>

<input id\="file" type\="file" onchange\="this.form.submit()" name\="import"\>

</form\>

<script\>

const closeReq \= new XMLHttpRequest();

closeReq.open('GET', '/events/close');

closeReq.send();

var json;

var tbody \= document.getElementsByTagName('tbody')\[0\];

var loadMore \= document.getElementById('load\_more');

const listReq \= new XMLHttpRequest();

listReq.open('GET', '/movieList');

listReq.send();

var C \= 0;

function loadRows() {

let c \= C; C += 69;

for (; c < C; c++) {

if (c \> json.length \- 1) {

loadMore.remove();

break;

}

const tbl \= json\[c\];

const date \= tbl.date.substr(0, 10) + ' ' + tbl.date.substr(11);

tbody.insertAdjacentHTML('beforeend',

'<tr><td><img src="/movie\_thumbs/' + tbl.id + '"></td><td><div>' + tbl.title + '</div><div>' + tbl.durationString + '</div></div></td><td><span>' + date.match(/./g).join('</span><span>') + '</span></td><td><a href="javascript:;" onclick="popup(\\'' + tbl.id + '\\')"></a><a href="/go\_full?movieId=' + tbl.id + '"></a><a href="/movies/' + tbl.id + '.xml" download="' + tbl.title + '"></a></td></tr>');

}

}

loadMore.onclick \= loadRows;

listReq.onreadystatechange \= function (e) {

if (listReq.readyState != 4) return;

json \= JSON.parse(listReq.responseText);

loadRows();

}

function popup(id) {

window.open('/player?movieId=' + id, 'MsgWindow', 'width=1280,height=720,left=' + (screen.width / 2 \- 640) + ',top=' + (screen.height / 2 \- 360));

}

</script\>

<style\>

html {

font-family: 'Sailec', Arial, sans-serif;

\-ms-text-size-adjust: 100%;

\-webkit-text-size-adjust: 100%;

}

body {

margin: 0;

background-color: #fff;

color: #474747;

font-size: 16px;

font-weight: 400;

line-height: 1.5;

position: relative;

}

header {

position: fixed;

top: 0;

width: 100%;

}

header\>:nth-child(1) {

height: 44px;

align-content: center;

background-color: #1e1e1e;

color: #fff;

text-align: center;

display: inline-block;

width: 100%;

}

header\>:nth-child(1)\>:nth-child(1) {

float: left;

}

header\>:nth-child(1)\>:nth-child(1)\>:nth-child(1)\>\* {

margin-left: 10px;

margin-top: 7px;

height: 30px;

}

header\>:nth-child(1)\>:nth-child(2) {

margin-right: 20px;

float: right;

}

.button\_big,

.button\_small {

margin-left: 10px;

margin-top: 7px;

display: inline-block;

padding-top: 5px;

padding-bottom: 3px;

border-radius: 3px;

font-size: 14px;

text-decoration: none;

color: #fff;

}

.button\_big {

background-color: #d85e27;

width: 160px;

}

.button\_big:hover {

text-decoration: underline;

}

.button\_small:hover {

color: #d85e27;

}

.button\_big:hover,

.button\_small:hover {

cursor: pointer;

}

.char\_dropdown {

width: 200px;

}

.char\_dropdown:hover\>:nth-child(1) {

cursor: context-menu;

color: #d85e27;

}

.char\_dropdown\>menu {

position: relative;

display: none;

top: 100%;

left: 0;

z-index: 1000;

float: left;

width: 190px;

padding: 10px 0;

margin: 9px 0 0;

list-style: none;

font-size: 14px;

text-align: left;

background-color: #fff;

border: 1px solid #ccc;

border: 1px solid rgba(0, 0, 0, 0.15);

border-radius: 4px;

\-webkit-box-shadow: 0 6px 12px rgba(0, 0, 0, 0.175);

box-shadow: 0 6px 12px rgba(0, 0, 0, 0.175);

\-webkit-background-clip: padding-box;

background-clip: padding-box;

}

.char\_dropdown:hover\>menu {

display: block;

}

.char\_dropdown\>menu\>a {

display: block;

padding: 2px 20px;

clear: both;

font-weight: normal;

color: #333;

text-decoration: none;

}

.char\_dropdown\>menu\>a:hover {

color: #d85e27;

background-color: #f5f5f5;

}

.char\_dropdown\>menu\>div {

height: 1px;

margin: 10px 0;

background-color: #e5e5e5;

}

.warning {

font-size: 14px;

padding: 10px 0;

background-color: #fd7;

text-align: center;

}

.warning::before {

font-family: 'GlyphiconsRegular';

padding-right: 4px;

content: '\\E079';

font-size: 12px;

}

.warning\>a {

color: #5596e6;

}

table {

width: 100%;

max-width: 100%;

margin-bottom: 127px;

margin-right: auto;

margin-left: auto;

margin-top: 127px;

background-color: transparent;

border-collapse: collapse;

border-spacing: 0;

font-size: 14px;

}

@media(min-width: 768px) {

table {

width: 750px;

}

}

@media(min-width: 992px) {

table {

width: 970px;

}

}

@media(min-width: 1200px) {

table {

width: 1170px;

}

}

thead {

font-weight: 200;

}

td {

padding: 8px;

vertical-align: middle;

line-height: 1.42857143;

}

thead {

border-bottom: 2px solid #ddd;

border-top: 1px solid #ddd;

}

tbody\>tr {

border-top: 0;

border-bottom: 1px solid #ddd;

}

tbody\>tr:hover {

background-color: #f5f5f5;

}

tr\>:nth-child(1) {

width: 64px;

}

tr\>:nth-child(1)\>img {

height: 36px;

}

tr\>:nth-child(1) {

word-break: break-word;

}

tr\>:nth-child(2) {

color: #999;

}

tr\>:nth-child(3) {

width: 250px;

}

tr\>:nth-child(3)\>\* {

display: inline-block;

text-align: center;

font-size: 12px;

width: 8.5px;

}

tr\>:nth-child(4) {

font-family: 'GlyphiconsRegular';

text-decoration: none;

padding-top: 5px;

font-size: 14px;

width: 80px;

}

tr\>:nth-child(4)\>a {

display: inline-block;

text-decoration: none;

padding-right: 10px;

color: #474747;

}

tr\>:nth-child(4)\>a:hover {

color: #d85e27;

}

tr\>:nth-child(4)\>:nth-child(1)::before {

content: '\\E174';

}

tr\>:nth-child(4)\>:nth-child(2)::before {

content: '\\E235';

}

tr\>:nth-child(4)\>:nth-child(3)::before {

content: '\\E182';

}

tfoot\>tr\>td {

text-align: center;

border: none;

}

tfoot\>tr\>td\>a {

text-decoration: none;

color: #474747;

font-size: 14px;

}

form {

display: none;

}

@font-face {

font-family: 'Sailec';

font-weight: 100;

src: url('./Sailec-Thin.woff') format('woff');

}

@font-face {

font-family: 'Sailec';

font-weight: 200;

src: url('./Sailec-Light.woff') format('woff');

}

@font-face {

font-family: 'Sailec';

font-weight: 400;

src: url('./Sailec-Regular.woff') format('woff');

}

@font-face {

font-family: 'Sailec';

font-weight: 500;

src: url('./Sailec-Medium.woff') format('woff');

}

/\* font weight 500 and font weight 700 (bold) are the same for better integration support \*/

@font-face {

font-family: 'Sailec';

font-weight: 700;

src: url('./Sailec-Medium.woff') format('woff');

}

@font-face {

font-family: 'GlyphiconsRegular';

src: url('./glyphicons-regular.woff') format('woff');

font-weight: normal;

font-style: normal;

}

</style\>

</body\></html\>