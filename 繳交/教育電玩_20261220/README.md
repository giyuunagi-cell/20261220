---
title: 程式設計與實習（一）：期末專案　教育電玩　作業筆記

---


# 程式設計與實習（一）：期末專案　教育電玩　作業筆記

:::info
🌐 **作品網站（可直接執行）**：https://giyuunagi-cell.github.io/20261220/
📦 **程式碼壓縮檔下載**：https://giyuunagi-cell.github.io/20261220/%E7%B9%B3%E4%BA%A4/%E6%95%99%E8%82%B2%E9%9B%BB%E7%8E%A9_20261220/%E6%95%99%E8%82%B2%E9%9B%BB%E7%8E%A9_20261220_%E7%A8%8B%E5%BC%8F%E7%A2%BC.zip
💻 **GitHub 原始碼**：https://github.com/giyuunagi-cell/20261220
📝 **HackMD 筆記**：https://hackmd.io/@chenhongyi/rytMzXSWmg
:::

## 詢問AI_1

> 需求卡｜結果：成功｜2026/12/20 10:54:30

:::success
```tex!
【角色】你是熟悉＿＿（p5.js／three.js）的教育遊戲設計師，請用大一同學聽得懂的話說明你做了什麼
【本專案需求書】
1. 做一款和教學有關的電動玩具網頁：用 three.js 做 3D，或用 p5.js 圖片精靈做 2D，二選一。
2. 說清楚給幾歲（哪個年級）的學生、學什麼內容；遊戲裡要有問答或測驗等學習活動，題目至少 10 題，放在 data/questions.csv。
3. 至少 3 個遊戲場景（例如開場、關卡、結局），場景之間要有轉換。
4. 要有劇本：開場故事、角色、過程中的台詞或提示文字，以及成功和失敗兩種結局。
5. 要有計分或獎懲回饋：答對、答錯要有不同的畫面和音效。
6. 電腦和手機都能玩，放上 GitHub Pages。
7. 參考內容①：設計一個動畫，角色有玩家、提問者 1、提問者 2、提問者 3。
8. 參考內容②：每個提問者有兩個題目；玩家接近提問者時，從題庫抽題顯示並詢問玩家。
9. 參考內容③：設計一個提示角色，玩家不知道答案時可以請它出來，提出提示說明，幫助玩家解決問題。
10. 完成「專案報告書.md」：教學對象、教學內容與學習目標、設計理念、玩法、場景、劇本、素材來源、AI 協作歷程、測試與反思。
【目標】做一款教「＿＿（科目、單元）」的電動玩具，給＿＿歲（＿年級）學生玩，玩家要＿＿（玩法一句話）
【使用對象】＿＿歲的學生，在＿＿（課堂／家裡）用＿＿（電腦／平板／手機）玩，一局大約＿＿分鐘
【內容】場景：①＿＿（開場）②＿＿（關卡）③＿＿（結局）；角色：玩家＿＿、提問者 1～3（＿＿造型）、提示小幫手＿＿；題目在 data/questions.csv（題目, 選項A～D, 答案, 提示），每位提問者從題庫抽 2 題
【版面】全螢幕；分數放左上角；題目框在畫面＿＿；手機直立時＿＿
【互動】開場按「開始」進入＿＿；用＿＿移動；接近提問者時停下來，依序問 2 題；不知道答案時按「提示」，提示小幫手出現並說明＿＿；答對＿＿（畫面＋音效），答錯＿＿；＿＿題後進入結局：答對＿＿題以上是成功結局，否則是失敗結局，可以再玩一次
【限制】只用 lib/ 裡的＿＿（p5.min.js 或 three.module.js），不要用 CDN；圖片音效放 assets/、用相對路徑；請給我完整的檔案內容並註明檔名，每一段程式都加中文註解

【回覆方式】
請提供修改後「完整」的檔案內容（不要只給片段），並註明檔名；最後用繁體中文三行以內說明你改了什麼。
```
:::

## 詢問後_程式碼_1
::::spoiler 按下顯示_程式碼_1
:::info
**data/questions.csv**
```csv
題目,選項A,選項B,選項C,選項D,答案,提示,難度
跑壘員從本壘出發，第一個要跑到哪裡？,一壘,二壘,三壘,投手丘,A,跑壘的順序是從本壘開始，先到離它最近的一壘。,入門
打者把球打出去後，什麼時候可以開始跑向一壘？,裁判說開始才跑,球打進場內後就可以跑,一定要等球停下來,先跑再打,B,球打出去後，打者就要開始跑向一壘。,入門
跑壘員踩到一壘後，下一個壘包是哪一個？,本壘,三壘,二壘,投手丘,C,跑壘方向是本壘、一壘、二壘、三壘，再回本壘。,入門
跑壘員依序跑完四個壘包並回到本壘，球隊得到什麼？,一分,三分,出局一次,沒有分數,A,安全回到本壘就能替球隊拿下一分。,入門
棒球比賽中，誰負責判斷安全上壘或出局？,捕手,跑壘員,教練,裁判,D,穿著裁判服的人負責依照規則做判決。,入門
跑壘員跑向一壘時，守備員先拿球踩到一壘壘包，跑壘員會怎樣？,安全上二壘,出局,得到一分,重新打一次,B,打者跑向一壘時，守備方可先持球踩壘讓打者出局。,進階
跑壘員安全到達二壘後，接下來可以往哪裡跑？,回休息區,投手丘,三壘,界外區,C,安全到二壘後，前進方向是三壘。,進階
跑壘員站在一壘，打者把球打進界外區，通常怎麼判？,界外球，跑者回到原來的壘包,立刻得到一分,跑者直接出局,比賽結束,A,界外球通常不算有效擊球，跑壘員回到原壘。,進階
跑壘員已經踩到一壘，為什麼要繼續留意守備員？,因為球場要打掃,守備員可能把球傳向一壘,要找下一位打者,不能站在壘包上,B,守備員可能傳球到一壘，跑壘員要聽裁判判決並注意安全。,進階
打出去的球落在界內線上，通常算什麼球？,界外球,界內球,死球,三振,B,界線也是界內的一部分，球碰到線算界內球。,進階
守備員在球落地前接住打者打出的高飛球，打者會怎樣？,得到兩分,安全上壘,換打者打,出局,D,球還沒落地就被接住，這叫接殺，打者出局。,挑戰
跑壘員離開壘包後，守備員持球碰到他，通常會怎樣？,安全回本壘,得到一分,跑壘員出局,重新投球,C,跑壘員沒有踩在壘包上時被持球的守備員碰到，可能會出局。,挑戰
一個半局中守備方造成第三個出局後，接下來會怎樣？,雙方交換攻守,跑者加一分,同一打者重打,比賽立刻結束,A,每半局有三個出局數，第三個出局後攻守交換。,挑戰
跑壘員漏踩一個壘包後繼續前進，守備方可以怎麼做來要求判決？,直接要求加分,拿球踩回漏掉的壘包並提出申訴,把球交給觀眾,請跑壘員重跑,B,裁判可以依守備方的申訴判斷跑壘員是否漏踩壘包。,挑戰
一壘有跑壘員時，打者打出內野滾地球，跑者為什麼通常要往二壘跑？,因為打者也要跑向一壘,二壘比較靠近本壘,裁判要求所有人跑步,跑者要幫忙撿球,A,打者要跑上一壘，原本的一壘跑者就需要往二壘前進。,挑戰
外野手接住高飛球後，一壘跑壘員要先做什麼才能往前跑？,等裁判吹哨,直接跑向三壘,先碰回原來的一壘再跑,回休息區,C,接殺後要先觸回原壘，這個動作叫觸壘再跑。,高手
滿壘時打者獲得四壞球保送，三壘跑壘員為什麼會得分？,壘上跑者都必須往前推進一個壘包,打者打出全壘打,裁判額外送一分,三壘跑者可以直接回休息區,A,滿壘時打者保送上壘，三壘跑者被迫前進並回到本壘。,高手
打者把球打過外野全壘打牆，而且球在界內，通常會怎樣？,判成界外球,判為全壘打，壘上跑者可回本壘,打者直接出局,比賽立即結束,B,球飛越界內的全壘打牆就是全壘打，跑者可以依序跑回本壘。,高手
投手投出四個壞球後，打者可以怎麼做？,直接出局,跑向三壘,保送上一壘,再打一次,C,四個壞球會讓打者保送上一壘。,高手
捕手穩穩接住打者的第三個好球，打者通常會怎樣？,得到一分,三振出局,自動安全上壘,跑向三壘,B,三個好球被捕手接住，打者通常會三振出局。,高手
```
:::
:::info
**index.html**
```html=
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
	<meta charset="UTF-8">
	<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
	<meta name="theme-color" content="#102b32">
	<title>棒球小勇者：壘包規則大挑戰</title>
	<style>
		/* 設定全頁色彩、字型與不讓頁面捲動的遊戲版面。 */
		:root {
			color-scheme: dark;
			font-family: "Trebuchet MS", "Microsoft JhengHei", sans-serif;
			background: #102b32;
			color: #fffdf4;
			font-synthesis: none;
			--ink: #fffdf4;
			--muted: #d3e2d9;
			--lime: #d7f36a;
			--orange: #ff9a57;
			--panel: rgba(15, 39, 43, .9);
			--line: rgba(255, 253, 244, .24);
		}
		* { box-sizing: border-box; }
		html, body { width: 100%; height: 100%; margin: 0; overflow: hidden; }
		body { min-height: 100svh; background: #102b32; }
		button { font: inherit; }

		/* 讓 3D 球場鋪滿視窗，所有操作介面浮在畫布上方。 */
		#game { position: fixed; inset: 0; overflow: hidden; background: #8bc7c0; }
		#field { position: absolute; inset: 0; width: 100%; height: 100%; display: block; }
		.hud { position: absolute; z-index: 2; pointer-events: none; }
		#scoreboard { top: max(16px, env(safe-area-inset-top)); left: max(16px, env(safe-area-inset-left)); display: grid; gap: 7px; min-width: 154px; padding: 12px 15px; border: 1px solid var(--line); border-radius: 8px; background: var(--panel); box-shadow: 0 8px 26px #102b3240; }
		#scoreboard strong { color: var(--lime); font-size: 15px; }
		#scoreboard span { color: var(--muted); font-size: 13px; }
		#field-title { top: max(18px, env(safe-area-inset-top)); right: max(18px, env(safe-area-inset-right)); color: #103339; text-align: right; text-shadow: 0 1px 0 #ffffff8a; }
		#field-title b { display: block; font-size: 15px; }
		#field-title span { font-size: 12px; }
		#message { left: 50%; bottom: max(100px, calc(env(safe-area-inset-bottom) + 88px)); width: min(460px, calc(100% - 32px)); padding: 10px 15px; border: 1px solid #ffffff75; border-radius: 7px; color: #13383b; background: #fffdf0e8; text-align: center; font-size: 14px; transform: translateX(-50%); pointer-events: none; }
		#base-controls { position: absolute; z-index: 3; left: 50%; bottom: max(20px, env(safe-area-inset-bottom)); display: flex; gap: 8px; width: min(530px, calc(100% - 28px)); justify-content: center; transform: translateX(-50%); }
		.base-button { min-height: 46px; padding: 10px 18px; border: 1px solid #143a3d; border-radius: 6px; color: #17383a; background: var(--lime); font-weight: 800; cursor: pointer; box-shadow: 0 4px 0 #98b748; }
		.base-button:hover { background: #e6ff91; transform: translateY(-1px); }
		.base-button:disabled { opacity: .6; cursor: wait; }

		/* 開場、問答與結局共用置中的對話面板。 */
		.overlay { position: absolute; z-index: 5; inset: 0; display: grid; place-items: center; padding: 18px; background: #102b3266; }
		.overlay[hidden] { display: none; }
		.dialog { width: min(560px, 100%); max-height: min(86svh, 720px); overflow: auto; padding: clamp(20px, 5vw, 34px); border: 1px solid #fff8; border-radius: 9px; color: var(--ink); background: var(--panel); box-shadow: 0 20px 70px #081c20a8; animation: appear .24s ease-out both; }
		.eyebrow { margin: 0 0 10px; color: var(--lime); font-size: 12px; font-weight: 800; letter-spacing: 1px; }
		.dialog h1, .dialog h2 { margin: 0 0 14px; font-size: clamp(24px, 6vw, 36px); line-height: 1.18; }
		.dialog p { color: var(--muted); line-height: 1.7; }
		#question-text { margin: 0 0 18px; color: var(--ink); font-size: clamp(19px, 4.5vw, 25px); line-height: 1.5; }
		#answers { display: grid; gap: 9px; }
		.answer-button { display: flex; gap: 11px; align-items: flex-start; width: 100%; min-height: 48px; padding: 12px 14px; border: 1px solid var(--line); border-radius: 6px; color: var(--ink); background: #ffffff0d; text-align: left; cursor: pointer; }
		.answer-button:hover:not(:disabled) { border-color: var(--lime); background: #d7f36a18; }
		.answer-button:disabled { cursor: default; }
		.answer-button.correct { border-color: #9dde83; background: #9dde8326; }
		.answer-button.incorrect { border-color: #ff9a57; background: #ff9a5726; }
		.answer-letter { flex: 0 0 24px; color: var(--lime); font-weight: 900; }
		#hint-box, #feedback { min-height: 24px; margin: 12px 0 0; font-size: 14px; line-height: 1.55; }
		#hint-box { color: #f3df86; }
		#feedback { font-weight: 800; }
		.dialog-actions { display: flex; flex-wrap: wrap; gap: 9px; margin-top: 17px; }
		.action-button { min-height: 46px; padding: 11px 17px; border: 1px solid var(--line); border-radius: 6px; color: var(--ink); background: #ffffff12; font-weight: 800; cursor: pointer; }
		.action-button.primary { border-color: var(--lime); color: #17383a; background: var(--lime); }
		.action-button:hover { filter: brightness(1.08); }
		#result-line { color: var(--lime); font-size: 18px; font-weight: 900; }
		.shake { animation: shake .32s ease-in-out; }
		.flash-good { animation: flash-good .5s ease-out; }
		.flash-bad { animation: flash-bad .5s ease-out; }
		@keyframes appear { from { opacity: 0; transform: translateY(9px) scale(.99); } to { opacity: 1; transform: translateY(0) scale(1); } }
		@keyframes shake { 25% { transform: translateX(-7px); } 75% { transform: translateX(7px); } }
		@keyframes flash-good { 50% { box-shadow: 0 0 0 5px #a5e47d88; } }
		@keyframes flash-bad { 50% { box-shadow: 0 0 0 5px #ff895c99; } }

		/* 手機直向時縮小裝飾文字並保留大顆、好點擊的操作鈕。 */
		@media (max-width: 600px) {
			#scoreboard { min-width: 126px; gap: 5px; padding: 9px 11px; }
			#scoreboard strong { font-size: 13px; }
			#scoreboard span { font-size: 11px; }
			#field-title { top: auto; right: 12px; bottom: 82px; }
			#field-title b { font-size: 12px; }
			#field-title span { font-size: 10px; }
			#message { bottom: 77px; font-size: 12px; }
			#base-controls { bottom: max(12px, env(safe-area-inset-bottom)); }
			.base-button { flex: 1; padding-inline: 8px; font-size: 13px; }
			.overlay { padding: 12px; }
			.dialog { max-height: 88svh; padding: 20px; }
		}
		@media (prefers-reduced-motion: reduce) { *, *::before, *::after { animation-duration: .01ms !important; } }
	</style>
</head>
<body>
	<main id="game" aria-label="棒球規則 3D 教學遊戲">
		<canvas id="field" aria-label="可以點擊壘包移動的 3D 棒球場"></canvas>
		<section id="scoreboard" class="hud" aria-live="polite">
			<strong>棒球小勇者</strong>
			<span id="score-text">答對 0 題</span>
			<span id="mistake-text">答錯 0 題</span>
			<span id="progress-text">進度 0 / 10</span>
		</section>
		<div id="field-title" class="hud"><b>壘包規則大挑戰</b><span>點擊下一個壘包，繼續練習</span></div>
		<div id="message" role="status">準備好後，按下「開始練習」</div>
		<div id="base-controls" hidden></div>

		<section id="start-overlay" class="overlay" aria-labelledby="start-title">
			<div class="dialog">
				<p class="eyebrow">小小球員，準備上場</p>
				<h1 id="start-title">棒球小勇者<br>壘包規則大挑戰</h1>
				<p>體育課的小測驗快到了！跟著球員跑過一、二、三壘，再回到本壘，練習棒球規則。每到一個壘包，裁判會問你幾道題；不確定時，記得請提示小幫手出場。</p>
				<p>答完 10 題並答對至少 6 題就能成功。答錯 5 題會提早結束。答錯 4 題仍有機會過關！</p>
				<div class="dialog-actions"><button id="start-button" class="action-button primary" type="button">開始練習</button></div>
			</div>
		</section>

		<section id="question-overlay" class="overlay" aria-labelledby="question-text" hidden>
			<div id="question-dialog" class="dialog">
				<p id="question-label" class="eyebrow">裁判提問</p>
				<h2 id="question-text"></h2>
				<div id="answers"></div>
				<p id="hint-box" aria-live="polite"></p>
				<p id="feedback" aria-live="polite"></p>
				<div class="dialog-actions"><button id="hint-button" class="action-button" type="button">提示小幫手</button></div>
			</div>
		</section>

		<section id="end-overlay" class="overlay" aria-labelledby="end-title" hidden>
			<div class="dialog">
				<p id="end-eyebrow" class="eyebrow">比賽結果</p>
				<h2 id="end-title"></h2>
				<p id="result-line"></p>
				<p id="end-message"></p>
				<div class="dialog-actions"><button id="replay-button" class="action-button primary" type="button">再玩一次</button></div>
			</div>
		</section>
	</main>

	<script type="module">
		// 從專案內的 lib 資料夾載入 Three.js，不使用 CDN。
		import * as THREE from './lib/three.module.js';

		// 集中取得畫面元件，方便各個遊戲流程更新文字與按鈕。
		const canvas = document.querySelector('#field');
		const scoreText = document.querySelector('#score-text');
		const mistakeText = document.querySelector('#mistake-text');
		const progressText = document.querySelector('#progress-text');
		const message = document.querySelector('#message');
		const baseControls = document.querySelector('#base-controls');
		const startOverlay = document.querySelector('#start-overlay');
		const questionOverlay = document.querySelector('#question-overlay');
		const endOverlay = document.querySelector('#end-overlay');
		const questionLabel = document.querySelector('#question-label');
		const questionText = document.querySelector('#question-text');
		const answersElement = document.querySelector('#answers');
		const hintBox = document.querySelector('#hint-box');
		const feedback = document.querySelector('#feedback');
		const questionDialog = document.querySelector('#question-dialog');
		const hintButton = document.querySelector('#hint-button');

		// 建立 3D 場景、相機與能適應手機尺寸的 WebGL 畫面。
		const scene = new THREE.Scene();
		scene.background = new THREE.Color('#9ad8d0');
		scene.fog = new THREE.Fog('#9ad8d0', 38, 78);
		const camera = new THREE.PerspectiveCamera(42, 1, 0.1, 120);
		camera.position.set(0, 25, 30);
		camera.lookAt(0, 0, 0);
		const renderer = new THREE.WebGLRenderer({ canvas, antialias: true, alpha: false });
		renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 2));
		renderer.shadowMap.enabled = true;
		renderer.shadowMap.type = THREE.PCFSoftShadowMap;
		renderer.outputColorSpace = THREE.SRGBColorSpace;
		renderer.toneMapping = THREE.ACESFilmicToneMapping;
		renderer.toneMappingExposure = 1.12;

		// 用幾何形狀畫出球場、草地條紋、界外線與四個壘包。
		const ambientLight = new THREE.HemisphereLight('#e4fff5', '#496548', 2.2);
		scene.add(ambientLight);
		const sun = new THREE.DirectionalLight('#fff1cf', 3.1);
		sun.position.set(-12, 24, 10);
		sun.castShadow = true;
		sun.shadow.mapSize.set(1024, 1024);
		scene.add(sun);
		const ground = new THREE.Mesh(new THREE.PlaneGeometry(90, 90), new THREE.MeshStandardMaterial({ color: '#548d56', roughness: 1 }));
		ground.rotation.x = -Math.PI / 2;
		ground.position.y = -0.08;
		ground.receiveShadow = true;
		scene.add(ground);
		const grassStripeMaterial = new THREE.MeshStandardMaterial({ color: '#659b5a', roughness: 1 });
		for (let stripeIndex = 0; stripeIndex < 7; stripeIndex += 1) {
			const stripe = new THREE.Mesh(new THREE.PlaneGeometry(90, 1.2), grassStripeMaterial);
			stripe.rotation.x = -Math.PI / 2;
			stripe.position.set(0, -0.06, -18 + stripeIndex * 6);
			scene.add(stripe);
		}
		const infield = new THREE.Mesh(new THREE.CircleGeometry(17, 4), new THREE.MeshStandardMaterial({ color: '#bd8054', roughness: 1 }));
		infield.rotation.x = -Math.PI / 2;
		infield.rotation.z = Math.PI / 4;
		infield.scale.set(1, 1, 0.9);
		infield.position.y = -0.035;
		scene.add(infield);
		const dirt = new THREE.Mesh(new THREE.CircleGeometry(2.6, 48), new THREE.MeshStandardMaterial({ color: '#d49b69', roughness: 1 }));
		dirt.rotation.x = -Math.PI / 2;
		dirt.position.set(0, 0, 0);
		scene.add(dirt);

		// 用同一組橢圓座標建立完整的紅土警戒帶與球場周界牆。
		const stadiumRadiusX = 28;
		const stadiumRadiusZ = 31;
		const stadiumSegments = 72;
		const warningTrack = new THREE.InstancedMesh(
			new THREE.BoxGeometry(3.05, 0.045, 2.5),
			new THREE.MeshStandardMaterial({ color: '#c98258', roughness: 1 }),
			stadiumSegments
		);
		const wallPanels = new THREE.InstancedMesh(
			new THREE.BoxGeometry(3.05, 2.4, 0.55),
			new THREE.MeshStandardMaterial({ color: '#ffffff', roughness: 0.82 }),
			stadiumSegments
		);
		const wallRails = new THREE.InstancedMesh(
			new THREE.BoxGeometry(3.12, 0.13, 0.72),
			new THREE.MeshStandardMaterial({ color: '#e5c668', roughness: 0.62 }),
			stadiumSegments
		);
		const stadiumTransform = new THREE.Object3D();
		for (let segmentIndex = 0; segmentIndex < stadiumSegments; segmentIndex += 1) {
			const angle = (Math.PI * 2 * segmentIndex) / stadiumSegments;
			const tangentAngle = -Math.atan2(stadiumRadiusZ * Math.sin(angle), stadiumRadiusX * Math.cos(angle));
			const wallX = stadiumRadiusX * Math.sin(angle);
			const wallZ = -stadiumRadiusZ * Math.cos(angle);
			const trackRadiusX = stadiumRadiusX - 1.55;
			const trackRadiusZ = stadiumRadiusZ - 1.55;
			stadiumTransform.position.set(trackRadiusX * Math.sin(angle), 0.01, -trackRadiusZ * Math.cos(angle));
			stadiumTransform.rotation.set(0, tangentAngle, 0);
			stadiumTransform.scale.set(1, 1, 1);
			stadiumTransform.updateMatrix();
			warningTrack.setMatrixAt(segmentIndex, stadiumTransform.matrix);
			stadiumTransform.position.set(wallX, 1.2, wallZ);
			stadiumTransform.updateMatrix();
			wallPanels.setMatrixAt(segmentIndex, stadiumTransform.matrix);
			wallPanels.setColorAt(segmentIndex, new THREE.Color(segmentIndex % 4 === 0 ? '#3d8b7e' : '#28736d'));
			stadiumTransform.position.y = 2.43;
			stadiumTransform.updateMatrix();
			wallRails.setMatrixAt(segmentIndex, stadiumTransform.matrix);
		}
		warningTrack.instanceMatrix.needsUpdate = true;
		wallPanels.instanceMatrix.needsUpdate = true;
		wallPanels.instanceColor.needsUpdate = true;
		wallRails.instanceMatrix.needsUpdate = true;
		wallPanels.castShadow = true;
		wallPanels.receiveShadow = true;
		scene.add(warningTrack, wallPanels, wallRails);

		// 用延伸的粉筆線標出一壘與三壘方向的界外區。
		const foulLineMaterial = new THREE.LineBasicMaterial({ color: '#fff9e6' });
		[1, -1].forEach((side) => {
			const foulLine = new THREE.Line(
				new THREE.BufferGeometry().setFromPoints([
					new THREE.Vector3(0, 0.045, 10.5),
					new THREE.Vector3(side * 27, 0.045, -16.5)
				]),
				foulLineMaterial
			);
			scene.add(foulLine);
		});

		// 建立外野弧線、左右直線看台與本壘後方連接段組成的封閉看台路徑。
		const crowdColors = ['#e5c668', '#e77b57', '#e8eee1', '#4b9b91', '#49739a'];
		const grandstandRows = 6;
		const grandstandPathSegments = 76;
		function makeGrandstandPath(rowIndex) {
			const rowScale = 1 + rowIndex * 0.028;
			const outerRadiusX = stadiumRadiusX + 5;
			const outerRadiusZ = stadiumRadiusZ + 5;
			const points = [];
			for (let arcIndex = 0; arcIndex <= 40; arcIndex += 1) {
				const angle = -Math.PI / 2 + (Math.PI * arcIndex) / 40;
				points.push(new THREE.Vector3(outerRadiusX * Math.sin(angle) * rowScale, 0, -outerRadiusZ * Math.cos(angle) * rowScale));
			}
			for (let sideIndex = 1; sideIndex <= 12; sideIndex += 1) {
				const progress = sideIndex / 12;
				points.push(new THREE.Vector3((outerRadiusX + (18 - outerRadiusX) * progress) * rowScale, 0, (36 * progress) * rowScale));
			}
			for (let backIndex = 1; backIndex <= 12; backIndex += 1) {
				const progress = backIndex / 12;
				points.push(new THREE.Vector3((18 - 36 * progress) * rowScale, 0, 36 * rowScale));
			}
			for (let sideIndex = 1; sideIndex < 12; sideIndex += 1) {
				const progress = sideIndex / 12;
				points.push(new THREE.Vector3((-18 + (-outerRadiusX + 18) * progress) * rowScale, 0, (36 * (1 - progress)) * rowScale));
			}
			return points;
		}
		const standRowGeometry = new THREE.BoxGeometry(3.6, 0.58, 1.15);
		const standRowMaterial = new THREE.MeshStandardMaterial({ color: '#53666a', roughness: 0.9 });
		const totalGrandstandSeats = grandstandRows * grandstandPathSegments;
		for (let rowIndex = 0; rowIndex < grandstandRows; rowIndex += 1) {
			const standRow = new THREE.InstancedMesh(standRowGeometry, standRowMaterial, grandstandPathSegments);
			const path = makeGrandstandPath(rowIndex);
			for (let seatIndex = 0; seatIndex < path.length; seatIndex += 1) {
				const currentPoint = path[seatIndex];
				const nextPoint = path[(seatIndex + 1) % path.length];
				const tangentAngle = -Math.atan2(nextPoint.z - currentPoint.z, nextPoint.x - currentPoint.x);
				stadiumTransform.position.set(currentPoint.x, 2.55 + rowIndex * 0.72, currentPoint.z);
				stadiumTransform.rotation.set(0, tangentAngle, 0);
				stadiumTransform.updateMatrix();
				standRow.setMatrixAt(seatIndex, stadiumTransform.matrix);
			}
			standRow.instanceMatrix.needsUpdate = true;
			standRow.castShadow = true;
			standRow.receiveShadow = true;
			scene.add(standRow);
		}

		// 以合併實例沿同一條封閉路徑放置觀眾，外野呈弧形、兩側沿直線延伸。
		const crowdCount = totalGrandstandSeats * 3;
		const crowd = new THREE.InstancedMesh(
			new THREE.SphereGeometry(0.2, 8, 6),
			new THREE.MeshStandardMaterial({ roughness: 0.8 }),
			crowdCount
		);
		const crowdTransform = new THREE.Object3D();
		let crowdIndex = 0;
		for (let rowIndex = 0; rowIndex < grandstandRows; rowIndex += 1) {
			const path = makeGrandstandPath(rowIndex);
			for (let seatIndex = 0; seatIndex < path.length; seatIndex += 1) {
				const currentPoint = path[seatIndex];
				const nextPoint = path[(seatIndex + 1) % path.length];
				const tangentX = nextPoint.x - currentPoint.x;
				const tangentZ = nextPoint.z - currentPoint.z;
				const tangentLength = Math.hypot(tangentX, tangentZ);
				for (let personIndex = 0; personIndex < 3; personIndex += 1) {
					const seatOffset = (personIndex - 1) * 0.78;
					crowdTransform.position.set(
						currentPoint.x + (tangentX / tangentLength) * seatOffset,
						3.05 + rowIndex * 0.72,
						currentPoint.z + (tangentZ / tangentLength) * seatOffset
					);
					crowdTransform.scale.set(0.85, 1.3, 0.85);
					crowdTransform.updateMatrix();
					crowd.setMatrixAt(crowdIndex, crowdTransform.matrix);
					crowd.setColorAt(crowdIndex, new THREE.Color(crowdColors[Math.floor(Math.random() * crowdColors.length)]));
					crowdIndex += 1;
				}
			}
		}
		scene.add(crowd);

		// 把記分板架在外野牆頂上方，面板朝向場內且不遮擋球場中央。
		const scoreboardCanvas = document.createElement('canvas');
		scoreboardCanvas.width = 820;
		scoreboardCanvas.height = 320;
		const scoreboardContext = scoreboardCanvas.getContext('2d');
		scoreboardContext.fillStyle = '#10282d';
		scoreboardContext.fillRect(0, 0, scoreboardCanvas.width, scoreboardCanvas.height);
		scoreboardContext.strokeStyle = '#d7f36a';
		scoreboardContext.lineWidth = 10;
		scoreboardContext.strokeRect(12, 12, scoreboardCanvas.width - 24, scoreboardCanvas.height - 24);
		scoreboardContext.textAlign = 'center';
		scoreboardContext.fillStyle = '#d7f36a';
		scoreboardContext.font = 'bold 48px sans-serif';
		scoreboardContext.fillText('HOME        VISITOR', 410, 88);
		scoreboardContext.fillStyle = '#fffdf4';
		scoreboardContext.font = 'bold 94px sans-serif';
		scoreboardContext.fillText('00  -  00', 410, 196);
		scoreboardContext.fillStyle = '#e5c668';
		scoreboardContext.font = 'bold 32px sans-serif';
		scoreboardContext.fillText('BALL     STRIKE     OUT', 410, 270);
		const scoreboardTexture = new THREE.CanvasTexture(scoreboardCanvas);
		scoreboardTexture.colorSpace = THREE.SRGBColorSpace;
		const scoreboardFrame = new THREE.Mesh(
			new THREE.BoxGeometry(8.8, 3.6, 0.42),
			new THREE.MeshStandardMaterial({ color: '#243c40', roughness: 0.7 })
		);
		scoreboardFrame.position.set(0, 6.65, -30.58);
		scoreboardFrame.castShadow = true;
		scene.add(scoreboardFrame);
		const scoreboard = new THREE.Mesh(
			new THREE.PlaneGeometry(8.35, 3.15),
			new THREE.MeshBasicMaterial({ map: scoreboardTexture, side: THREE.DoubleSide })
		);
		scoreboard.position.set(0, 6.65, -30.31);
		scene.add(scoreboard);
		const scoreboardSupportMaterial = new THREE.MeshStandardMaterial({ color: '#33494d', roughness: 0.8 });
		for (const supportSide of [-1, 1]) {
			const scoreboardSupport = new THREE.Mesh(new THREE.BoxGeometry(0.24, 2.45, 0.3), scoreboardSupportMaterial);
			scoreboardSupport.position.set(supportSide * 3.55, 3.68, -30.56);
			scoreboardSupport.castShadow = true;
			scene.add(scoreboardSupport);
		}

		// 在左右界外區設置醒目的黃色標竿，幫助辨認界內與界外方向。
		for (const side of [-1, 1]) {
			const foulPole = new THREE.Mesh(
				new THREE.CylinderGeometry(0.09, 0.13, 15, 8),
				new THREE.MeshStandardMaterial({ color: '#f0d95e', roughness: 0.55 })
			);
			foulPole.position.set(side * 25, 7.5, -14.5);
			foulPole.castShadow = true;
			scene.add(foulPole);
		}

		// 把球員模型調整成坐姿，讓休息區看得出有人正在休息。
		function makeSeatedPlayer({ name, jerseyColor, capColor }) {
			const person = makePerson({ jerseyColor, pantsColor: '#28516d', capColor, name, scale: 0.62 });
			person.children[0].position.y = 1.65;
			person.children[1].position.y = 2.4;
			person.children[2].position.y = 2.66;
			person.children[3].position.y = 2.59;
			person.children[4].position.y = 1.48;
			person.children[6].position.y = 1.48;
			person.children[5].position.set(-0.2, 0.5, 0.28);
			person.children[7].position.set(0.2, 0.5, 0.28);
			person.children[5].rotation.x = Math.PI / 2;
			person.children[7].rotation.x = Math.PI / 2;
			person.position.y = 0.05;
			return person;
		}

		// 在一、三壘後方放置有球員、球棒和飲水設備的開放式休息區。
		for (const side of [-1, 1]) {
			const dugout = new THREE.Group();
			const dugoutPostMaterial = new THREE.MeshStandardMaterial({ color: '#53666a', roughness: 0.8 });
			for (const postX of [-5.3, 5.3]) {
				for (const postZ of [-1.8, 1.8]) {
					const dugoutPost = new THREE.Mesh(new THREE.BoxGeometry(0.18, 1.7, 0.18), dugoutPostMaterial);
					dugoutPost.position.set(postX, 0.83, postZ);
					dugoutPost.castShadow = true;
					dugout.add(dugoutPost);
				}
			}
			const roof = new THREE.Mesh(new THREE.BoxGeometry(11.5, 0.28, 4.3), new THREE.MeshStandardMaterial({ color: '#d1a256', roughness: 0.7 }));
			roof.position.set(0, 1.8, 0);
			dugout.add(roof);
			const bench = new THREE.Mesh(new THREE.BoxGeometry(9.6, 0.22, 0.55), new THREE.MeshStandardMaterial({ color: '#bd8054', roughness: 0.8 }));
			bench.position.set(0, 0.65, 0.65);
			dugout.add(bench);
			const restingPlayers = [
				makeSeatedPlayer({ name: '休息球員一', jerseyColor: '#e8eee1', capColor: '#e65f43' }),
				makeSeatedPlayer({ name: '休息球員二', jerseyColor: '#49739a', capColor: '#e5c668' }),
				makeSeatedPlayer({ name: '休息球員三', jerseyColor: '#e77b57', capColor: '#49739a' }),
				makeSeatedPlayer({ name: '休息球員四', jerseyColor: '#4b9b91', capColor: '#e8eee1' })
			];
			restingPlayers[0].position.set(-3.6, 0.05, 0.55);
			restingPlayers[1].position.set(-1.2, 0.05, 0.55);
			restingPlayers[2].position.set(1.2, 0.05, 0.55);
			restingPlayers[3].position.set(3.6, 0.05, 0.55);
			dugout.add(...restingPlayers);
			const equipmentBox = new THREE.Mesh(
				new THREE.BoxGeometry(0.9, 0.62, 0.72),
				new THREE.MeshStandardMaterial({ color: '#b67c49', roughness: 0.82 })
			);
			equipmentBox.position.set(5.05, 0.38, -0.7);
			dugout.add(equipmentBox);
			const batRack = new THREE.Mesh(
				new THREE.BoxGeometry(1.45, 0.12, 0.3),
				new THREE.MeshStandardMaterial({ color: '#53666a', roughness: 0.8 })
			);
			batRack.position.set(-5.05, 0.38, -1.35);
			dugout.add(batRack);
			for (let batIndex = 0; batIndex < 3; batIndex += 1) {
				const bat = new THREE.Mesh(
					new THREE.CylinderGeometry(0.045, 0.075, 1.3, 8),
					new THREE.MeshStandardMaterial({ color: '#c88d50', roughness: 0.7 })
				);
				bat.position.set(-5.5 + batIndex * 0.45, 1.02, -1.35);
				dugout.add(bat);
			}
			const waterCooler = new THREE.Mesh(
				new THREE.CylinderGeometry(0.36, 0.4, 0.8, 12),
				new THREE.MeshStandardMaterial({ color: '#5aa8b2', roughness: 0.58 })
			);
			waterCooler.position.set(5.05, 0.5, 0.7);
			dugout.add(waterCooler);
			dugout.position.set(side * 22, 0, 9);
			dugout.rotation.y = -side * Math.PI / 2;
			scene.add(dugout);
		}

		// 用高聳燈柱與成排燈具補出球場夜間比賽的輪廓。
		for (const [lightX, lightZ] of [[-30, -12], [30, -12], [-30, 14], [30, 14]]) {
			const lightPole = new THREE.Mesh(
				new THREE.CylinderGeometry(0.16, 0.28, 18, 8),
				new THREE.MeshStandardMaterial({ color: '#53666a', roughness: 0.65 })
			);
			lightPole.position.set(lightX, 9, lightZ);
			lightPole.castShadow = true;
			scene.add(lightPole);
			const lampBar = new THREE.Mesh(
				new THREE.BoxGeometry(2.6, 0.5, 0.45),
				new THREE.MeshBasicMaterial({ color: '#fff2bd' })
			);
			lampBar.position.set(lightX, 18.2, lightZ);
			scene.add(lampBar);
		}

		// 將四個壘包排成菱形，線段讓孩子容易看懂跑壘方向。
		const basePositions = [
			new THREE.Vector3(10.5, 0.16, 0),
			new THREE.Vector3(0, 0.16, -10.5),
			new THREE.Vector3(-10.5, 0.16, 0),
			new THREE.Vector3(0, 0.16, 10.5)
		];
		const baseNames = ['一壘', '二壘', '三壘', '本壘'];
		const baseMeshes = [];
		const chalkMaterial = new THREE.LineBasicMaterial({ color: '#fff9e6' });
		for (let pathIndex = 0; pathIndex < basePositions.length; pathIndex += 1) {
			const nextIndex = (pathIndex + 1) % basePositions.length;
			const start = basePositions[pathIndex].clone();
			const end = basePositions[nextIndex].clone();
			start.y = 0.035;
			end.y = 0.035;
			scene.add(new THREE.Line(new THREE.BufferGeometry().setFromPoints([start, end]), chalkMaterial));
		}
		basePositions.forEach((position, baseIndex) => {
			let geometry = new THREE.BoxGeometry(0.9, 0.3, 0.9);
			if (baseIndex === 3) {
				const homePlateShape = new THREE.Shape();
				homePlateShape.moveTo(-0.45, -0.4);
				homePlateShape.lineTo(-0.45, 0.05);
				homePlateShape.lineTo(0, 0.42);
				homePlateShape.lineTo(0.45, 0.05);
				homePlateShape.lineTo(0.45, -0.4);
				homePlateShape.closePath();
				geometry = new THREE.ExtrudeGeometry(homePlateShape, { depth: 0.12, bevelEnabled: false });
				geometry.rotateX(-Math.PI / 2);
			}
			const base = new THREE.Mesh(geometry, new THREE.MeshStandardMaterial({ color: '#fff9e6', roughness: 0.7 }));
			base.position.copy(position);
			if (baseIndex === 3) base.position.y = 0.02;
			else base.rotation.y = Math.PI / 4;
			base.castShadow = true;
			base.receiveShadow = true;
			base.userData.baseIndex = baseIndex;
			scene.add(base);
			baseMeshes.push(base);
		});
		const mound = new THREE.Mesh(new THREE.CylinderGeometry(1.25, 1.5, 0.15, 32), new THREE.MeshStandardMaterial({ color: '#d29a68', roughness: 1 }));
		mound.position.set(0, 0.02, 0);
		scene.add(mound);

		// 程式生成球員和裁判造型，不需要下載外部圖片素材。
		function makePerson({ jerseyColor, pantsColor, capColor, name, scale = 1 }) {
			const person = new THREE.Group();
			const jersey = new THREE.Mesh(new THREE.CylinderGeometry(0.34, 0.43, 0.95, 12), new THREE.MeshStandardMaterial({ color: jerseyColor, roughness: 0.72 }));
			jersey.position.y = 1.28;
			jersey.castShadow = true;
			person.add(jersey);
			const head = new THREE.Mesh(new THREE.SphereGeometry(0.31, 16, 12), new THREE.MeshStandardMaterial({ color: '#efbd90', roughness: 0.85 }));
			head.position.y = 2.02;
			head.castShadow = true;
			person.add(head);
			const cap = new THREE.Mesh(new THREE.CylinderGeometry(0.32, 0.34, 0.16, 16), new THREE.MeshStandardMaterial({ color: capColor, roughness: 0.7 }));
			cap.position.y = 2.29;
			person.add(cap);
			const brim = new THREE.Mesh(new THREE.BoxGeometry(0.47, 0.06, 0.23), new THREE.MeshStandardMaterial({ color: capColor }));
			brim.position.set(0, 2.23, 0.22);
			person.add(brim);
			for (const side of [-1, 1]) {
				const arm = new THREE.Mesh(new THREE.CylinderGeometry(0.12, 0.14, 0.78, 8), new THREE.MeshStandardMaterial({ color: jerseyColor }));
				arm.position.set(side * 0.45, 1.35, 0);
				arm.rotation.z = side * -0.22;
				arm.castShadow = true;
				person.add(arm);
				const leg = new THREE.Mesh(new THREE.CylinderGeometry(0.14, 0.16, 0.72, 8), new THREE.MeshStandardMaterial({ color: pantsColor }));
				leg.position.set(side * 0.19, 0.45, 0);
				leg.castShadow = true;
				person.add(leg);
			}
			person.scale.setScalar(scale);
			person.userData.characterName = name;
			return person;
		}
		const player = makePerson({ jerseyColor: '#f2f2e8', pantsColor: '#285c85', capColor: '#e65f43', name: '小球員', scale: 0.9 });
		player.position.set(-2.5, 0, 13);
		player.visible = false;
		scene.add(player);
		const referees = [
			makePerson({ jerseyColor: '#26353c', pantsColor: '#202e35', capColor: '#e6e1d3', name: '裁判阿一', scale: 0.82 }),
			makePerson({ jerseyColor: '#26353c', pantsColor: '#202e35', capColor: '#e6e1d3', name: '裁判阿二', scale: 0.82 }),
			makePerson({ jerseyColor: '#26353c', pantsColor: '#202e35', capColor: '#e6e1d3', name: '裁判阿三', scale: 0.82 })
		];
		const refereePositions = [[3.8, 0, 0], [0, 0, -3.8], [-3.8, 0, 0]];
		referees.forEach((referee, refereeIndex) => {
			referee.position.set(...refereePositions[refereeIndex]);
			referee.rotation.y = Math.PI;
			scene.add(referee);
		});
		const helper = makePerson({ jerseyColor: '#f0d95e', pantsColor: '#4d8c83', capColor: '#f08c56', name: '提示小幫手', scale: 0.55 });
		helper.position.set(-2.2, 0, 1.5);
		helper.visible = false;
		scene.add(helper);

		// 遊戲資料記錄目前關卡、答題數、答對數與錯題數。
		const questionsPerBase = [2, 2, 3, 3];
		const difficultyByBase = ['入門', '進階', '挑戰', '高手'];
		const refereeByBase = [0, 1, 2, 0];
		const gameState = { phase: 'start', questions: [], deck: [], questionIndex: 0, baseIndex: 0, correct: 0, wrong: 0, answeredAtBase: 0, moving: false, moveTarget: null, sound: null };
		const raycaster = new THREE.Raycaster();
		const pointer = new THREE.Vector2();
		let activeQuestion = null;
		let fireworks = [];
		let fireworkTimer = 0;

		// 正確解析 CSV 的引號、逗號與每題的欄位。
		function parseCSV(text) {
			const rows = [];
			let row = [];
			let cell = '';
			let insideQuotes = false;
			for (let index = 0; index < text.length; index += 1) {
				const character = text[index];
				if (character === '"' && text[index + 1] === '"' && insideQuotes) {
					cell += '"';
					index += 1;
				} else if (character === '"') {
					insideQuotes = !insideQuotes;
				} else if (character === ',' && !insideQuotes) {
					row.push(cell.trim());
					cell = '';
				} else if ((character === '\n' || character === '\r') && !insideQuotes) {
					if (character === '\r' && text[index + 1] === '\n') index += 1;
					row.push(cell.trim());
					if (row.some((value) => value !== '')) rows.push(row);
					row = [];
					cell = '';
				} else {
					cell += character;
				}
			}
			row.push(cell.trim());
			if (row.some((value) => value !== '')) rows.push(row);
			const headers = rows.shift() || [];
			return rows.map((values) => Object.fromEntries(headers.map((header, index) => [header, values[index] || ''])));
		}

		// 依難度分層洗牌，讓每局抽到不同題目且保留漸進順序。
		function shuffleQuestions(items) {
			const shuffled = [...items];
			for (let currentIndex = shuffled.length - 1; currentIndex > 0; currentIndex -= 1) {
				const randomIndex = Math.floor(Math.random() * (currentIndex + 1));
				[shuffled[currentIndex], shuffled[randomIndex]] = [shuffled[randomIndex], shuffled[currentIndex]];
			}
			return shuffled;
		}

		// 以玩家眼睛作為相機位置，並依遊戲狀態看向跑壘方向或裁判。
		function updatePlayerCamera() {
			if (gameState.phase === 'start') {
				if (camera.aspect < 0.8) {
					camera.position.set(0, 44, 68);
					camera.lookAt(0, 0, -8);
				} else {
					camera.position.set(0, 28, 42);
					camera.lookAt(0, 0, -6);
				}
				return;
			}
			const eye = new THREE.Vector3(player.position.x, 1.65 + player.position.y, player.position.z);
			let target;
			if (gameState.phase === 'question') {
				target = referees[refereeByBase[gameState.baseIndex]].position.clone();
				target.y += 1.65;
			} else if (gameState.phase === 'ending') {
				target = new THREE.Vector3(0, gameState.correct >= 6 ? 5 : 1.5, 0);
			} else if (gameState.moving && gameState.moveTarget) {
				target = gameState.moveTarget.clone();
				target.y = 0.25;
			} else {
				target = basePositions[Math.min(gameState.baseIndex + (gameState.phase === 'start' ? 0 : 1), basePositions.length - 1)].clone();
				target.y = 0.25;
			}
			camera.position.copy(eye);
			camera.lookAt(target);
		}

		// 依裝置尺寸調整第一人稱視野，讓手機直向也看得到球場前方。
		function resizeGame() {
			const width = window.innerWidth;
			const height = window.innerHeight;
			const aspect = width / Math.max(height, 1);
			camera.aspect = aspect;
			camera.fov = gameState.phase === 'start'
				? (aspect < 0.8 ? 92 : 58)
				: (aspect < 0.8 ? 78 : 72);
			updatePlayerCamera();
			camera.updateProjectionMatrix();
			renderer.setSize(width, height, false);
		}
		window.addEventListener('resize', resizeGame);
		resizeGame();

		// 用 Web Audio 即時合成答對、答錯和成功音效，不需要外部音檔。
		function playTone(notes, wave = 'sine') {
			try {
				if (!gameState.sound) gameState.sound = new window.AudioContext();
				if (gameState.sound.state === 'suspended') gameState.sound.resume();
				const startTime = gameState.sound.currentTime;
				notes.forEach((note, noteIndex) => {
					const oscillator = gameState.sound.createOscillator();
					const volume = gameState.sound.createGain();
					oscillator.type = wave;
					oscillator.frequency.value = note.frequency;
					volume.gain.setValueAtTime(0.0001, startTime + noteIndex * 0.12);
					volume.gain.exponentialRampToValueAtTime(0.16, startTime + noteIndex * 0.12 + 0.02);
					volume.gain.exponentialRampToValueAtTime(0.0001, startTime + noteIndex * 0.12 + note.duration);
					oscillator.connect(volume);
					volume.connect(gameState.sound.destination);
					oscillator.start(startTime + noteIndex * 0.12);
					oscillator.stop(startTime + noteIndex * 0.12 + note.duration);
				});
			} catch (error) {
				console.info('此裝置未開啟音效，遊戲仍可繼續。', error);
			}
		}
		function playCorrectSound() { playTone([{ frequency: 660, duration: 0.18 }, { frequency: 880, duration: 0.25 }]); }
		function playWrongSound() { playTone([{ frequency: 190, duration: 0.27 }, { frequency: 145, duration: 0.32 }], 'triangle'); }
		function playWinSound() { playTone([{ frequency: 523, duration: 0.2 }, { frequency: 659, duration: 0.2 }, { frequency: 784, duration: 0.35 }, { frequency: 1046, duration: 0.5 }]); }

		// 更新計分板並依照目前壘包顯示下一個移動操作。
		function updateScoreboard() {
			scoreText.textContent = `答對 ${gameState.correct} 題`;
			mistakeText.textContent = `答錯 ${gameState.wrong} 題`;
			progressText.textContent = `進度 ${gameState.questionIndex} / 10`;
		}
		function showAdvanceButton() {
			baseControls.replaceChildren();
			baseControls.hidden = false;
			const nextIndex = gameState.baseIndex + 1;
			const button = document.createElement('button');
			button.className = 'base-button';
			button.type = 'button';
			button.textContent = `跑向${baseNames[nextIndex]}`;
			button.addEventListener('click', () => moveToBase(nextIndex));
			baseControls.append(button);
		}

		// 移動球員到指定壘包，抵達後停下並開始該壘包的問答。
		function moveToBase(baseIndex) {
			if (gameState.phase !== 'playing' || gameState.moving) return;
			baseControls.hidden = true;
			gameState.baseIndex = baseIndex;
			gameState.moving = true;
			gameState.moveTarget = basePositions[baseIndex].clone();
			if (baseIndex === 3) gameState.moveTarget.set(2.5, 0, 13);
			gameState.moveTarget.y = 0;
			gameState.answeredAtBase = 0;
			message.textContent = `小球員正在跑向${baseNames[baseIndex]}！`;
			baseMeshes.forEach((base, index) => {
				base.material.color.set(index === baseIndex ? '#d7f36a' : '#fff9e6');
			});
		}

		// 顯示題目、四個答案和目前負責提問的裁判。
		function showQuestion() {
			if (gameState.questionIndex >= gameState.deck.length) {
				finishGame(gameState.correct >= 6);
				return;
			}
			activeQuestion = gameState.deck[gameState.questionIndex];
			const referee = referees[refereeByBase[gameState.baseIndex]];
			const station = basePositions[gameState.baseIndex];
			const inwardDirection = new THREE.Vector3(-station.x, 0, -station.z).normalize();
			referee.position.set(station.x + inwardDirection.x * 4.2, 0, station.z + inwardDirection.z * 4.2);
			const refereeName = referee.userData.characterName;
			questionLabel.textContent = `${baseNames[gameState.baseIndex]}・${activeQuestion['難度']}・${refereeName}提問`;
			questionText.textContent = activeQuestion['題目'];
			answersElement.replaceChildren();
			hintBox.textContent = '';
			feedback.textContent = '';
			hintButton.disabled = false;
			['A', 'B', 'C', 'D'].forEach((letter) => {
				const answerButton = document.createElement('button');
				answerButton.className = 'answer-button';
				answerButton.type = 'button';
				answerButton.dataset.answer = letter;
				answerButton.innerHTML = `<span class="answer-letter">${letter}</span><span>${activeQuestion[`選項${letter}`]}</span>`;
				answerButton.addEventListener('click', () => answerQuestion(letter, answerButton));
				answersElement.append(answerButton);
			});
			helper.visible = false;
			questionOverlay.hidden = false;
			gameState.phase = 'question';
			message.textContent = `到達${baseNames[gameState.baseIndex]}，停下來回答裁判的問題。`;
		}

		// 回答時立即給予視覺與聲音回饋，錯五題便提前結束。
		function answerQuestion(letter, selectedButton) {
			if (gameState.phase !== 'question') return;
			const isCorrect = letter === activeQuestion['答案'].trim().toUpperCase();
			const answerButtons = [...answersElement.querySelectorAll('button')];
			answerButtons.forEach((button) => {
				button.disabled = true;
				if (button.dataset.answer === activeQuestion['答案'].trim().toUpperCase()) button.classList.add('correct');
			});
			gameState.questionIndex += 1;
			gameState.answeredAtBase += 1;
			if (isCorrect) {
				gameState.correct += 1;
				selectedButton.classList.add('correct');
				feedback.textContent = '答對了！太棒了，繼續前進！';
				feedback.style.color = '#b7ef96';
				questionDialog.classList.remove('flash-good', 'flash-bad');
				void questionDialog.offsetWidth;
				questionDialog.classList.add('flash-good');
				playCorrectSound();
			} else {
				gameState.wrong += 1;
				selectedButton.classList.add('incorrect');
				feedback.textContent = `這次答錯了。正確答案是 ${activeQuestion['答案']}，再記住它！`;
				feedback.style.color = '#ffb28a';
				questionDialog.classList.remove('flash-good', 'flash-bad');
				void questionDialog.offsetWidth;
				questionDialog.classList.add('flash-bad');
				playWrongSound();
			}
			updateScoreboard();
			if (gameState.wrong >= 5) {
				window.setTimeout(() => finishGame(false), 1050);
			} else {
				window.setTimeout(continueAfterAnswer, 1050);
			}
		}

		// 顯示提示角色的提示文字，並在提示出場時暫時亮起角色。
		hintButton.addEventListener('click', () => {
			if (!activeQuestion || gameState.phase !== 'question') return;
			hintBox.textContent = `提示小幫手：${activeQuestion['提示']}`;
			helper.visible = true;
			helper.position.set(player.position.x - 1.25, 0, player.position.z - 1.1);
			hintButton.disabled = true;
		});

		// 判斷目前壘包的題目是否答完，答完後引導跑往下一壘。
		function continueAfterAnswer() {
			if (gameState.wrong >= 5) return;
			questionOverlay.hidden = true;
			if (gameState.questionIndex >= 10) {
				finishGame(gameState.correct >= 6);
				return;
			}
			if (gameState.answeredAtBase < questionsPerBase[gameState.baseIndex]) {
				showQuestion();
				return;
			}
			gameState.phase = 'playing';
			helper.visible = false;
			const nextIndex = gameState.baseIndex + 1;
			message.textContent = `完成${baseNames[gameState.baseIndex]}！準備繼續跑壘。`;
			if (nextIndex < basePositions.length) showAdvanceButton();
		}

		// 用小型粒子球在成功結局綻放煙火，並於動畫後清理物件。
		function makeFirework() {
			const origin = new THREE.Vector3((Math.random() - 0.5) * 13, 5 + Math.random() * 4, (Math.random() - 0.5) * 11);
			const colors = ['#ffcc55', '#f47f68', '#d7f36a', '#f7f1df', '#56c9bd'];
			for (let particleIndex = 0; particleIndex < 32; particleIndex += 1) {
				const material = new THREE.MeshBasicMaterial({ color: colors[Math.floor(Math.random() * colors.length)] });
				const particle = new THREE.Mesh(new THREE.SphereGeometry(0.1, 6, 5), material);
				particle.position.copy(origin);
				particle.userData.velocity = new THREE.Vector3((Math.random() - 0.5) * 0.19, (Math.random() - 0.3) * 0.2, (Math.random() - 0.5) * 0.19);
				particle.userData.life = 1;
				scene.add(particle);
				fireworks.push(particle);
			}
		}
		function updateFireworks() {
			fireworks = fireworks.filter((particle) => {
				particle.position.add(particle.userData.velocity);
				particle.userData.velocity.y -= 0.004;
				particle.userData.life -= 0.012;
				particle.material.opacity = Math.max(0, particle.userData.life);
				particle.material.transparent = true;
				if (particle.userData.life <= 0) {
					scene.remove(particle);
					particle.geometry.dispose();
					particle.material.dispose();
					return false;
				}
				return true;
			});
		}

		// 切換成功或失敗結局，成功時播放音效與連續煙火。
		function finishGame(won) {
			if (gameState.phase === 'ending') return;
			gameState.phase = 'ending';
			gameState.moving = false;
			questionOverlay.hidden = true;
			baseControls.hidden = true;
			helper.visible = false;
			document.querySelector('#end-title').textContent = won ? '太厲害了，挑戰成功！' : '這次挑戰結束了';
			document.querySelector('#end-eyebrow').textContent = won ? '全壘打！' : '再練習一次吧';
			document.querySelector('#result-line').textContent = `答對 ${gameState.correct} 題・答錯 ${gameState.wrong} 題`;
			document.querySelector('#end-message').textContent = won
				? '你完成了壘包規則挑戰，也替體育課小測驗做好準備！'
				: '你出局了，請重新再來；必要時可善用提示喔。';
			endOverlay.hidden = false;
			if (won) {
				playWinSound();
				makeFirework();
				fireworkTimer = window.setInterval(makeFirework, 480);
				window.setTimeout(() => window.clearInterval(fireworkTimer), 6000);
			} else {
				playWrongSound();
			}
			message.textContent = won ? '成功完成練習，恭喜你！' : '答錯達五題，本次練習結束。';
		}

		// 載入本地 CSV 後開始新一局，所有分數和壘包進度重新計算。
		async function startGame() {
			const startButton = document.querySelector('#start-button');
			startButton.disabled = true;
			startButton.textContent = '準備球場中…';
			try {
				if (gameState.questions.length === 0) {
					const response = await fetch('./data/questions.csv');
					if (!response.ok) throw new Error(`題庫讀取失敗：${response.status}`);
					gameState.questions = parseCSV(await response.text());
				}
				if (gameState.questions.length < 20) throw new Error('題庫至少需要 20 題才能開始。');
				gameState.deck = difficultyByBase.flatMap((difficulty, baseIndex) => {
					const neededCount = questionsPerBase[baseIndex];
					const candidates = shuffleQuestions(gameState.questions.filter((question) => question['難度'] === difficulty));
					if (candidates.length < neededCount) throw new Error(`${difficulty}題庫至少需要 ${neededCount} 題。`);
					return candidates.slice(0, neededCount);
				});
				gameState.questionIndex = 0;
				gameState.baseIndex = 0;
				gameState.correct = 0;
				gameState.wrong = 0;
				gameState.answeredAtBase = 0;
				gameState.phase = 'playing';
				camera.fov = window.innerWidth / Math.max(window.innerHeight, 1) < 0.8 ? 78 : 72;
				camera.updateProjectionMatrix();
				player.position.set(-2.5, 0, 13);
				player.rotation.set(0, 0, 0);
				baseMeshes.forEach((base) => base.material.color.set('#fff9e6'));
				startOverlay.hidden = true;
				endOverlay.hidden = true;
				updateScoreboard();
				moveToBase(0);
			} catch (error) {
				message.textContent = `${error.message} 請使用本機伺服器或 GitHub Pages 開啟。`;
				console.error(error);
				startButton.disabled = false;
				startButton.textContent = '再試一次';
			}
		}
		document.querySelector('#start-button').addEventListener('click', startGame);
		document.querySelector('#replay-button').addEventListener('click', () => {
			endOverlay.hidden = true;
			startOverlay.hidden = false;
			gameState.phase = 'start';
			resizeGame();
			document.querySelector('#start-button').disabled = false;
			document.querySelector('#start-button').textContent = '再玩一次';
			message.textContent = '準備好後，按下「再玩一次」';
			fireworks.forEach((particle) => {
				scene.remove(particle);
				particle.geometry.dispose();
				particle.material.dispose();
			});
			fireworks = [];
			window.clearInterval(fireworkTimer);
		});

		// 點擊 3D 壘包即可移動；鍵盤 Enter 也能執行畫面上的按鈕。
		canvas.addEventListener('pointerdown', (event) => {
			if (gameState.phase !== 'playing' || gameState.moving) return;
			const nextIndex = gameState.baseIndex + 1;
			if (nextIndex >= basePositions.length) return;
			pointer.x = (event.clientX / window.innerWidth) * 2 - 1;
			pointer.y = -(event.clientY / window.innerHeight) * 2 + 1;
			raycaster.setFromCamera(pointer, camera);
			const clickedBase = raycaster.intersectObjects(baseMeshes, false)[0]?.object;
			if (clickedBase && clickedBase.userData.baseIndex === nextIndex) moveToBase(nextIndex);
		});

		// 每幀更新球員跑動、角色輕微動態與煙火粒子。
		function animate() {
			requestAnimationFrame(animate);
			if (gameState.moving && gameState.moveTarget) {
				const destination = gameState.moveTarget;
				player.position.x += (destination.x - player.position.x) * 0.075;
				player.position.z += (destination.z - player.position.z) * 0.075;
				const remaining = Math.hypot(destination.x - player.position.x, destination.z - player.position.z);
				if (remaining < 0.12) {
					player.position.copy(destination);
					gameState.moving = false;
					showQuestion();
				}
			}
			player.position.y = Math.abs(Math.sin(performance.now() * 0.009)) * (gameState.moving ? 0.13 : 0.035);
			updatePlayerCamera();
			referees.forEach((referee, index) => { referee.rotation.y = Math.PI + Math.sin(performance.now() * 0.0015 + index) * 0.08; });
			if (helper.visible) helper.rotation.y = Math.sin(performance.now() * 0.004) * 0.2;
			updateFireworks();
			renderer.render(scene, camera);
		}
		animate();
	</script>
</body>
</html>
```
:::
::::

![貼圖_1]()

---


## 作業檢核清單

> 完成 2 / 15 項（打包時間：2026/12/20 17:38:25）

- [x] 有詢問 AI 的筆記紀錄（1 段）
- [ ] 驗收條件全部通過（0 / 0）
- [ ] 筆記有網頁截圖（0 張）
- [x] 反思三題都寫了（3 / 3）
- [ ] GitHub 網址　*自行勾選*
- [ ] 完整的程式碼壓縮檔　*自行勾選*
- [ ] HackMD 網址（遊戲功能介紹、操作過程、問 AI 過程）　*自行勾選*
- [ ] md 壓縮檔　*自行勾選*
- [ ] 專案報告書.md 每一節都寫完（含劇本和至少 3 個場景）　*自行勾選*
- [ ] 題庫至少 10 題　*自行勾選*
- [ ] 答對、答錯有不同畫面和音效　*自行勾選*
- [ ] 有成功和失敗兩種結局　*自行勾選*
- [ ] GitHub Pages 網址打得開，電腦和手機都能玩　*自行勾選*
- [ ] 素材來源都寫進報告書　*自行勾選*
- [ ] 至少 2 位試玩者的回饋寫進報告書　*自行勾選*
