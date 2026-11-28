
<html lang="vi">
	<head>
		<meta charset="UTF-8" />
		<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
		<title>Snoopy Giáng Sinh & Vũ Trụ Artemis II (1 - 101 Tuổi)</title>
		<script src="https://cdn.tailwindcss.com"></script>
		<link href="https://fonts.googleapis.com/css2?family=Quicksand:wght@500;600;700;800&display=swap" rel="stylesheet">
			<style>
				* {
				box-sizing: border-box;
				user-select: none;
				-webkit-user-select: none;
				font-family: 'Quicksand', sans-serif;
				}
				body, html {
				margin: 0;
				padding: 0;
				width: 100%;
				height: 100%;
				overflow: hidden;
				background: #030712;
				}
				/* Responsive safe wrapper so HUD & drawer never overlap or clip on mobile/desktop */
				#appViewport {
				position: relative;
				width: 100vw;
				height: 100vh;
				overflow: hidden;
				}
				#gameCanvas {
				display: block;
				width: 100%;
				height: 100%;
				touch-action: none;
				}
				::-webkit-scrollbar {
				width: 5px;
				height: 5px;
				}
				::-webkit-scrollbar-track {
				background: rgba(255, 255, 255, 0.06);
				border-radius: 999px;
				}
				::-webkit-scrollbar-thumb {
				background: rgba(245, 158, 11, 0.65);
				border-radius: 999px;
				}
				@keyframes floatUp {
				0% { transform: translateY(0) scale(0.92); opacity: 1; }
				100% { transform: translateY(-48px) scale(1.12); opacity: 0; }
				}
				.floating-toast {
				animation: floatUp 1.65s ease-out forwards;
				}
				@keyframes popIn {
				0% { transform: translate(-50%, 8px) scale(0.85); opacity: 0; }
				100% { transform: translate(-50%, 0) scale(1); opacity: 1; }
				}
				.proximity-btn {
				animation: popIn 0.2s cubic-bezier(0.22, 1, 0.36, 1) forwards;
				}
				.glass-panel {
				background: rgba(10, 17, 36, 0.86);
				backdrop-filter: blur(12px);
				-webkit-backdrop-filter: blur(12px);
				border: 1px solid rgba(255, 255, 255, 0.16);
				}
				.btn-festive {
				transition: transform 0.12s ease, filter 0.12s ease, background-color 0.15s ease;
				}
				.btn-festive:active {
				transform: scale(0.94);
				}
				.nola-sticker {
				background: linear-gradient(135deg, #fef08a 0%, #f59e0b 52%, #b45309 100%);
				box-shadow: 0 2px 10px rgba(245, 158, 11, 0.55), inset 0 1.5px 2px rgba(255, 255, 255, 0.9);
				color: #451a03;
				border: 1.5px solid #fef9c3;
				position: relative;
				}
				.nola-sticker::after {
				content: "✦";
				position: absolute;
				top: -4px;
				right: -3px;
				font-size: 8px;
				color: #fffbeb;
				text-shadow: 0 0 4px #f59e0b;
				}
				#leftToolbarDrawer {
				position: fixed;
				left: 0;
				top: 54%;
				transform: translate3d(0, -50%, 0);
				max-height: calc(100vh - 128px);
				transition: transform 0.28s cubic-bezier(0.22, 1, 0.36, 1);
				will-change: transform;
				}
				#leftToolbarDrawer.drawer-closed {
				transform: translate3d(calc(-100% + 36px), -50%, 0);
				}
				@keyframes handleGlow {
				0%, 100% { box-shadow: 0 4px 16px rgba(245, 158, 11, 0.35); }
				50% { box-shadow: 0 4px 22px rgba(251, 191, 36, 0.75); }
				}
				#btnToggleLeftDrawer {
				animation: handleGlow 2.4s infinite ease-in-out;
				}
				#spaceFadeOverlay {
				transition: opacity 0.65s ease;
				}
				/* Portrait orientation helper banner on narrow mobile screens */
				@media (orientation: portrait) and (max-width: 640px) {
				#rotateHintBanner {
				display: flex !important;
				}
				}
			</style>
		</head>
	<body class="relative text-white">

		<div id="appViewport">
			<!-- Fullscreen Interactive Game Canvas -->
			<canvas id="gameCanvas"></canvas>

			<!-- Optional Portrait-to-Landscape Helper (does not block play) -->
			<div id="rotateHintBanner" class="hidden fixed bottom-16 left-1/2 -translate-x-1/2 z-30 glass-panel border-amber-400/70 bg-slate-950/90 text-amber-200 px-3 py-1 rounded-full text-[11px] font-bold items-center gap-2 shadow-lg whitespace-nowrap">
				<span>🔄 Xoay ngang điện thoại để ngắm toàn cảnh rộng nhất!</span>
				<button type="button" onclick="requestLandscapeLock()" class="bg-amber-400 text-slate-950 px-2 py-0.5 rounded-full text-[10px] font-black">Xoay ngang</button>
			</div>

			<!-- Fade-to-dark overlay for Artemis II rocket launch & moon transition -->
			<div id="spaceFadeOverlay" class="fixed inset-0 z-50 bg-black pointer-events-none opacity-0 flex flex-col items-center justify-center gap-3">
				<div id="spaceFadeIcon" class="text-6xl animate-bounce">🚀</div>
				<div id="spaceFadeText" class="text-lg sm:text-2xl font-extrabold text-amber-300 tracking-wide text-center px-4">
					Tên lửa Artemis II đang lao vút vào không gian...
				</div>
			</div>

			<!-- Proximity Interaction Floating Button -->
			<div id="proximityActionContainer" class="fixed z-20 pointer-events-none hidden" style="left: 50%; top: 50%;">
				<button id="proximityActionBtn" class="proximity-btn pointer-events-auto glass-panel border-amber-300/85 bg-slate-900/95 hover:bg-amber-400 hover:text-slate-950 text-amber-200 px-3.5 py-2 rounded-2xl text-xs sm:text-sm font-extrabold shadow-2xl flex items-center gap-2 whitespace-nowrap cursor-pointer">
					<span id="proxIcon" class="text-lg">✨</span>
					<span id="proxLabel">Tương tác</span>
				</button>
			</div>

			<!-- ==================== TOP HUD BAR ==================== -->
			<div id="topHud" class="fixed top-0 left-0 right-0 z-20 p-1.5 sm:p-2.5 pointer-events-none flex flex-col gap-1.5">
				<div class="flex flex-wrap items-center justify-between gap-1.5 sm:gap-2">
					<!-- Snoopy Age (1 -> 101) & EXP -->
					<div class="glass-panel rounded-2xl px-2.5 py-1 sm:px-3.5 sm:py-1.5 flex items-center gap-2 pointer-events-auto shadow-lg">
						<div class="w-8 h-8 sm:w-9 sm:h-9 rounded-full bg-white border-2 border-slate-900 flex items-center justify-center shadow-inner overflow-hidden shrink-0">
							<svg viewBox="0 0 100 100" class="w-7 h-7">
								<path d="M22,48 C15,48 12,56 18,61 C24,66 36,68 50,65 C62,62 72,54 72,42 C72,26 56,18 42,22 C32,25 27,36 25,46 Z" fill="#fff" stroke="#111" stroke-width="4.5"/>
								<ellipse cx="18" cy="51" rx="6.5" ry="5.2" fill="#111"/>
								<circle cx="16" cy="49" r="1.6" fill="#fff"/>
								<path d="M58,34 C65,32 72,40 70,54 C68,64 60,66 56,58 C53,51 53,36 58,34 Z" fill="#111"/>
								<line x1="41" y1="36" x2="41" y2="42" stroke="#111" stroke-width="3.8" stroke-linecap="round"/>
								<path d="M26,58 Q38,63 47,55" fill="none" stroke="#111" stroke-width="3.2" stroke-linecap="round"/>
							</svg>
						</div>
						<div class="min-w-[96px] sm:min-w-[130px]">
							<div class="flex items-center justify-between text-[11px] sm:text-xs font-extrabold">
								<span class="text-amber-300">SNOOPY</span>
								<span id="ageDisplay" class="bg-red-600 text-white px-1.5 py-0.5 rounded-full text-[10px]">1 Tuổi</span>
							</div>
							<div class="w-full h-1.5 bg-slate-700/90 rounded-full mt-1 overflow-hidden">
								<div id="expBar" class="h-full bg-gradient-to-r from-amber-400 to-yellow-300 transition-all duration-300" style="width: 10%;"></div>
							</div>
							<div class="flex justify-between text-[9px] sm:text-[10px] text-slate-300 mt-0.5">
								<span id="expText">10/100</span>
								<span>Max: 101</span>
							</div>
						</div>
					</div>

					<!-- Survival Bars -->
					<div class="glass-panel rounded-2xl px-2 py-1 sm:px-3.5 sm:py-1.5 flex items-center gap-2 sm:gap-3.5 pointer-events-auto shadow-lg">
						<div class="flex flex-col items-center min-w-[40px] sm:min-w-[52px]">
							<div class="flex items-center gap-0.5 text-[11px] sm:text-xs font-bold text-orange-300">
								<span>🍗</span>
								<span id="hungerVal">80%</span>
							</div>
							<div class="w-full h-1.5 bg-slate-700 rounded-full mt-0.5 overflow-hidden">
								<div id="hungerBar" class="h-full bg-orange-400 transition-all duration-300" style="width: 80%;"></div>
							</div>
							<span class="text-[9px] text-slate-300">Độ no</span>
						</div>

						<div class="flex flex-col items-center min-w-[40px] sm:min-w-[52px]">
							<div class="flex items-center gap-0.5 text-[11px] sm:text-xs font-bold text-sky-300">
								<span>💤</span>
								<span id="energyVal">85%</span>
							</div>
							<div class="w-full h-1.5 bg-slate-700 rounded-full mt-0.5 overflow-hidden">
								<div id="energyBar" class="h-full bg-sky-400 transition-all duration-300" style="width: 85%;"></div>
							</div>
							<span class="text-[9px] text-slate-300">Giấc ngủ</span>
						</div>

						<div class="flex flex-col items-center min-w-[40px] sm:min-w-[52px]">
							<div class="flex items-center gap-0.5 text-[11px] sm:text-xs font-bold text-pink-300">
								<span>❤️</span>
								<span id="happyVal">90%</span>
							</div>
							<div class="w-full h-1.5 bg-slate-700 rounded-full mt-0.5 overflow-hidden">
								<div id="happyBar" class="h-full bg-pink-400 transition-all duration-300" style="width: 90%;"></div>
							</div>
							<span class="text-[9px] text-slate-300">Vui vẻ</span>
						</div>

						<div class="flex flex-col items-center min-w-[40px] sm:min-w-[52px]">
							<div class="flex items-center gap-0.5 text-[11px] sm:text-xs font-bold text-teal-300">
								<span>✨</span>
								<span id="cleanVal">92%</span>
							</div>
							<div class="w-full h-1.5 bg-slate-700 rounded-full mt-0.5 overflow-hidden">
								<div id="cleanBar" class="h-full bg-teal-400 transition-all duration-300" style="width: 92%;"></div>
							</div>
							<span class="text-[9px] text-slate-300">Sạch sẽ</span>
						</div>
					</div>

					<!-- Account Badge, Clock & Nola ('N') Currency Sticker -->
					<div class="glass-panel rounded-2xl px-2 py-1 sm:px-3 sm:py-1.5 flex items-center gap-1.5 sm:gap-2.5 pointer-events-auto shadow-lg">
						<button type="button" onclick="openAccountModal()" id="btnAccountBadge" class="flex items-center gap-1 bg-indigo-900/70 hover:bg-indigo-800 border border-indigo-400/50 px-2 py-1 rounded-xl text-[10px] sm:text-xs font-extrabold text-indigo-200 cursor-pointer" title="Tài khoản & Lưu trữ">
							<span>👤</span>
							<span id="accountBadgeName">Khách</span>
						</button>

						<div class="flex items-center gap-1 bg-slate-900/80 px-2 py-1 rounded-xl border border-slate-700">
							<span id="clockIcon" class="text-xs sm:text-sm">☀️</span>
							<div>
								<div id="clockTime" class="text-[11px] sm:text-xs font-extrabold text-emerald-300 leading-none">08:00</div>
								<div id="dayDisplay" class="text-[9px] text-slate-400 leading-none mt-0.5">Ngày 1</div>
							</div>
							<button id="btnFastTime" title="Tua nhanh thời gian" class="ml-0.5 text-[10px] bg-slate-800 hover:bg-slate-700 px-1 py-0.5 rounded text-amber-300 font-bold">⏩</button>
						</div>

						<div class="flex items-center gap-1 bg-amber-500/20 border border-amber-400/60 px-2 py-1 rounded-xl shadow-inner" title="Đơn vị tiền tệ: Nola (N)">
							<span class="nola-sticker w-5 h-5 sm:w-6 sm:h-6 rounded-full flex items-center justify-center text-[10px] sm:text-xs font-black shrink-0">N</span>
							<div class="leading-none">
								<span id="coinDisplay" class="text-xs sm:text-sm font-extrabold text-amber-300">65</span>
								<span class="text-[9px] font-extrabold text-amber-200/90 ml-0.5">Nola</span>
							</div>
						</div>
					</div>
				</div>

				<!-- Hungry / Sleep Warning Banners -->
				<div id="hungerAlertBanner" class="hidden mx-auto glass-panel border-orange-400 bg-orange-950/95 text-orange-200 px-3.5 py-1 rounded-full text-xs font-bold shadow-xl flex items-center gap-2 pointer-events-auto">
					<span>🍗 Gâu gâu! Snoopy đang đói bụng lắm rồi! Hãy cho Snoopy ăn tại Bàn ăn nhé!</span>
					<button onclick="openDiningTableModal()" class="bg-amber-400 text-slate-900 px-2.5 py-0.5 rounded-full text-xs font-extrabold hover:bg-amber-300">Cho ăn ngay</button>
				</div>

				<div id="sleepAlertBanner" class="hidden mx-auto glass-panel border-amber-400 bg-indigo-950/95 text-amber-200 px-3.5 py-1 rounded-full text-xs font-bold shadow-xl flex items-center gap-2 pointer-events-auto animate-bounce">
					<span>🌙 Đã tối (21:00) hoặc Snoopy đã buồn ngủ! Hãy đưa Snoopy về Phòng ngủ!</span>
					<button onclick="switchScene(1)" class="bg-amber-400 text-slate-900 px-2.5 py-0.5 rounded-full text-xs font-extrabold hover:bg-amber-300">Về Phòng Ngủ</button>
				</div>
			</div>

			<!-- ==================== LEFT SLIDE-OUT TOOLBAR WITH TRIANGLE BUTTON (▶ / ◀) ==================== -->
			<div id="leftToolbarDrawer" class="z-30 flex items-center pointer-events-none">
				<div class="pointer-events-auto glass-panel border-l-0 border-amber-400/45 bg-slate-950/92 rounded-r-3xl p-2 shadow-2xl flex flex-col gap-1 max-h-[calc(100vh-134px)] overflow-y-auto w-[154px] sm:w-[178px]">
					<div class="flex items-center justify-between px-1">
						<span class="text-[10px] font-extrabold uppercase tracking-wider text-amber-300">Khu Vực (8 Cảnh)</span>
						<span id="currentSceneBadge" class="text-[10px] font-bold text-emerald-300 truncate max-w-[68px]">Ngoài trời</span>
					</div>
					<div class="grid grid-cols-1 gap-0.5">
						<button type="button" onclick="switchScene(0)" id="navScene0" class="scene-btn btn-festive w-full px-2 py-1 rounded-xl text-[11px] sm:text-xs font-bold flex items-center gap-1.5 border border-emerald-400 bg-emerald-600/85 text-white shadow cursor-pointer">
							<span class="text-sm leading-none">🌲</span>
							<span>Ngoài trời</span>
						</button>
						<button type="button" onclick="switchScene(1)" id="navScene1" class="scene-btn btn-festive w-full px-2 py-1 rounded-xl text-[11px] sm:text-xs font-bold flex items-center gap-1.5 border border-transparent text-slate-300 hover:bg-slate-800 cursor-pointer">
							<span class="text-sm leading-none">🛏️</span>
							<span>Phòng ngủ</span>
						</button>
						<button type="button" onclick="switchScene(2)" id="navScene2" class="scene-btn btn-festive w-full px-2 py-1 rounded-xl text-[11px] sm:text-xs font-bold flex items-center gap-1.5 border border-transparent text-slate-300 hover:bg-slate-800 cursor-pointer">
							<span class="text-sm leading-none">🍳</span>
							<span>Nhà bếp</span>
						</button>
						<button type="button" onclick="switchScene(3)" id="navScene3" class="scene-btn btn-festive w-full px-2 py-1 rounded-xl text-[11px] sm:text-xs font-bold flex items-center gap-1.5 border border-transparent text-slate-300 hover:bg-slate-800 cursor-pointer">
							<span class="text-sm leading-none">🌱</span>
							<span>Khu vườn</span>
						</button>
						<button type="button" onclick="switchScene(4)" id="navScene4" class="scene-btn btn-festive w-full px-2 py-1 rounded-xl text-[11px] sm:text-xs font-bold flex items-center gap-1.5 border border-transparent text-slate-300 hover:bg-slate-800 cursor-pointer">
							<span class="text-sm leading-none">🛒</span>
							<span>Siêu thị</span>
						</button>
						<button type="button" onclick="switchScene(5)" id="navScene5" class="scene-btn btn-festive w-full px-2 py-1 rounded-xl text-[11px] sm:text-xs font-bold flex items-center gap-1.5 border border-transparent text-slate-300 hover:bg-slate-800 cursor-pointer">
							<span class="text-sm leading-none">👗</span>
							<span>Phòng thay đồ</span>
						</button>
						<button type="button" onclick="switchScene(6)" id="navScene6" class="scene-btn btn-festive w-full px-2 py-1 rounded-xl text-[11px] sm:text-xs font-bold flex items-center gap-1.5 border border-transparent text-slate-300 hover:bg-slate-800 cursor-pointer">
							<span class="text-sm leading-none">🚀</span>
							<span>Bệ phóng Artemis</span>
						</button>
						<button type="button" onclick="switchScene(7)" id="navScene7" class="scene-btn btn-festive w-full px-2 py-1 rounded-xl text-[11px] sm:text-xs font-bold flex items-center gap-1.5 border border-transparent text-slate-300 hover:bg-slate-800 cursor-pointer">
							<span class="text-sm leading-none">🌕</span>
							<span>Mặt Trăng</span>
						</button>
					</div>

					<div class="h-px bg-white/15 my-0.5 shrink-0"></div>

					<!-- Context Quick Action Button -->
					<button type="button" id="btnContextAreaAction" onclick="triggerContextAreaAction()" class="btn-festive w-full bg-gradient-to-r from-amber-500 to-orange-500 hover:brightness-110 text-slate-950 px-2 py-1.5 rounded-xl text-[11px] sm:text-xs font-extrabold flex items-center justify-center gap-1 shadow-md cursor-pointer shrink-0">
						<span id="ctxAreaIcon" class="text-sm leading-none">🎆</span>
						<span id="ctxAreaLabel">Bắn pháo hoa</span>
					</button>

					<div class="h-px bg-white/15 my-0.5 shrink-0"></div>

					<div class="text-[10px] font-extrabold uppercase tracking-wider text-amber-300 px-1">Thời Trang & Chăm Sóc</div>
					<div class="flex flex-col gap-0.5">
						<button type="button" onclick="openWardrobeModal()" class="btn-festive w-full bg-fuchsia-600/85 hover:bg-fuchsia-500 border border-fuchsia-400/60 px-2 py-1 rounded-xl text-[11px] sm:text-xs font-extrabold text-white flex items-center justify-between cursor-pointer">
							<span class="flex items-center gap-1">
								<span>👗</span>
								<span>Thay đồ & Son</span>
							</span>
							<span class="text-[9px] bg-white/20 px-1 rounded">Mới</span>
						</button>

						<button type="button" onclick="openStyleShopModal()" class="btn-festive w-full bg-amber-600/85 hover:bg-amber-500 border border-amber-300/60 px-2 py-1 rounded-xl text-[11px] sm:text-xs font-extrabold text-white flex items-center justify-between cursor-pointer">
							<span class="flex items-center gap-1">
								<span>💎</span>
								<span>Shop Đồ & Chơi</span>
							</span>
							<span class="text-[9px] text-amber-200">Nola</span>
						</button>

						<button type="button" onclick="openDiningTableModal()" class="btn-festive w-full bg-amber-500/25 hover:bg-amber-500/40 border border-amber-400/60 px-2 py-1 rounded-xl text-[11px] sm:text-xs font-extrabold text-amber-200 flex items-center justify-between cursor-pointer">
							<span class="flex items-center gap-1">
								<span>🍽️</span>
								<span>Bàn ăn</span>
							</span>
							<span id="foodCountBadge" class="bg-amber-400 text-slate-950 text-[10px] font-black px-1.5 rounded-full">2</span>
						</button>

						<button type="button" onclick="groomSnoopy()" class="btn-festive w-full bg-teal-600/80 hover:bg-teal-500 border border-teal-400/60 px-2 py-1 rounded-xl text-[11px] sm:text-xs font-extrabold text-white flex items-center gap-1.5 cursor-pointer">
							<span>🛁</span>
							<span>Tắm & Chải lông</span>
						</button>

						<button type="button" id="btnSleepToggle" onclick="toggleSleepState()" class="btn-festive w-full bg-indigo-600/85 hover:bg-indigo-500 border border-indigo-400/60 px-2 py-1 rounded-xl text-[11px] sm:text-xs font-extrabold text-white flex items-center gap-1.5 cursor-pointer">
							<span>💤</span>
							<span>Đi ngủ</span>
						</button>

						<button type="button" onclick="openDailyGift()" class="btn-festive w-full bg-rose-600/85 hover:bg-rose-500 border border-rose-400/60 px-2 py-1 rounded-xl text-[11px] sm:text-xs font-extrabold text-white flex items-center justify-between cursor-pointer">
							<span class="flex items-center gap-1">
								<span>🎁</span>
								<span>Mở quà</span>
							</span>
							<span id="giftReadyDot" class="w-2 h-2 rounded-full bg-amber-300 animate-ping"></span>
						</button>

						<button type="button" onclick="openModal('questModal')" class="btn-festive w-full bg-red-600/85 hover:bg-red-500 border border-red-400/60 px-2 py-1 rounded-xl text-[11px] sm:text-xs font-extrabold text-white flex items-center justify-between cursor-pointer">
							<span class="flex items-center gap-1">
								<span>📋</span>
								<span>Nhiệm vụ</span>
							</span>
							<span id="questBadge" class="bg-amber-400 text-slate-900 text-[10px] font-black px-1.5 rounded-full">!</span>
						</button>

						<button type="button" onclick="openModal('minigameModal'); startMinigame('xo');" class="btn-festive w-full bg-purple-600/85 hover:bg-purple-500 border border-purple-400/60 px-2 py-1 rounded-xl text-[11px] sm:text-xs font-extrabold text-white flex items-center justify-between cursor-pointer">
							<span class="flex items-center gap-1">
								<span>🎮</span>
								<span>Trò chơi</span>
							</span>
							<span class="text-[10px] font-black text-amber-300">+5N</span>
						</button>

						<button type="button" onclick="openAccountModal()" class="btn-festive w-full bg-cyan-700/85 hover:bg-cyan-600 border border-cyan-400/60 px-2 py-1 rounded-xl text-[11px] sm:text-xs font-extrabold text-white flex items-center justify-between cursor-pointer">
							<span class="flex items-center gap-1">
								<span>🔐</span>
								<span>Tài khoản</span>
							</span>
							<span class="text-[9px] text-cyan-200">Lưu</span>
						</button>

						<button type="button" id="btnAudio" class="btn-festive w-full bg-emerald-600 hover:bg-emerald-500 px-2 py-1 rounded-xl text-[11px] sm:text-xs font-extrabold text-white flex items-center gap-1.5 shadow cursor-pointer">
							<span id="audioIcon">🔇</span>
							<span id="audioLabel">Nhạc nền</span>
						</button>
					</div>
				</div>

				<!-- Triangle Pull-Tab Handle Button (▶ / ◀) -->
				<button type="button" id="btnToggleLeftDrawer" onclick="toggleLeftDrawer()" aria-label="Mở hoặc thu gọn thanh công cụ" title="Bấm để mở / thu gọn thanh công cụ" class="pointer-events-auto glass-panel border-l-0 border-2 border-amber-400 bg-slate-900/95 hover:bg-amber-400 hover:text-slate-950 text-amber-300 w-9 h-[64px] rounded-r-2xl shadow-2xl flex items-center justify-center cursor-pointer transition-colors shrink-0">
					<svg id="drawerTriangleSvg" viewBox="0 0 24 24" class="w-5 h-5 fill-current transition-transform duration-300 rotate-180">
						<polygon points="5,3 21,12 5,21" />
					</svg>
				</button>
			</div>

			<!-- Bottom-Right Compact Movement D-Pad -->
			<div class="fixed bottom-2.5 right-2.5 z-20 flex items-center gap-1 glass-panel p-1 rounded-2xl shadow-xl">
				<button id="btnTouchLeft" class="btn-festive w-9 h-8 sm:w-10 sm:h-9 rounded-xl bg-slate-800/90 hover:bg-slate-700 active:bg-amber-500/40 border border-slate-600 flex items-center justify-center text-xs font-extrabold" title="Đi sang trái (Phím A)">◀ A</button>
				<button id="btnTouchJump" class="btn-festive w-10 h-8 sm:w-11 sm:h-9 rounded-xl bg-slate-800/90 hover:bg-slate-700 active:bg-emerald-500/40 border border-slate-600 flex items-center justify-center text-xs font-extrabold text-emerald-300" title="Nhảy (Phím S / Space)">▲ S</button>
				<button id="btnTouchRight" class="btn-festive w-9 h-8 sm:w-10 sm:h-9 rounded-xl bg-slate-800/90 hover:bg-slate-700 active:bg-amber-500/40 border border-slate-600 flex items-center justify-center text-xs font-extrabold" title="Đi sang phải (Phím D / B)">B ▶</button>
			</div>

			<!-- Toast Notification Container -->
			<div id="toastContainer" class="fixed top-20 left-1/2 -translate-x-1/2 z-50 pointer-events-none flex flex-col items-center gap-1"></div>
		</div>

		<!-- ==================== MODALS ==================== -->

		<!-- ACCOUNT LOGIN / REGISTER & CLOUD-LIKE LOCAL SAVE MODAL -->
		<div id="accountModal" class="fixed inset-0 z-50 hidden bg-black/80 backdrop-blur-md flex items-center justify-center p-2 sm:p-4">
			<div class="glass-panel bg-slate-900/95 border-cyan-400/50 rounded-3xl w-full max-w-md overflow-hidden shadow-2xl">
				<div class="px-4 py-3 border-b border-slate-700 flex items-center justify-between bg-gradient-to-r from-cyan-900/80 to-indigo-900/70">
					<div class="flex items-center gap-2">
						<span class="text-2xl">🔐</span>
						<div>
							<h2 class="text-base font-extrabold text-cyan-200">Tài Khoản & Lưu Trữ Hành Trình</h2>
							<p class="text-[11px] text-slate-300">Đăng nhập / Tạo tài khoản để lưu tiến trình chơi</p>
						</div>
					</div>
					<button onclick="closeModal('accountModal')" class="w-8 h-8 rounded-full bg-slate-800 hover:bg-red-600 flex items-center justify-center font-bold">✕</button>
				</div>

				<div class="p-4 space-y-3">
					<div id="accountStatusBox" class="bg-slate-800/90 border border-slate-700 rounded-2xl p-2.5 text-xs flex items-center justify-between">
						<div>
							Trạng thái: <b id="accountCurrentUserLabel" class="text-amber-300">Chưa đăng nhập (Khách)</b>
						</div>
						<button type="button" onclick="saveAccountProgress(true)" class="bg-emerald-600 hover:bg-emerald-500 text-white px-2.5 py-1 rounded-lg text-[11px] font-extrabold">💾 Lưu ngay</button>
					</div>

					<div class="space-y-2">
						<label class="block text-xs font-bold text-slate-300">Tên tài khoản</label>
						<input id="accUsernameInput" type="text" placeholder="Ví dụ: snoopy_fan_2026" class="w-full px-3 py-2 rounded-xl bg-slate-800 border border-slate-600 text-sm text-white focus:outline-none focus:border-cyan-400" />
						<label class="block text-xs font-bold text-slate-300">Mật khẩu</label>
						<input id="accPasswordInput" type="password" placeholder="Nhập mật khẩu..." class="w-full px-3 py-2 rounded-xl bg-slate-800 border border-slate-600 text-sm text-white focus:outline-none focus:border-cyan-400" />
					</div>

					<div class="grid grid-cols-2 gap-2 pt-1">
						<button type="button" onclick="handleAccountAuth('login')" class="py-2 rounded-xl bg-cyan-600 hover:bg-cyan-500 text-white text-xs font-extrabold cursor-pointer">🔑 Đăng nhập</button>
						<button type="button" onclick="handleAccountAuth('register')" class="py-2 rounded-xl bg-amber-400 hover:bg-amber-300 text-slate-950 text-xs font-extrabold cursor-pointer">✨ Tạo tài khoản mới</button>
					</div>

					<div id="accountSavedList" class="text-[11px] text-slate-400 pt-1"></div>
				</div>
			</div>
		</div>

		<!-- WARDROBE, OUTFITS & MAKEUP STUDIO MODAL -->
		<div id="wardrobeModal" class="fixed inset-0 z-40 hidden bg-black/80 backdrop-blur-md flex items-center justify-center p-2 sm:p-4">
			<div class="glass-panel bg-slate-900/95 border-fuchsia-400/50 rounded-3xl w-full max-w-4xl max-h-[92vh] flex flex-col overflow-hidden shadow-2xl">
				<div class="px-4 py-3 border-b border-slate-700 flex items-center justify-between bg-gradient-to-r from-fuchsia-900/80 to-indigo-900/70">
					<div class="flex items-center gap-2.5">
						<span class="text-2xl">👗</span>
						<div>
							<h2 class="text-base sm:text-lg font-extrabold text-fuchsia-200">Phòng Thay Đồ & Trang Điểm Cho Snoopy</h2>
							<p class="text-xs text-slate-300">Mặc đồ Vest, Đầm, Áo dài, Phi hành gia NASA, Nón lá, Nơ, Cà vạt & Trang điểm đủ bảng màu!</p>
						</div>
					</div>
					<button onclick="closeModal('wardrobeModal')" class="w-8 h-8 rounded-full bg-slate-800 hover:bg-red-600 flex items-center justify-center font-bold">✕</button>
				</div>

				<div class="p-3 sm:p-4 overflow-y-auto grid grid-cols-1 md:grid-cols-12 gap-3 sm:gap-4">
					<div class="md:col-span-5 bg-slate-800/80 border border-slate-700 rounded-2xl p-3 flex flex-col items-center justify-between">
						<div class="text-xs font-extrabold text-amber-300 mb-1">✨ Xem Trước Snoopy</div>
						<canvas id="wardrobePreviewCanvas" width="260" height="230" class="rounded-2xl bg-gradient-to-b from-indigo-950 via-slate-900 to-slate-800 border border-slate-600"></canvas>
						<div class="w-full grid grid-cols-3 gap-1.5 mt-2">
							<button onclick="clearOutfit()" class="py-1.5 rounded-xl bg-slate-700 hover:bg-slate-600 text-[11px] font-bold">Tháo đồ</button>
							<button onclick="clearMakeup()" class="py-1.5 rounded-xl bg-slate-700 hover:bg-slate-600 text-[11px] font-bold">Tẩy trang</button>
							<button onclick="randomizeStyle()" class="py-1.5 rounded-xl bg-fuchsia-600 hover:bg-fuchsia-500 text-[11px] font-extrabold">🎲 Phối ngẫu nhiên</button>
						</div>
					</div>

					<div class="md:col-span-7 flex flex-col gap-2.5">
						<div class="flex gap-1.5 bg-slate-800 p-1.5 rounded-2xl border border-slate-700">
							<button onclick="switchWardrobeTab('outfits')" id="wTab_outfits" class="flex-1 py-1.5 rounded-xl text-xs font-extrabold bg-fuchsia-600 text-white">👔 Trang Phục</button>
							<button onclick="switchWardrobeTab('accessories')" id="wTab_accessories" class="flex-1 py-1.5 rounded-xl text-xs font-extrabold bg-slate-700 text-slate-200">🎩 Nón & Phụ Kiện</button>
							<button onclick="switchWardrobeTab('makeup')" id="wTab_makeup" class="flex-1 py-1.5 rounded-xl text-xs font-extrabold bg-slate-700 text-slate-200">💄 Trang Điểm (Son & Màu)</button>
						</div>

						<div id="wardrobeContentArea" class="bg-slate-800/60 border border-slate-700 rounded-2xl p-3 max-h-[52vh] overflow-y-auto space-y-3"></div>
					</div>
				</div>
			</div>
		</div>

		<!-- JEWELRY, TOYS, ROCKET BOOSTER & STYLE SHOP MODAL -->
		<div id="styleShopModal" class="fixed inset-0 z-40 hidden bg-black/80 backdrop-blur-sm flex items-center justify-center p-3">
			<div class="glass-panel bg-slate-900/95 border-amber-400/50 rounded-3xl w-full max-w-4xl max-h-[88vh] flex flex-col overflow-hidden shadow-2xl">
				<div class="p-4 border-b border-slate-700 flex items-center justify-between bg-gradient-to-r from-amber-900/80 to-purple-900/70">
					<div class="flex items-center gap-2.5">
						<span class="text-2xl">🎅</span>
						<div>
							<h2 class="text-base sm:text-lg font-extrabold text-amber-300">Cửa Hàng Đồ Chơi, Trang Sức & Linh Kiện Tên Lửa</h2>
							<p class="text-xs text-slate-300 flex items-center gap-1.5">
								Số dư: <b id="styleShopCoinText" class="text-amber-300">0</b>
								<span class="nola-sticker w-4 h-4 rounded-full inline-flex items-center justify-center text-[9px] font-black">N</span>
								<span>Nola</span>
							</p>
						</div>
					</div>
					<button onclick="closeModal('styleShopModal')" class="w-8 h-8 rounded-full bg-slate-800 hover:bg-red-600 flex items-center justify-center font-bold">✕</button>
				</div>
				<div id="styleShopBody" class="p-4 overflow-y-auto space-y-5"></div>
			</div>
		</div>

		<!-- CLOSE-UP DINING TABLE MODAL -->
		<div id="diningModal" class="fixed inset-0 z-40 hidden bg-black/80 backdrop-blur-md flex items-center justify-center p-2 sm:p-4">
			<div class="glass-panel bg-slate-900/95 border-amber-400/50 rounded-3xl w-full max-w-3xl max-h-[92vh] flex flex-col overflow-hidden shadow-2xl">
				<div class="px-4 py-3 border-b border-slate-700 flex items-center justify-between bg-gradient-to-r from-red-900/75 to-amber-900/55">
					<div class="flex items-center gap-2.5">
						<span class="text-2xl">🍽️</span>
						<div>
							<h2 class="text-base sm:text-lg font-extrabold text-amber-300">Bàn Ăn Giáng Sinh (Góc Cận Cảnh)</h2>
							<p class="text-xs text-slate-200">Chọn món bày lên đĩa, sau đó kéo chiếc muỗng múc từng miếng đút cho Snoopy!</p>
						</div>
					</div>
					<button onclick="closeDiningTableModal()" class="w-8 h-8 rounded-full bg-slate-800 hover:bg-red-600 flex items-center justify-center font-bold">✕</button>
				</div>

				<div class="relative w-full bg-amber-950/40 flex flex-col items-center justify-center">
					<canvas id="diningCanvas" width="720" height="360" class="w-full max-h-[54vh] block cursor-grab active:cursor-grabbing touch-none"></canvas>
					<div id="diningHintBanner" class="absolute top-2.5 left-1/2 -translate-x-1/2 bg-slate-950/80 border border-amber-400/50 px-3.5 py-1 rounded-full text-xs font-extrabold text-amber-200 shadow-lg pointer-events-none whitespace-nowrap">
						👇 Chọn một món ăn bên dưới để bày lên đĩa!
					</div>
				</div>

				<div class="p-3 bg-slate-950/85 border-t border-slate-700">
					<div class="flex items-center justify-between mb-2">
						<span class="text-xs font-extrabold text-amber-300">🍱 Khay món ăn của bạn (Bấm để bày ra đĩa):</span>
						<button onclick="closeDiningTableModal(); switchScene(2); openKitchenModal();" class="text-[11px] bg-orange-500 hover:bg-orange-400 text-slate-950 font-extrabold px-2.5 py-1 rounded-lg">👨‍🍳 Vào Bếp Nấu Thêm</button>
					</div>
					<div id="diningInventoryList" class="flex items-center gap-2 overflow-x-auto pb-1 min-h-[54px]"></div>
				</div>
			</div>
		</div>

		<!-- FRIDGE & KITCHEN COOKING MODAL -->
		<div id="kitchenModal" class="fixed inset-0 z-40 hidden bg-black/75 backdrop-blur-sm flex items-center justify-center p-3">
			<div class="glass-panel bg-slate-900/95 border-amber-500/40 rounded-3xl w-full max-w-4xl max-h-[88vh] flex flex-col overflow-hidden shadow-2xl">
				<div class="p-4 border-b border-slate-700 flex items-center justify-between bg-gradient-to-r from-red-900/60 to-amber-900/40">
					<div class="flex items-center gap-2">
						<span class="text-2xl">👨‍🍳</span>
						<div>
							<h2 class="text-base sm:text-lg font-extrabold text-amber-300">Nhà Bếp & Tủ Lạnh Giáng Sinh</h2>
							<p class="text-xs text-slate-300">Lấy nguyên liệu từ tủ lạnh và nấu 12 món ăn ngon cho Snoopy</p>
						</div>
					</div>
					<button onclick="closeModal('kitchenModal')" class="w-8 h-8 rounded-full bg-slate-800 hover:bg-red-600 flex items-center justify-center font-bold">✕</button>
				</div>

				<div class="p-4 overflow-y-auto grid grid-cols-1 md:grid-cols-12 gap-4">
					<div class="md:col-span-5 bg-slate-800/70 rounded-2xl p-3 border border-slate-700">
						<h3 class="text-sm font-extrabold text-sky-300 mb-2 flex items-center justify-between">
							<span>🧊 Tủ lạnh nguyên liệu</span>
							<button onclick="closeModal('kitchenModal'); switchScene(4);" class="text-[11px] bg-emerald-600 hover:bg-emerald-500 text-white px-2 py-0.5 rounded-lg">+ Đi Siêu thị</button>
						</h3>
						<div id="fridgeGrid" class="grid grid-cols-3 gap-2"></div>
					</div>

					<div class="md:col-span-7 bg-slate-800/70 rounded-2xl p-3 border border-slate-700">
						<h3 class="text-sm font-extrabold text-orange-300 mb-2">🍳 Công Thức Nấu Ăn (12 Món)</h3>
						<div id="recipeList" class="grid grid-cols-1 sm:grid-cols-2 gap-2.5 max-h-[52vh] overflow-y-auto pr-1"></div>
					</div>
				</div>
			</div>
		</div>

		<!-- SUPERMARKET SHELF MODAL -->
		<div id="shopModal" class="fixed inset-0 z-40 hidden bg-black/75 backdrop-blur-sm flex items-center justify-center p-3">
			<div class="glass-panel bg-slate-900/95 border-emerald-500/40 rounded-3xl w-full max-w-4xl max-h-[88vh] flex flex-col overflow-hidden shadow-2xl">
				<div class="p-4 border-b border-slate-700 flex items-center justify-between bg-gradient-to-r from-emerald-900/80 to-red-900/60">
					<div class="flex items-center gap-2.5">
						<span class="text-2xl">🛍️</span>
						<div>
							<h2 class="text-base sm:text-lg font-extrabold text-emerald-300">Kệ Hàng Siêu Thị Giáng Sinh</h2>
							<p class="text-xs text-slate-300 flex items-center gap-1.5">
								Số dư hiện tại: <b id="shopCoinText" class="text-amber-300">0</b>
								<span class="nola-sticker w-4 h-4 rounded-full inline-flex items-center justify-center text-[9px] font-black">N</span>
								<span>Nola</span>
							</p>
						</div>
					</div>
					<button onclick="closeModal('shopModal')" class="w-8 h-8 rounded-full bg-slate-800 hover:bg-red-600 flex items-center justify-center font-bold">✕</button>
				</div>

				<div class="p-4 overflow-y-auto space-y-5">
					<div>
						<h3 class="text-sm font-extrabold text-rose-300 mb-2 flex items-center gap-1.5">
							<span>🍰</span>
							<span>Quầy Bánh & Đồ Ăn Sẵn (Bày lên bàn ăn ngay)</span>
						</h3>
						<div id="shopReadyFoodGrid" class="grid grid-cols-2 sm:grid-cols-4 gap-2.5"></div>
					</div>

					<div>
						<h3 class="text-sm font-extrabold text-amber-300 mb-2 flex items-center gap-1.5">
							<span>🥩</span>
							<span>Quầy Nguyên Liệu Nấu Ăn (Lưu vào Tủ lạnh)</span>
						</h3>
						<div id="shopIngredientsGrid" class="grid grid-cols-2 sm:grid-cols-4 gap-2.5"></div>
					</div>

					<div>
						<h3 class="text-sm font-extrabold text-lime-300 mb-2 flex items-center gap-1.5">
							<span>🌱</span>
							<span>Quầy Hạt Giống Trồng Vườn</span>
						</h3>
						<div id="shopSeedsGrid" class="grid grid-cols-2 sm:grid-cols-3 gap-2.5"></div>
					</div>
				</div>
			</div>
		</div>

		<!-- GARDEN PLANTING MODAL -->
		<div id="gardenModal" class="fixed inset-0 z-40 hidden bg-black/75 backdrop-blur-sm flex items-center justify-center p-3">
			<div class="glass-panel bg-slate-900/95 border-lime-500/40 rounded-3xl w-full max-w-2xl max-h-[85vh] flex flex-col overflow-hidden shadow-2xl">
				<div class="p-4 border-b border-slate-700 flex items-center justify-between bg-gradient-to-r from-lime-900/60 to-emerald-900/60">
					<div class="flex items-center gap-2">
						<span class="text-2xl">🌻</span>
						<div>
							<h2 class="text-base sm:text-lg font-extrabold text-lime-300">Chăm Sóc Khu Vườn</h2>
							<p class="text-xs text-slate-300">Gieo hạt, tưới nước và thu hoạch nông sản tươi sạch (Cẩn thận dính bùn nhé!)</p>
						</div>
					</div>
					<button onclick="closeModal('gardenModal')" class="w-8 h-8 rounded-full bg-slate-800 hover:bg-red-600 flex items-center justify-center font-bold">✕</button>
				</div>
				<div class="p-4 overflow-y-auto space-y-4">
					<div id="gardenPlotsUI" class="grid grid-cols-2 sm:grid-cols-3 gap-3"></div>
					<div class="bg-slate-800/80 p-3 rounded-2xl border border-slate-700">
						<div class="text-xs font-bold text-slate-300 mb-2">Túi hạt giống của bạn (Chọn loại hạt để gieo):</div>
						<div id="seedBagUI" class="flex flex-wrap gap-2"></div>
					</div>
				</div>
			</div>
		</div>

		<!-- QUESTS MODAL -->
		<div id="questModal" class="fixed inset-0 z-40 hidden bg-black/75 backdrop-blur-sm flex items-center justify-center p-3">
			<div class="glass-panel bg-slate-900/95 border-red-500/40 rounded-3xl w-full max-w-xl max-h-[85vh] flex flex-col overflow-hidden shadow-2xl">
				<div class="p-4 border-b border-slate-700 flex items-center justify-between bg-gradient-to-r from-red-900/70 to-amber-900/50">
					<div class="flex items-center gap-2">
						<span class="text-2xl">📜</span>
						<div>
							<h2 class="text-base sm:text-lg font-extrabold text-amber-300">Bảng Nhiệm Vụ Giáng Sinh & Vũ Trụ</h2>
							<p class="text-xs text-slate-300">Hoàn thành nhiệm vụ để nhận thưởng Nola (N) & kinh nghiệm</p>
						</div>
					</div>
					<button onclick="closeModal('questModal')" class="w-8 h-8 rounded-full bg-slate-800 hover:bg-red-600 flex items-center justify-center font-bold">✕</button>
				</div>
				<div id="questListUI" class="p-4 overflow-y-auto space-y-2.5"></div>
			</div>
		</div>

		<!-- MINIGAMES HUB MODAL -->
		<div id="minigameModal" class="fixed inset-0 z-40 hidden bg-black/80 backdrop-blur-sm flex items-center justify-center p-3">
			<div class="glass-panel bg-slate-900/95 border-indigo-500/40 rounded-3xl w-full max-w-2xl max-h-[92vh] flex flex-col overflow-hidden shadow-2xl">
				<div class="p-3.5 border-b border-slate-700 flex items-center justify-between bg-gradient-to-r from-indigo-900/70 to-purple-900/50">
					<div class="flex items-center gap-2">
						<span class="text-2xl">🎮</span>
						<div>
							<h2 class="text-base sm:text-lg font-extrabold text-indigo-300">Khu Vui Chơi Giáng Sinh (6 Trò Chơi)</h2>
							<p class="text-xs text-slate-300 flex items-center gap-1">
								Thắng mỗi trò nhận <b class="text-amber-300">5+</b>
								<span class="nola-sticker w-4 h-4 rounded-full inline-flex items-center justify-center text-[9px] font-black">N</span>
								<span>Nola (Độ khó tăng dần!)</span>
							</p>
						</div>
					</div>
					<button onclick="closeMinigameModal()" class="w-8 h-8 rounded-full bg-slate-800 hover:bg-red-600 flex items-center justify-center font-bold">✕</button>
				</div>

				<div class="p-2 bg-slate-800/80 border-b border-slate-700 grid grid-cols-3 sm:grid-cols-6 gap-1.5">
					<button onclick="startMinigame('xo')" id="tabMg_xo" class="mg-tab px-2 py-1.5 rounded-xl text-[11px] font-bold bg-indigo-600 text-white">❌⭕ Cờ X-O</button>
					<button onclick="startMinigame('puzzle')" id="tabMg_puzzle" class="mg-tab px-2 py-1.5 rounded-xl text-[11px] font-bold bg-slate-700 text-slate-200">🧩 Xếp Hình</button>
					<button onclick="startMinigame('bounce')" id="tabMg_bounce" class="mg-tab px-2 py-1.5 rounded-xl text-[11px] font-bold bg-slate-700 text-slate-200">🏐 Chọi Bóng</button>
					<button onclick="startMinigame('snowball')" id="tabMg_snowball" class="mg-tab px-2 py-1.5 rounded-xl text-[11px] font-bold bg-slate-700 text-slate-200">❄️ Ném Tuyết</button>
					<button onclick="startMinigame('catch')" id="tabMg_catch" class="mg-tab px-2 py-1.5 rounded-xl text-[11px] font-bold bg-slate-700 text-slate-200">🎁 Hứng Quà</button>
					<button onclick="startMinigame('memory')" id="tabMg_memory" class="mg-tab px-2 py-1.5 rounded-xl text-[11px] font-bold bg-slate-700 text-slate-200">🃏 Lật Thẻ</button>
				</div>

				<div id="minigameBody" class="p-4 flex-1 overflow-y-auto flex flex-col items-center justify-center min-h-[340px]"></div>
			</div>
		</div>

		<script>
			/**
			* ============================================================================
			* 1. WEB AUDIO API - NHẠC NỀN GIÁNG SINH, TIẾNG SNOOPY KÊU ĐÓI & SFX
			* ============================================================================
			*/
			class ChristmasAudio {
			constructor() {
			this.ctx = null;
			this.isPlaying = false;
			this.bgmTimer = null;
			this.noteIndex = 0;
			this.melody = [
			{ f: 329.63, d: 0.24 }, { f: 329.63, d: 0.24 }, { f: 329.63, d: 0.48 },
			{ f: 329.63, d: 0.24 }, { f: 329.63, d: 0.24 }, { f: 329.63, d: 0.48 },
			{ f: 329.63, d: 0.24 }, { f: 392.00, d: 0.24 }, { f: 261.63, d: 0.34 }, { f: 293.66, d: 0.14 }, { f: 329.63, d: 0.78 },
			{ f: 349.23, d: 0.24 }, { f: 349.23, d: 0.24 }, { f: 349.23, d: 0.34 }, { f: 349.23, d: 0.14 },
			{ f: 349.23, d: 0.24 }, { f: 329.63, d: 0.24 }, { f: 329.63, d: 0.24 }, { f: 329.63, d: 0.24 },
			{ f: 329.63, d: 0.24 }, { f: 293.66, d: 0.24 }, { f: 293.66, d: 0.24 }, { f: 329.63, d: 0.24 }, { f: 293.66, d: 0.48 }, { f: 392.00, d: 0.48 },
			{ f: 0, d: 0.32 },
			{ f: 261.63, d: 0.26 }, { f: 349.23, d: 0.26 }, { f: 349.23, d: 0.14 }, { f: 392.00, d: 0.14 }, { f: 349.23, d: 0.14 }, { f: 329.63, d: 0.14 },
			{ f: 293.66, d: 0.26 }, { f: 293.66, d: 0.26 }, { f: 293.66, d: 0.26 },
			{ f: 392.00, d: 0.26 }, { f: 392.00, d: 0.14 }, { f: 440.00, d: 0.14 }, { f: 392.00, d: 0.14 }, { f: 349.23, d: 0.14 },
			{ f: 329.63, d: 0.26 }, { f: 261.63, d: 0.26 }, { f: 261.63, d: 0.26 },
			{ f: 440.00, d: 0.26 }, { f: 440.00, d: 0.14 }, { f: 493.88, d: 0.14 }, { f: 440.00, d: 0.14 }, { f: 392.00, d: 0.14 },
			{ f: 349.23, d: 0.26 }, { f: 293.66, d: 0.26 }, { f: 261.63, d: 0.14 }, { f: 261.63, d: 0.14 },
			{ f: 293.66, d: 0.26 }, { f: 392.00, d: 0.26 }, { f: 329.63, d: 0.26 }, { f: 349.23, d: 0.62 },
			{ f: 0, d: 0.45 }
			];
			}

			init() {
			if (!this.ctx) {
			this.ctx = new (window.AudioContext || window.webkitAudioContext)();
			}
			if (this.ctx.state === 'suspended') {
			this.ctx.resume();
			}
			}

			toggle() {
			this.init();
			this.isPlaying = !this.isPlaying;
			const btn = document.getElementById('btnAudio');
			const icon = document.getElementById('audioIcon');
			const label = document.getElementById('audioLabel');
			if (this.isPlaying) {
			icon.textContent = '🎵';
			label.textContent = 'Đang phát';
			btn.classList.remove('bg-emerald-600', 'text-white');
			btn.classList.add('bg-amber-400', 'text-slate-950');
			this.playNextNote();
			} else {
			icon.textContent = '🔇';
			label.textContent = 'Nhạc nền';
			btn.classList.add('bg-emerald-600', 'text-white');
			btn.classList.remove('bg-amber-400', 'text-slate-950');
			clearTimeout(this.bgmTimer);
			}
			}

			playNextNote() {
			if (!this.isPlaying) return;
			const note = this.melody[this.noteIndex];
			this.noteIndex = (this.noteIndex + 1) % this.melody.length;

			if (note.f > 0 && this.ctx) {
			const now = this.ctx.currentTime;
			const osc = this.ctx.createOscillator();
			const harm = this.ctx.createOscillator();
			const gain = this.ctx.createGain();
			osc.type = 'triangle';
			harm.type = 'sine';
			osc.frequency.setValueAtTime(note.f * 2, now);
			harm.frequency.setValueAtTime(note.f * 4, now);

			gain.gain.setValueAtTime(0.001, now);
			gain.gain.exponentialRampToValueAtTime(0.055, now + 0.02);
			gain.gain.exponentialRampToValueAtTime(0.0008, now + note.d * 1.3);

			osc.connect(gain);
			harm.connect(gain);
			gain.connect(this.ctx.destination);
			osc.start(now);
			harm.start(now);
			osc.stop(now + note.d * 1.35);
			harm.stop(now + note.d * 1.35);
			}

			this.bgmTimer = setTimeout(() => this.playNextNote(), note.d * 940);
			}

			playHungryCry() {
			try {
			this.init();
			const now = this.ctx.currentTime;
			[0, 0.22].forEach((offset, idx) => {
			const osc = this.ctx.createOscillator();
			const gain = this.ctx.createGain();
			osc.type = 'triangle';
			const baseFreq = idx === 0 ? 430 : 490;
			osc.frequency.setValueAtTime(baseFreq, now + offset);
			osc.frequency.exponentialRampToValueAtTime(baseFreq * 1.32, now + offset + 0.07);
			osc.frequency.exponentialRampToValueAtTime(baseFreq * 0.72, now + offset + 0.18);

			gain.gain.setValueAtTime(0.001, now + offset);
			gain.gain.exponentialRampToValueAtTime(0.14, now + offset + 0.03);
			gain.gain.exponentialRampToValueAtTime(0.001, now + offset + 0.19);

			osc.connect(gain);
			gain.connect(this.ctx.destination);
			osc.start(now + offset);
			osc.stop(now + offset + 0.2);
			});
			} catch (e) {}
			}

			playSfx(type) {
			try {
			this.init();
			const now = this.ctx.currentTime;
			const osc = this.ctx.createOscillator();
			const gain = this.ctx.createGain();
			osc.connect(gain);
			gain.connect(this.ctx.destination);

			if (type === 'jump') {
			osc.type = 'sine';
			osc.frequency.setValueAtTime(260, now);
			osc.frequency.exponentialRampToValueAtTime(520, now + 0.16);
			gain.gain.setValueAtTime(0.12, now);
			gain.gain.exponentialRampToValueAtTime(0.001, now + 0.17);
			osc.start(now);
			osc.stop(now + 0.18);
			} else if (type === 'bonk') {
			osc.type = 'triangle';
			osc.frequency.setValueAtTime(620, now);
			osc.frequency.exponentialRampToValueAtTime(240, now + 0.14);
			gain.gain.setValueAtTime(0.15, now);
			gain.gain.exponentialRampToValueAtTime(0.001, now + 0.15);
			osc.start(now);
			osc.stop(now + 0.16);
			} else if (type === 'eat') {
			osc.type = 'triangle';
			osc.frequency.setValueAtTime(380, now);
			osc.frequency.setValueAtTime(520, now + 0.08);
			osc.frequency.setValueAtTime(660, now + 0.16);
			gain.gain.setValueAtTime(0.15, now);
			gain.gain.exponentialRampToValueAtTime(0.001, now + 0.26);
			osc.start(now);
			osc.stop(now + 0.27);
			} else if (type === 'coin' || type === 'win') {
			osc.type = 'sine';
			osc.frequency.setValueAtTime(587.33, now);
			osc.frequency.setValueAtTime(880, now + 0.09);
			gain.gain.setValueAtTime(0.14, now);
			gain.gain.exponentialRampToValueAtTime(0.001, now + 0.35);
			osc.start(now);
			osc.stop(now + 0.36);
			} else if (type === 'cook') {
			osc.type = 'sawtooth';
			osc.frequency.setValueAtTime(180, now);
			osc.frequency.linearRampToValueAtTime(320, now + 0.3);
			gain.gain.setValueAtTime(0.08, now);
			gain.gain.exponentialRampToValueAtTime(0.001, now + 0.32);
			osc.start(now);
			osc.stop(now + 0.33);
			} else if (type === 'throw') {
			osc.type = 'sine';
			osc.frequency.setValueAtTime(450, now);
			osc.frequency.exponentialRampToValueAtTime(160, now + 0.14);
			gain.gain.setValueAtTime(0.1, now);
			gain.gain.exponentialRampToValueAtTime(0.001, now + 0.15);
			osc.start(now);
			osc.stop(now + 0.16);
			} else if (type === 'firework') {
			osc.type = 'sine';
			osc.frequency.setValueAtTime(320, now);
			osc.frequency.exponentialRampToValueAtTime(980, now + 0.28);
			gain.gain.setValueAtTime(0.11, now);
			gain.gain.exponentialRampToValueAtTime(0.001, now + 0.32);
			osc.start(now);
			osc.stop(now + 0.34);
			} else if (type === 'bell') {
			osc.type = 'sine';
			osc.frequency.setValueAtTime(1046.5, now);
			osc.frequency.setValueAtTime(1318.5, now + 0.1);
			gain.gain.setValueAtTime(0.14, now);
			gain.gain.exponentialRampToValueAtTime(0.001, now + 0.45);
			osc.start(now);
			osc.stop(now + 0.46);
			} else if (type === 'rocket') {
			osc.type = 'sawtooth';
			osc.frequency.setValueAtTime(75, now);
			osc.frequency.exponentialRampToValueAtTime(340, now + 0.9);
			gain.gain.setValueAtTime(0.16, now);
			gain.gain.exponentialRampToValueAtTime(0.001, now + 1.0);
			osc.start(now);
			osc.stop(now + 1.02);
			}
			} catch (e) {}
			}
			}
			const audio = new ChristmasAudio();
			document.getElementById('btnAudio').addEventListener('click', () => audio.toggle());

			/**
			* ============================================================================
			* 2. DỮ LIỆU GAME: NGUYÊN LIỆU, 12 MÓN ĂN, TRANG PHỤC, TRANG ĐIỂM & ĐỒ CHƠI
			* ============================================================================
			*/
			const INGREDIENTS = {
			flour:      { id: 'flour',      name: 'Bột mì',       icon: '🌾', price: 3, source: 'shop' },
			sugar:      { id: 'sugar',      name: 'Đường ngọt',   icon: '🍬', price: 2, source: 'shop' },
			egg:        { id: 'egg',        name: 'Trứng gà',     icon: '🥚', price: 3, source: 'shop' },
			milk:       { id: 'milk',       name: 'Sữa tươi',     icon: '🥛', price: 3, source: 'shop' },
			cheese:     { id: 'cheese',     name: 'Phô mai',      icon: '🧀', price: 4, source: 'shop' },
			meat:       { id: 'meat',       name: 'Thịt gà tây',  icon: '🍗', price: 6, source: 'shop' },
			salmon:     { id: 'salmon',     name: 'Cá hồi',       icon: '🐟', price: 7, source: 'shop' },
			choco:      { id: 'choco',      name: 'Socola',       icon: '🍫', price: 4, source: 'shop' },
			cream:      { id: 'cream',      name: 'Kem tươi',     icon: '🍦', price: 4, source: 'shop' },
			honey:      { id: 'honey',      name: 'Mật ong',      icon: '🍯', price: 4, source: 'shop' },
			strawberry: { id: 'strawberry', name: 'Dâu tây',      icon: '🍓', price: 5, source: 'garden' },
			carrot:     { id: 'carrot',     name: 'Cà rốt',       icon: '🥕', price: 3, source: 'garden' },
			tomato:     { id: 'tomato',     name: 'Cà chua',      icon: '🍅', price: 3, source: 'garden' },
			apple:      { id: 'apple',      name: 'Táo đỏ',       icon: '🍎', price: 4, source: 'garden' },
			pumpkin:    { id: 'pumpkin',    name: 'Bí đỏ',        icon: '🎃', price: 5, source: 'garden' },
			cabbage:    { id: 'cabbage',    name: 'Bắp cải',      icon: '🥬', price: 3, source: 'garden' }
			};

			const SEEDS = [
			{ id: 'seed_strawberry', crop: 'strawberry', name: 'Hạt Dâu tây', icon: '🍓', price: 2 },
			{ id: 'seed_carrot',     crop: 'carrot',     name: 'Hạt Cà rốt',  icon: '🥕', price: 1 },
			{ id: 'seed_tomato',     crop: 'tomato',     name: 'Hạt Cà chua', icon: '🍅', price: 1 },
			{ id: 'seed_apple',      crop: 'apple',      name: 'Cây Táo non', icon: '🍎', price: 2 },
			{ id: 'seed_pumpkin',    crop: 'pumpkin',    name: 'Hạt Bí đỏ',   icon: '🎃', price: 2 },
			{ id: 'seed_cabbage',    crop: 'cabbage',    name: 'Hạt Bắp cải', icon: '🥬', price: 1 }
			];

			const RECIPES = [
			{ id: 'gingerbread',  name: 'Bánh Quy Gừng Noel',      icon: '🍪', req: { flour: 1, sugar: 1, egg: 1 },        hunger: 24, happy: 12, exp: 36, shopPrice: 8 },
			{ id: 'hot_choco',    name: 'Socola Nóng Marshmallow', icon: '☕', req: { milk: 1, choco: 1, sugar: 1 },     hunger: 21, happy: 18, exp: 33, shopPrice: 7 },
			{ id: 'roast_turkey', name: 'Gà Tây Quay Giáng Sinh',  icon: '🍖', req: { meat: 1, carrot: 1, honey: 1 },     hunger: 45, happy: 24, exp: 66, shopPrice: 15 },
			{ id: 'pumpkin_soup', name: 'Súp Bí Đỏ Kem Tươi',    icon: '🥣', req: { pumpkin: 1, milk: 1, cream: 1 },   hunger: 30, happy: 15, exp: 45, shopPrice: 10 },
			{ id: 'straw_cake',   name: 'Bánh Kem Dâu Tây',      icon: '🎂', req: { flour: 1, strawberry: 1, cream: 1 }, hunger: 33, happy: 27, exp: 57, shopPrice: 12 },
			{ id: 'cheese_pizza', name: 'Pizza Phô Mai Cà Chua', icon: '🍕', req: { flour: 1, cheese: 1, tomato: 1 },  hunger: 36, happy: 18, exp: 51, shopPrice: 11 },
			{ id: 'salmon_steak', name: 'Cá Hồi Áp Chảo',        icon: '🍣', req: { salmon: 1, cabbage: 1, honey: 1 },  hunger: 39, happy: 18, exp: 60, shopPrice: 14 },
			{ id: 'veggie_salad', name: 'Salad Rau Củ Tươi',     icon: '🥗', req: { cabbage: 1, tomato: 1, carrot: 1 },hunger: 21, happy: 12, exp: 33, shopPrice: 8 },
			{ id: 'honey_pancake',name: 'Bánh Kếp Mật Ong',      icon: '🥞', req: { flour: 1, egg: 1, honey: 1 },      hunger: 27, happy: 18, exp: 42, shopPrice: 9 },
			{ id: 'spaghetti',    name: 'Mì Ý Sốt Cà Chua',      icon: '🍝', req: { flour: 1, tomato: 1, cheese: 1 },  hunger: 30, happy: 15, exp: 48, shopPrice: 11 },
			{ id: 'apple_pie',    name: 'Bánh Táo Nướng Quế',    icon: '🥧', req: { apple: 1, flour: 1, sugar: 1 },    hunger: 30, happy: 21, exp: 45, shopPrice: 10 },
			{ id: 'snow_sundae',  name: 'Kem Tuyết Giáng Sinh',  icon: '🍨', req: { cream: 1, choco: 1, strawberry: 1 },hunger: 24, happy: 30, exp: 51, shopPrice: 12 }
			];

			const OUTFITS = [
			{ id: 'none',          name: 'Mặc định tự nhiên', icon: '🐶', type: 'none',     color: '#ffffff', accent: '#111111', price: 0 },
			{ id: 'suit_navy',     name: 'Bộ Vest Xanh Đen',  icon: '🤵', type: 'suit',     color: '#1e293b', accent: '#f59e0b', price: 12 },
			{ id: 'suit_crimson',  name: 'Vest Đỏ Noel',      icon: '🎩', type: 'suit',     color: '#991b1b', accent: '#fde047', price: 14 },
			{ id: 'dress_pink',    name: 'Đầm Công Chúa Hồng', icon: '👗', type: 'dress',    color: '#f472b6', accent: '#fef08a', price: 12 },
			{ id: 'dress_emerald', name: 'Đầm Xanh Ngọc Lục', icon: '💃', type: 'dress',    color: '#10b981', accent: '#fef3c7', price: 13 },
			{ id: 'ao_dai_red',    name: 'Áo Dài Đỏ Gấm',     icon: '🏮', type: 'aodai',    color: '#dc2626', accent: '#facc15', price: 15 },
			{ id: 'ao_dai_sky',    name: 'Áo Dài Xanh Thiên', icon: '🦋', type: 'aodai',    color: '#0284c7', accent: '#f8fafc', price: 15 },
			{ id: 'tee_star',      name: 'Áo Thun Sao Vàng',  icon: '👕', type: 'tee',      color: '#38bdf8', accent: '#fde047', price: 7 },
			{ id: 'tee_nasa',      name: 'Áo Thun NASA',      icon: '🛸', type: 'nasa_tee', color: '#f8fafc', accent: '#2563eb', price: 10 },
			{ id: 'pants_tay',     name: 'Quần Tây Lịch Lãm', icon: '👖', type: 'pants_tay',color: '#1e1b4b', accent: '#475569', price: 8 },
			{ id: 'pants_jean',    name: 'Quần Jean Xanh',    icon: '👖', type: 'pants_jean',color:'#2563eb', accent: '#93c5fd', price: 8 },
			{ id: 'pants_wide',    name: 'Quần Ống Rộng Kem', icon: '🩳', type: 'pants_wide',color:'#fef3c7', accent: '#d97706', price: 9 },
			{ id: 'nasa_astronaut',name: 'Đồ Phi Hành Gia NASA',icon:'👨‍🚀', type: 'nasa_full',color:'#f8fafc', accent: '#ea580c', price: 25 }
			];

			const ACCESSORIES = [
			{ id: 'none',         name: 'Không phụ kiện',    icon: '✨', cat: 'none',    price: 0 },
			{ id: 'non_la',       name: 'Nón Lá Việt Nam',   icon: '👒', cat: 'hat',     price: 8 },
			{ id: 'santa_hat',    name: 'Nón Ông Già Noel',  icon: '🎅', cat: 'hat',     price: 7 },
			{ id: 'beret_purple', name: 'Nón Beret Tím',     icon: '🟣', cat: 'hat',     price: 8 },
			{ id: 'bow_red',      name: 'Nơ Đỏ Xinh Xắn',    icon: '🎀', cat: 'bow',     price: 6 },
			{ id: 'bow_gold',     name: 'Nơ Vàng Lấp Lánh',  icon: '🎗️', cat: 'bow',     price: 7 },
			{ id: 'tie_royal',    name: 'Cà Vạt Xanh Đỏ',    icon: '👔', cat: 'tie',     price: 7 },
			{ id: 'necklace_gem', name: 'Vòng Cổ Pha Lê',    icon: '💎', cat: 'jewelry', price: 12 },
			{ id: 'camera_retro', name: 'Máy Ảnh Chụp Hình', icon: '📷', cat: 'toy',     price: 11 },
			{ id: 'rubik_cube',   name: 'Khối Rubik 3x3',    icon: '🧊', cat: 'toy',     price: 9 },
			{ id: 'toy_rocket',   name: 'Tên Lửa Đồ Chơi',   icon: '🚀', cat: 'toy',     price: 14 }
			];

			const MAKEUP_COLORS = [
			{ id: 'none',         name: 'Mặt mộc tự nhiên',  hex: null,        lip: null,        group: 'Tự nhiên', price: 0 },
			{ id: 'red_light',    name: 'Đỏ Hồng Đào (Sáng)',hex: '#fda4af',   lip: '#fb7185',   group: 'Đỏ • Ấm',  price: 4 },
			{ id: 'red_classic',  name: 'Đỏ Cherry (Vừa)',   hex: '#f43f5e',   lip: '#e11d48',   group: 'Đỏ • Ấm',  price: 5 },
			{ id: 'red_wine',     name: 'Đỏ Rượu Vang (Tối)',hex: '#be123c',   lip: '#881337',   group: 'Đỏ • Đậm', price: 6 },
			{ id: 'yellow_sun',   name: 'Vàng Nắng (Sáng)',  hex: '#fef08a',   lip: '#eab308',   group: 'Vàng • Ấm',price: 4 },
			{ id: 'yellow_amber', name: 'Vàng Hổ Phách (Đậm)',hex:'#fbbf24',   lip: '#d97706',   group: 'Vàng • Ấm',price: 5 },
			{ id: 'blue_ice',     name: 'Xanh Băng (Lạnh Sáng)',hex:'#bae6fd',  lip: '#38bdf8',   group: 'Xanh • Lạnh',price:5 },
			{ id: 'blue_ocean',   name: 'Xanh Đại Dương',    hex: '#60a5fa',   lip: '#1d4ed8',   group: 'Xanh • Lạnh',price:6 },
			{ id: 'blue_midnight',name: 'Xanh Đêm (Tối Lạnh)',hex:'#3b82f6',   lip: '#1e3a8a',   group: 'Xanh • Lạnh',price:6 },
			{ id: 'purple_lilac', name: 'Tím Tử Đinh Hương', hex: '#e9d5ff',   lip: '#c084fc',   group: 'Tím • Lạnh',price: 5 },
			{ id: 'purple_royal', name: 'Tím Hoàng Gia (Đậm)',hex:'#a855f7',   lip: '#6b21a8',   group: 'Tím • Lạnh',price: 6 }
			];

			const TOTAL_SCENES = 8;

			const state = {
			currentUser: null,
			scene: 0,
			age: 1,
			maxAge: 101,
			exp: 10,
			expToNext: 100,
			hunger: 80,
			energy: 85,
			happiness: 90,
			cleanliness: 92,
			muddy: false,
			coins: 65,
			day: 1,
			gameMinutes: 8 * 60,
			fastTime: false,
			isSleeping: false,
			bathAnimTimer: 0,
			leftDrawerOpen: true,

			equippedOutfit: 'none',
			equippedAccessory: 'none',
			equippedMakeup: 'none',
			ownedOutfits: ['none', 'suit_navy', 'dress_pink', 'non_la', 'bow_red', 'rubik_cube'],
			ownedAccessories: ['none', 'non_la', 'bow_red', 'rubik_cube'],
			ownedMakeup: ['none', 'red_light', 'red_classic', 'blue_ice', 'purple_lilac'],

			// Santa rocket booster parts for Moon return
			boosterParts: 0,

			// Bedroom messy toys in a toy box
			messyToys: [
			{ icon: '🧊', xRatio: 0.56, yOff: -8 },
			{ icon: '🚀', xRatio: 0.61, yOff: -12 },
			{ icon: '📷', xRatio: 0.65, yOff: -6 }
			],
			toyBoxFull: false,

			snowmanStage: 1,
			bellCooldown: 0,
			giftCooldown: 0,
			hungryCryCooldown: 0,
			sledRideTimer: 0,
			rocketLaunching: false,

			snoopy: {
			x: window.innerWidth * 0.42,
			y: 0,
			vy: 0,
			dir: 1,
			isMoving: false,
			walkFrame: 0,
			targetX: null,
			cookAnimTimer: 0,
			farmAnimTimer: 0,
			playAnimTimer: 0,
			cryAnimTimer: 0,
			bonkAnimTimer: 0,
			heartParticles: []
			},

			fridge: {
			flour: 3, sugar: 3, egg: 3, milk: 3, cheese: 2, meat: 2, salmon: 1, choco: 2,
			cream: 2, honey: 2, strawberry: 2, carrot: 2, tomato: 2, apple: 1, pumpkin: 1, cabbage: 1
			},

			cookedTray: [
			{ uid: 101, recipeId: 'gingerbread' },
			{ uid: 102, recipeId: 'straw_cake' }
			],

			seeds: {
			seed_strawberry: 2, seed_carrot: 2, seed_tomato: 2,
			seed_apple: 1, seed_pumpkin: 1, seed_cabbage: 1
			},
			selectedSeed: 'seed_strawberry',

			plots: Array.from({ length: 6 }, (_, i) => ({
			id: i,
			crop: i === 0 ? 'strawberry' : (i === 1 ? 'carrot' : null),
			progress: i === 0 ? 100 : (i === 1 ? 60 : 0),
			watered: i === 1
			})),

			mgLevels: { xo: 1, puzzle: 1, bounce: 1, snowball: 1, catch: 1, memory: 1 },

			quests: [
			{ id: 'q_feed',    title: 'Đút Snoopy ăn hết 2 đĩa tại Bàn ăn', current: 0, target: 2, rewardCoins: 5, rewardExp: 40, claimed: false },
			{ id: 'q_cook',    title: 'Nấu 2 món ăn ngon trong Nhà bếp',     current: 0, target: 2, rewardCoins: 5, rewardExp: 45, claimed: false },
			{ id: 'q_harvest', title: 'Thu hoạch 2 lần nông sản ở Khu vườn', current: 0, target: 2, rewardCoins: 5, rewardExp: 40, claimed: false },
			{ id: 'q_outdoor', title: 'Chơi 3 hoạt động ngoài trời',         current: 0, target: 3, rewardCoins: 5, rewardExp: 35, claimed: false },
			{ id: 'q_play',    title: 'Thắng 2 trò chơi trong Khu vui chơi', current: 0, target: 2, rewardCoins: 6, rewardExp: 50, claimed: false },
			{ id: 'q_space',   title: 'Bay tên lửa Artemis II lên Mặt Trăng',current: 0, target: 1, rewardCoins: 8, rewardExp: 55, claimed: false }
			]
			};

			/**
			* ============================================================================
			* TÀI KHOẢN NGƯỜI DÙNG (ĐĂNG KÝ / ĐĂNG NHẬP / LƯU TIẾN TRÌNH) & XOAY NGANG
			* ============================================================================
			*/
			const ACCOUNTS_STORAGE_KEY = 'snoopy_artemis_accounts_v1';

			function getAccountsDB() {
			try {
			return JSON.parse(localStorage.getItem(ACCOUNTS_STORAGE_KEY) || '{}');
			} catch (e) {
			return {};
			}
			}

			function setAccountsDB(db) {
			try {
			localStorage.setItem(ACCOUNTS_STORAGE_KEY, JSON.stringify(db));
			} catch (e) {}
			}

			function serializeGameState() {
			return {
			scene: state.scene,
			age: state.age,
			exp: state.exp,
			expToNext: state.expToNext,
			hunger: state.hunger,
			energy: state.energy,
			happiness: state.happiness,
			cleanliness: state.cleanliness,
			muddy: state.muddy,
			coins: state.coins,
			day: state.day,
			gameMinutes: state.gameMinutes,
			equippedOutfit: state.equippedOutfit,
			equippedAccessory: state.equippedAccessory,
			equippedMakeup: state.equippedMakeup,
			ownedOutfits: state.ownedOutfits,
			ownedAccessories: state.ownedAccessories,
			ownedMakeup: state.ownedMakeup,
			boosterParts: state.boosterParts,
			messyToys: state.messyToys,
			toyBoxFull: state.toyBoxFull,
			snowmanStage: state.snowmanStage,
			fridge: state.fridge,
			cookedTray: state.cookedTray,
			seeds: state.seeds,
			selectedSeed: state.selectedSeed,
			plots: state.plots,
			mgLevels: state.mgLevels,
			quests: state.quests
			};
			}

			function applySavedGameState(saved) {
			if (!saved) return;
			Object.assign(state, {
			scene: saved.scene ?? 0,
			age: saved.age ?? 1,
			exp: saved.exp ?? 10,
			expToNext: saved.expToNext ?? 100,
			hunger: saved.hunger ?? 80,
			energy: saved.energy ?? 85,
			happiness: saved.happiness ?? 90,
			cleanliness: saved.cleanliness ?? 92,
			muddy: Boolean(saved.muddy),
			coins: saved.coins ?? 65,
			day: saved.day ?? 1,
			gameMinutes: saved.gameMinutes ?? 480,
			equippedOutfit: saved.equippedOutfit || 'none',
			equippedAccessory: saved.equippedAccessory || 'none',
			equippedMakeup: saved.equippedMakeup || 'none',
			ownedOutfits: saved.ownedOutfits || state.ownedOutfits,
			ownedAccessories: saved.ownedAccessories || state.ownedAccessories,
			ownedMakeup: saved.ownedMakeup || state.ownedMakeup,
			boosterParts: saved.boosterParts ?? 0,
			messyToys: Array.isArray(saved.messyToys) ? saved.messyToys : [],
			toyBoxFull: Boolean(saved.toyBoxFull),
			snowmanStage: saved.snowmanStage ?? 1,
			fridge: saved.fridge || state.fridge,
			cookedTray: saved.cookedTray || state.cookedTray,
			seeds: saved.seeds || state.seeds,
			selectedSeed: saved.selectedSeed || 'seed_strawberry',
			plots: saved.plots || state.plots,
			mgLevels: saved.mgLevels || state.mgLevels,
			quests: saved.quests || state.quests
			});
			switchScene(state.scene);
			updateHUD();
			updateQuestBadge();
			}

			function saveAccountProgress(showNotice = false) {
			if (!state.currentUser) {
			if (showNotice) showToast('⚠️ Hãy đăng nhập tài khoản trước để lưu hành trình!');
			return;
			}
			const db = getAccountsDB();
			if (db[state.currentUser]) {
			db[state.currentUser].save = serializeGameState();
			db[state.currentUser].updatedAt = new Date().toLocaleString('vi-VN');
			setAccountsDB(db);
			if (showNotice) showToast(`💾 Đã lưu tiến trình tài khoản "${state.currentUser}"!`);
			renderAccountModalInfo();
			}
			}

			function openAccountModal() {
			renderAccountModalInfo();
			openModal('accountModal');
			}

			function renderAccountModalInfo() {
			const label = document.getElementById('accountCurrentUserLabel');
			const listEl = document.getElementById('accountSavedList');
			if (state.currentUser) {
			label.textContent = `${state.currentUser} (Đang lưu tự động)`;
			document.getElementById('accountBadgeName').textContent = state.currentUser;
			} else {
			label.textContent = 'Chưa đăng nhập (Khách)';
			document.getElementById('accountBadgeName').textContent = 'Khách';
			}
			const db = getAccountsDB();
			const names = Object.keys(db);
			listEl.innerHTML = names.length
			? `Tài khoản đã lưu trên máy: <b class="text-cyan-300">${names.join(', ')}</b>`
			: 'Chưa có tài khoản nào — Nhập tên & mật khẩu rồi bấm "Tạo tài khoản mới".';
			}

			function handleAccountAuth(mode) {
			const userEl = document.getElementById('accUsernameInput');
			const passEl = document.getElementById('accPasswordInput');
			const username = (userEl.value || '').trim();
			const password = (passEl.value || '').trim();

			if (!username || !password) {
			showToast('⚠️ Vui lòng nhập đầy đủ Tên tài khoản và Mật khẩu!');
			return;
			}

			const db = getAccountsDB();

			if (mode === 'register') {
			if (db[username]) {
			showToast('❌ Tên tài khoản này đã tồn tại! Hãy bấm Đăng nhập.');
			return;
			}
			db[username] = {
			password: password,
			save: serializeGameState(),
			updatedAt: new Date().toLocaleString('vi-VN')
			};
			setAccountsDB(db);
			state.currentUser = username;
			audio.playSfx('win');
			renderAccountModalInfo();
			showToast(`🎉 Tạo tài khoản "${username}" thành công! Đã tự động chuyển ngang & lưu.`);
			requestLandscapeLock();
			} else {
			if (!db[username]) {
			showToast('❌ Không tìm thấy tài khoản này! Hãy tạo tài khoản mới.');
			return;
			}
			if (db[username].password !== password) {
			showToast('❌ Sai mật khẩu rồi! Kiểm tra lại nhé.');
			return;
			}
			state.currentUser = username;
			applySavedGameState(db[username].save);
			audio.playSfx('win');
			renderAccountModalInfo();
			showToast(`🔑 Chào mừng "${username}" quay trở lại! Đã tải dữ liệu đã lưu.`);
			requestLandscapeLock();
			}
			}

			function requestLandscapeLock() {
			try {
			if (document.documentElement.requestFullscreen && !document.fullscreenElement) {
			document.documentElement.requestFullscreen().catch(() => {});
			}
			if (screen.orientation && screen.orientation.lock) {
			screen.orientation.lock('landscape').catch(() => {});
			}
			} catch (e) {}
			}

			/**
			* ============================================================================
			* 3. THANH CÔNG CỤ BÊN TRÁI & HÀNH ĐỘNG KHU VỰC (8 CẢNH)
			* ============================================================================
			*/
			window.toggleLeftDrawer = function toggleLeftDrawer() {
			state.leftDrawerOpen = !state.leftDrawerOpen;
			const drawer = document.getElementById('leftToolbarDrawer');
			const triSvg = document.getElementById('drawerTriangleSvg');
			if (state.leftDrawerOpen) {
			drawer.classList.remove('drawer-closed');
			triSvg.classList.add('rotate-180');
			} else {
			drawer.classList.add('drawer-closed');
			triSvg.classList.remove('rotate-180');
			}
			};

			const SCENE_META = [
			{ name: 'Ngoài trời',       icon: '🎆', label: 'Bắn pháo hoa' },
			{ name: 'Phòng ngủ',        icon: '💤', label: 'Lên giường ngủ' },
			{ name: 'Nhà bếp',          icon: '🍳', label: 'Tủ lạnh & Bếp' },
			{ name: 'Khu vườn',         icon: '🌱', label: 'Trồng & Tưới cây' },
			{ name: 'Siêu thị',         icon: '🛒', label: 'Mở Kệ Hàng' },
			{ name: 'Phòng thay đồ',    icon: '👗', label: 'Thay đồ & Son' },
			{ name: 'Bệ phóng Artemis', icon: '🚀', label: 'Phóng tên lửa!' },
			{ name: 'Mặt Trăng',        icon: '🌍', label: 'Bay về Trái Đất' }
			];

			function updateContextAreaButton() {
			const meta = SCENE_META[state.scene] || SCENE_META[0];
			document.getElementById('currentSceneBadge').textContent = meta.name;
			document.getElementById('ctxAreaIcon').textContent = state.isSleeping ? '☀️' : meta.icon;
			document.getElementById('ctxAreaLabel').textContent = state.isSleeping ? 'Đánh thức dậy' : meta.label;
			}

			window.triggerContextAreaAction = function triggerContextAreaAction() {
			if (state.isSleeping) {
			wakeUpSnoopy();
			return;
			}
			if (state.scene === 0) launchFirework(state.snoopy.x, getGroundY());
			else if (state.scene === 1) startSleeping();
			else if (state.scene === 2) openKitchenModal();
			else if (state.scene === 3) openGardenModal();
			else if (state.scene === 4) openShopModal();
			else if (state.scene === 5) openWardrobeModal();
			else if (state.scene === 6) launchArtemisToMoon();
			else if (state.scene === 7) returnFromMoonToEarth();
			};

			window.openDailyGift = function openDailyGift() {
			if (state.giftCooldown > 0) {
			showToast(`⏳ Hộp quà tiếp theo sẽ sẵn sàng sau ${state.giftCooldown}s!`);
			return;
			}
			state.giftCooldown = 45;
			document.getElementById('giftReadyDot').classList.add('hidden');
			const bonusCoins = 5 + Math.floor(Math.random() * 6);
			const bonusRec = RECIPES[Math.floor(Math.random() * RECIPES.length)];
			state.coins += bonusCoins;
			state.cookedTray.push({ uid: Date.now() + Math.random(), recipeId: bonusRec.id });
			audio.playSfx('win');
			addExp(25);
			showToast(`🎁 Mở quà Giáng sinh: +${bonusCoins} Nola & 1 ${bonusRec.name}!`);
			updateHUD();
			};

			/**
			* ============================================================================
			* 4. CANVAS, BẦU TRỜI, SAO BĂNG ĐÁP XUỐNG SÂN & TÊN LỬA ARTEMIS II LÊN MẶT TRĂNG
			* ============================================================================
			*/
			const canvas = document.getElementById('gameCanvas');
			const ctx = canvas.getContext('2d');
			let W = window.innerWidth;
			let H = window.innerHeight;

			function resizeCanvas() {
			W = window.innerWidth;
			H = window.innerHeight;
			canvas.width = W;
			canvas.height = H;
			if (state.snoopy.x > W - 50) state.snoopy.x = W * 0.5;
			}
			window.addEventListener('resize', resizeCanvas);
			resizeCanvas();

			function getGroundY() {
			return H - Math.max(52, Math.min(78, H * 0.095));
			}

			const snowflakes = Array.from({ length: 95 }, () => ({
			x: Math.random() * W,
			y: Math.random() * H,
			r: 1.5 + Math.random() * 2.8,
			vy: 0.7 + Math.random() * 1.3,
			vx: (Math.random() - 0.5) * 0.6,
			phase: Math.random() * Math.PI * 2
			}));

			const stars = Array.from({ length: 130 }, () => ({
			x: Math.random(),
			y: Math.random() * 0.85,
			r: 0.8 + Math.random() * 1.8,
			twinkle: Math.random() * Math.PI * 2
			}));

			const milkyWayStars = Array.from({ length: 95 }, () => {
			const t = Math.random();
			return {
			nx: t,
			ny: Math.max(0.02, Math.min(0.8, 0.72 - t * 0.65 + (Math.random() - 0.5) * 0.18)),
			r: 0.7 + Math.random() * 1.5,
			alpha: 0.35 + Math.random() * 0.55,
			hue: ['#e0f2fe', '#f3e8ff', '#fce7f3', '#fef9c3'][Math.floor(Math.random() * 4)]
			};
			});

			const clouds = Array.from({ length: 6 }, (_, i) => ({
			x: (W / 5) * i,
			y: 72 + (i % 3) * 36,
			scale: 0.75 + (i % 3) * 0.25,
			speed: 0.22 + (i % 2) * 0.14
			}));

			let shootingStars = [];
			let santaSleigh = { x: -240, y: 115, speed: 1.35 };
			let fireworks = [];
			let outdoorSnowballs = [];

			let fallenStar = null;
			let fallenStarSpawnTimer = 14;

			function spawnFallenStarOutdoors() {
			if (fallenStar) return;
			const groundY = getGroundY();
			const targetX = W * (0.22 + Math.random() * 0.56);
			shootingStars.push({
			x: targetX + 120,
			y: 40,
			vx: -5.5,
			vy: 4.8,
			life: 1.0
			});
			fallenStar = {
			x: targetX,
			y: groundY - 18,
			state: 'landed',
			vy: 0,
			bobPhase: 0
			};
			if (state.scene === 0) {
			showToast('⭐ Một ngôi sao băng cười tươi vừa đáp xuống sân ngoài trời!');
			}
			}

			function triggerFallenStarLaunch() {
			if (!fallenStar || fallenStar.state === 'launching') return;
			fallenStar.state = 'launching';
			fallenStar.vy = -13.5;
			audio.playSfx('firework');
			const reward = 5;
			state.coins += reward;
			state.happiness = Math.min(100, state.happiness + 10);
			addExp(20);
			showToast(`🌟 Ngôi sao bay vút lên trời & nở pháo hoa! +${reward} Nola (N)!`);
			updateHUD();
			}

			function drawFallenStar(ctx) {
			if (!fallenStar) return;
			const fs = fallenStar;
			fs.bobPhase += 0.08;

			if (fs.state === 'launching') {
			fs.y += fs.vy;
			fs.vy *= 0.98;
			if (Math.random() < 0.7) {
      fireworks.push({
        x: fs.x + (Math.random() - 0.5) * 10,
        y: fs.y + 16,
        vx: (Math.random() - 0.5) * 2,
        vy: 1 + Math.random() * 2,
        color: '#fde047',
        alpha: 0.9,
        spark: true
      });
    }
    if (fs.y < H * 0.24) {
      launchFirework(fs.x, getGroundY());
      launchFirework(fs.x - 55, getGroundY());
      launchFirework(fs.x + 55, getGroundY());
      fallenStar = null;
      return;
    }
  }

  ctx.save();
  const hoverY = fs.state === 'landed' ? fs.y + Math.sin(fs.bobPhase) * 4 : fs.y;
  ctx.translate(fs.x, hoverY);

  ctx.fillStyle = 'rgba(253, 224, 71, 0.25)';
  ctx.beginPath();
  ctx.arc(0, 0, 32, 0, Math.PI * 2);
  ctx.fill();

  ctx.fillStyle = '#fde047';
  ctx.strokeStyle = '#b45309';
  ctx.lineWidth = 2.5;
  ctx.beginPath();
  for (let i = 0; i < 10; i++) {
    const r = i % 2 === 0 ? 24 : 11;
    const a = (i * Math.PI) / 5 - Math.PI / 2;
    if (i === 0) ctx.moveTo(Math.cos(a) * r, Math.sin(a) * r);
    else ctx.lineTo(Math.cos(a) * r, Math.sin(a) * r);
  }
  ctx.closePath();
  ctx.fill();
  ctx.stroke();

  ctx.fillStyle = '#1e1b4b';
  ctx.beginPath();
  ctx.arc(-6, -2, 2.8, 0, Math.PI * 2);
  ctx.arc(6, -2, 2.8, 0, Math.PI * 2);
  ctx.fill();
  ctx.fillStyle = '#ffffff';
  ctx.beginPath();
  ctx.arc(-7, -3, 1.0, 0, Math.PI * 2);
  ctx.arc(5, -3, 1.0, 0, Math.PI * 2);
  ctx.fill();

  ctx.strokeStyle = '#1e1b4b';
  ctx.lineWidth = 2.2;
  ctx.lineCap = 'round';
  ctx.beginPath();
  ctx.arc(0, 2, 6.5, 0.15 * Math.PI, 0.85 * Math.PI);
  ctx.stroke();

  ctx.restore();
}

let rocketAnim = { active: false, yOffset: 0, vy: 0 };

function launchArtemisToMoon() {
  if (rocketAnim.active || state.rocketLaunching) return;
  state.rocketLaunching = true;
  rocketAnim = { active: true, yOffset: 0, vy: 1.2 };
  audio.playSfx('rocket');
  showToast('🚀 Khai hỏa tên lửa Artemis II hướng thẳng tới Mặt Trăng!');

  const overlay = document.getElementById('spaceFadeOverlay');
  const iconEl = document.getElementById('spaceFadeIcon');
  const textEl = document.getElementById('spaceFadeText');

  setTimeout(() => {
    iconEl.textContent = '🚀';
    textEl.textContent = 'Tên lửa Artemis II đang lao vút qua tầng khí quyển...';
    overlay.style.opacity = '1';
  }, 850);

  setTimeout(() => {
    iconEl.textContent = '🌕';
    textEl.textContent = 'Đã hạ cánh an toàn lên bề mặt Mặt Trăng! Nhìn kìa, Trái Đất xanh biếc!';
  }, 1550);

  setTimeout(() => {
    rocketAnim.active = false;
    rocketAnim.yOffset = 0;
    state.rocketLaunching = false;
    switchScene(7);
    progressQuest('q_space', 1);
    addExp(30);
    overlay.style.opacity = '0';
  }, 2300);
}

function returnFromMoonToEarth() {
  if (state.boosterParts < 1) {
    showToast('🎅 Cần lắp tầng đẩy Booster do Ông già Noel bán trên Mặt Trăng để bay về Trái Đất!');
    return;
  }
  const overlay = document.getElementById('spaceFadeOverlay');
  const iconEl = document.getElementById('spaceFadeIcon');
  const textEl = document.getElementById('spaceFadeText');
  iconEl.textContent = '🌍';
  textEl.textContent = 'Tầng đẩy Booster khai hỏa! Đang bay trở về Trái Đất Giáng Sinh...';
  overlay.style.opacity = '1';
  audio.playSfx('rocket');

  setTimeout(() => {
    state.boosterParts = Math.max(0, state.boosterParts - 1);
    switchScene(0);
    overlay.style.opacity = '0';
    showToast('🎄 Snoopy đã trở về sân Giáng Sinh an toàn nhờ tầng đẩy Booster!');
  }, 950);
}

function launchFirework(originX, groundY) {
  audio.playSfx('firework');
  const colors = ['#ef4444', '#facc15', '#38bdf8', '#4ade80', '#f472b6', '#c084fc'];
  const burstCount = 3;
  for (let b = 0; b < burstCount; b++) {
    const cx = Math.max(80, Math.min(W - 80, originX + (b - 1) * 115 + (Math.random() - 0.5) * 40));
    const cy = Math.max(75, Math.min(groundY - 140, groundY * 0.26 + Math.random() * 85));
    const col = colors[Math.floor(Math.random() * colors.length)];
    for (let i = 0; i < 28; i++) {
      const ang = (Math.PI * 2 * i) / 28 + Math.random() * 0.15;
      const spd = 2.2 + Math.random() * 4.2;
      fireworks.push({
        x: cx,
        y: cy,
        vx: Math.cos(ang) * spd,
        vy: Math.sin(ang) * spd,
        color: col,
        alpha: 1,
        spark: false
      });
    }
  }
  state.happiness = Math.min(100, state.happiness + 8);
  state.snoopy.playAnimTimer = 45;
  addExp(12);
  progressQuest('q_outdoor', 1);
  updateHUD();
}

function updateAndDrawFireworks() {
  for (let i = fireworks.length - 1; i >= 0; i--) {
    const p = fireworks[i];
    p.x += p.vx;
    p.y += p.vy;
    p.vy += 0.07;
    p.alpha -= 0.018;
    if (p.alpha <= 0) {
			fireworks.splice(i, 1);
			} else {
			ctx.save();
			ctx.globalAlpha = Math.max(0, p.alpha);
			ctx.fillStyle = p.color;
			ctx.beginPath();
			ctx.arc(p.x, p.y, p.spark ? 2.5 : 3.6, 0, Math.PI * 2);
			ctx.fill();
			ctx.restore();
			}
			}
			}

			/**
			* ============================================================================
			* 5. SNOOPY + WOODSTOCK + TRANG PHỤC + TRANG ĐIỂM + BÙN DƠ + BỒN TẮM BỌT
			* ============================================================================
			*/
			function drawWoodstock(ctx, x, y, hop = 0) {
			ctx.save();
			ctx.translate(x, y - hop);
			ctx.strokeStyle = '#0d0d0d';
			ctx.fillStyle = '#fde047';
			ctx.lineWidth = 2.6;
			ctx.lineCap = 'round';
			ctx.lineJoin = 'round';

			ctx.beginPath();
			ctx.moveTo(-6, 4);
			ctx.lineTo(-16, -1);
			ctx.lineTo(-13, 6);
			ctx.lineTo(-17, 9.5);
			ctx.lineTo(-5, 8);
			ctx.closePath();
			ctx.fill();
			ctx.stroke();

			ctx.beginPath();
			ctx.ellipse(-2, 4, 4.8, 6.2, -0.2, 0, Math.PI * 2);
			ctx.fill();
			ctx.stroke();

			ctx.beginPath();
			ctx.moveTo(-2, -2);
			ctx.bezierCurveTo(-5.5, -10.5, 4, -12.5, 7, -8);
			ctx.bezierCurveTo(13.5, -9.5, 15.5, -4, 9, -2);
			ctx.bezierCurveTo(5, -1, 1, 0, -2, -2);
			ctx.closePath();
			ctx.fill();
			ctx.stroke();

			ctx.beginPath();
			ctx.moveTo(-1, -10); ctx.lineTo(-4.5, -18.5);
			ctx.moveTo(1.5, -10.5); ctx.lineTo(0.5, -20);
			ctx.moveTo(4, -10); ctx.lineTo(6.5, -17.5);
			ctx.stroke();

			ctx.fillStyle = '#0d0d0d';
			ctx.beginPath();
			ctx.arc(3, -7, 1.5, 0, Math.PI * 2);
			ctx.fill();

			ctx.beginPath();
			ctx.arc(8, -5, 2.6, 0.2, Math.PI - 0.2);
			ctx.stroke();

			ctx.restore();
			}

			function drawOutfitOverlay(ctx, outfitId) {
			const outfit = OUTFITS.find(o => o.id === outfitId);
			if (!outfit || outfit.type === 'none') return;

			ctx.save();
			ctx.strokeStyle = '#0d0d0d';
			ctx.lineWidth = 2.8;

			if (outfit.type === 'suit') {
			ctx.fillStyle = outfit.color;
			ctx.beginPath();
			ctx.moveTo(-5, -52);
			ctx.lineTo(12, -52);
			ctx.lineTo(14, -12);
			ctx.lineTo(-8, -12);
			ctx.closePath();
			ctx.fill();
			ctx.stroke();
			ctx.fillStyle = outfit.accent;
			ctx.beginPath();
			ctx.moveTo(1, -52); ctx.lineTo(-4, -36); ctx.lineTo(4, -36);
			ctx.closePath();
			ctx.fill();
			} else if (outfit.type === 'dress') {
			ctx.fillStyle = outfit.color;
			ctx.beginPath();
			ctx.moveTo(-4, -52);
			ctx.lineTo(12, -52);
			ctx.lineTo(22, -8);
			ctx.lineTo(-16, -8);
			ctx.closePath();
			ctx.fill();
			ctx.stroke();
			ctx.fillStyle = outfit.accent;
			ctx.fillRect(-13, -14, 32, 4);
			} else if (outfit.type === 'aodai') {
			ctx.fillStyle = outfit.accent;
			ctx.fillRect(-12, -16, 26, 13);
			ctx.fillStyle = outfit.color;
			ctx.beginPath();
			ctx.moveTo(-5, -52);
			ctx.lineTo(12, -52);
			ctx.lineTo(18, -14);
			ctx.lineTo(-12, -14);
			ctx.closePath();
			ctx.fill();
			ctx.stroke();
			} else if (outfit.type === 'tee' || outfit.type === 'nasa_tee') {
			ctx.fillStyle = outfit.color;
			ctx.beginPath();
			ctx.moveTo(-5, -52);
			ctx.lineTo(12, -52);
			ctx.lineTo(13, -24);
			ctx.lineTo(-8, -24);
			ctx.closePath();
			ctx.fill();
			ctx.stroke();
			ctx.fillStyle = outfit.accent;
			ctx.beginPath();
			ctx.arc(3, -38, 4.5, 0, Math.PI * 2);
			ctx.fill();
			} else if (outfit.type === 'pants_tay' || outfit.type === 'pants_jean' || outfit.type === 'pants_wide') {
			const legW = outfit.type === 'pants_wide' ? 16 : 12;
			ctx.fillStyle = outfit.color;
			ctx.beginPath();
			ctx.roundRect(-9, -24, legW + 8, 20, 4);
			ctx.fill();
			ctx.stroke();
			ctx.strokeStyle = outfit.accent;
			ctx.lineWidth = 1.6;
			ctx.beginPath();
			ctx.moveTo(3, -23); ctx.lineTo(3, -5);
			ctx.stroke();
			} else if (outfit.type === 'nasa_full') {
			ctx.fillStyle = '#f8fafc';
			ctx.strokeStyle = '#1e293b';
			ctx.lineWidth = 3.2;
			ctx.beginPath();
			ctx.roundRect(-12, -54, 28, 50, 10);
			ctx.fill();
			ctx.stroke();
			ctx.fillStyle = '#ea580c';
			ctx.fillRect(-10, -34, 24, 5);
			ctx.fillStyle = '#2563eb';
			ctx.beginPath();
			ctx.arc(4, -42, 4, 0, Math.PI * 2);
			ctx.fill();
			}

			ctx.restore();
			}

			function drawHeadAccessoriesAndMakeup(ctx) {
			const mk = MAKEUP_COLORS.find(m => m.id === state.equippedMakeup);
			if (mk && mk.hex) {
			ctx.save();
			ctx.fillStyle = mk.hex;
			ctx.globalAlpha = 0.55;
			ctx.beginPath();
			ctx.ellipse(-18, -20, 7, 4.5, 0, 0, Math.PI * 2);
			ctx.fill();

			if (mk.lip) {
			ctx.globalAlpha = 0.85;
			ctx.fillStyle = mk.lip;
			ctx.beginPath();
			ctx.ellipse(-12, -6, 6, 3.2, -0.15, 0, Math.PI * 2);
			ctx.fill();
			}
			ctx.restore();
			}

			const acc = ACCESSORIES.find(a => a.id === state.equippedAccessory);
			if (!acc || acc.cat === 'none') return;

			ctx.save();
			ctx.strokeStyle = '#0d0d0d';
			ctx.lineWidth = 2.6;

			if (acc.id === 'non_la') {
			ctx.fillStyle = '#eab308';
			ctx.beginPath();
			ctx.moveTo(-42, -44);
			ctx.lineTo(4, -76);
			ctx.lineTo(48, -44);
			ctx.quadraticCurveTo(4, -36, -42, -44);
			ctx.closePath();
			ctx.fill();
			ctx.stroke();
			ctx.strokeStyle = '#92400e';
			ctx.lineWidth = 1.3;
			ctx.beginPath();
			ctx.moveTo(4, -76); ctx.lineTo(-16, -42);
			ctx.moveTo(4, -76); ctx.lineTo(24, -42);
			ctx.stroke();
			} else if (acc.id === 'santa_hat') {
			ctx.fillStyle = '#dc2626';
			ctx.beginPath();
			ctx.moveTo(-24, -48);
			ctx.quadraticCurveTo(4, -84, 34, -52);
			ctx.closePath();
			ctx.fill();
			ctx.stroke();
			ctx.fillStyle = '#ffffff';
			ctx.beginPath();
			ctx.roundRect(-26, -52, 60, 10, 5);
			ctx.fill();
			ctx.stroke();
			ctx.beginPath();
			ctx.arc(36, -50, 7, 0, Math.PI * 2);
			ctx.fill();
			ctx.stroke();
			} else if (acc.id === 'beret_purple') {
			ctx.fillStyle = '#9333ea';
			ctx.beginPath();
			ctx.ellipse(4, -54, 26, 11, -0.15, 0, Math.PI * 2);
			ctx.fill();
			ctx.stroke();
			} else if (acc.id === 'bow_red' || acc.id === 'bow_gold') {
			const col = acc.id === 'bow_red' ? '#ef4444' : '#facc15';
			ctx.fillStyle = col;
			ctx.beginPath();
			ctx.moveTo(2, -4);
			ctx.lineTo(-10, -11); ctx.lineTo(-10, 3);
			ctx.closePath();
			ctx.fill(); ctx.stroke();
			ctx.beginPath();
			ctx.moveTo(2, -4);
			ctx.lineTo(14, -11); ctx.lineTo(14, 3);
			ctx.closePath();
			ctx.fill(); ctx.stroke();
			ctx.beginPath();
			ctx.arc(2, -4, 4, 0, Math.PI * 2);
			ctx.fill(); ctx.stroke();
			} else if (acc.id === 'tie_royal') {
			ctx.fillStyle = '#2563eb';
			ctx.beginPath();
			ctx.moveTo(2, 2);
			ctx.lineTo(-4, 14);
			ctx.lineTo(2, 20);
			ctx.lineTo(8, 14);
			ctx.closePath();
			ctx.fill();
			ctx.stroke();
			} else if (acc.id === 'necklace_gem') {
			ctx.fillStyle = '#38bdf8';
			ctx.beginPath();
			ctx.arc(-4, 4, 5, 0, Math.PI * 2);
			ctx.fill();
			ctx.stroke();
			} else if (acc.id === 'rubik_cube') {
			ctx.fillStyle = '#ef4444';
			ctx.fillRect(-38, -2, 14, 14);
			ctx.strokeRect(-38, -2, 14, 14);
			ctx.fillStyle = '#3b82f6';
			ctx.fillRect(-38, -2, 7, 7);
			ctx.fillStyle = '#facc15';
			ctx.fillRect(-31, 5, 7, 7);
			} else if (acc.id === 'camera_retro') {
			ctx.fillStyle = '#334155';
			ctx.beginPath();
			ctx.roundRect(-36, -4, 16, 12, 3);
			ctx.fill();
			ctx.stroke();
			ctx.fillStyle = '#93c5fd';
			ctx.beginPath();
			ctx.arc(-28, 2, 4, 0, Math.PI * 2);
			ctx.fill();
			} else if (acc.id === 'toy_rocket') {
			ctx.fillStyle = '#f8fafc';
			ctx.beginPath();
			ctx.moveTo(-28, -14); ctx.lineTo(-20, 4); ctx.lineTo(-36, 4);
			ctx.closePath();
			ctx.fill(); ctx.stroke();
			ctx.fillStyle = '#ef4444';
			ctx.beginPath();
			ctx.arc(-28, -10, 4, 0, Math.PI * 2);
			ctx.fill();
			}

			ctx.restore();
			}

			function drawMudSmudges(ctx) {
			if (!state.muddy && state.cleanliness >= 40) return;
			ctx.save();
			ctx.fillStyle = 'rgba(113, 63, 18, 0.58)';
			ctx.beginPath();
			ctx.ellipse(-6, -12, 7, 4.5, 0.3, 0, Math.PI * 2);
			ctx.ellipse(6, -18, 6, 3.8, -0.4, 0, Math.PI * 2);
			ctx.ellipse(-2, -3, 8, 3.5, 0, 0, Math.PI * 2);
			ctx.fill();
			ctx.restore();
			}

			function drawSnoopy(ctx, x, groundY, s) {
			ctx.save();
			ctx.translate(x, groundY - s.y);

			if (state.isSleeping) {
			drawSnoopySleeping(ctx);
			ctx.restore();
			return;
			}

			const baseScale = Math.min(1.18, 0.92 + (state.age / 101) * 0.24);
			ctx.scale(-s.dir * baseScale, baseScale);

			const breath = Math.sin(Date.now() * 0.004) * 1.4;
			const playHop = s.playAnimTimer > 0 ? Math.abs(Math.sin(Date.now() * 0.018)) * 12 : 0;
			const bonkTilt = s.bonkAnimTimer > 0 ? Math.sin(Date.now() * 0.05) * 0.22 : 0;
			const cryWobble = s.cryAnimTimer > 0 ? Math.sin(Date.now() * 0.04) * 0.07 : 0;
			const walkBob = s.isMoving ? Math.abs(Math.sin(s.walkFrame * 1.8)) * 3.5 : 0;
			ctx.translate(0, -walkBob - playHop);
			ctx.rotate(bonkTilt || cryWobble);

			if (state.sledRideTimer > 0) {
			ctx.save();
			ctx.fillStyle = '#dc2626';
			ctx.strokeStyle = '#facc15';
			ctx.lineWidth = 2.6;
			ctx.beginPath();
			ctx.roundRect(-28, -14, 56, 12, 5);
			ctx.fill();
			ctx.stroke();
			ctx.beginPath();
			ctx.moveTo(-34, 2); ctx.lineTo(30, 2);
			ctx.quadraticCurveTo(38, 2, 40, -6);
			ctx.stroke();
			ctx.restore();
			ctx.translate(0, -10);
			}

			ctx.fillStyle = 'rgba(0,0,0,0.24)';
			ctx.beginPath();
			ctx.ellipse(0, walkBob + playHop + 2, 25, 5.8, 0, 0, Math.PI * 2);
			ctx.fill();

			ctx.lineCap = 'round';
			ctx.lineJoin = 'round';
			ctx.strokeStyle = '#0d0d0d';

			const tailWag = Math.sin(Date.now() * 0.012) * 0.16;
			ctx.save();
			ctx.translate(11, -28 + breath * 0.3);
			ctx.rotate(tailWag);
			ctx.fillStyle = '#ffffff';
			ctx.lineWidth = 3.6;
			ctx.beginPath();
			ctx.moveTo(0, 0);
			ctx.quadraticCurveTo(13, -2.5, 22, 3);
			ctx.quadraticCurveTo(11, 7.5, 0, 4);
			ctx.closePath();
			ctx.fill();
			ctx.stroke();
			ctx.fillStyle = '#0d0d0d';
			ctx.beginPath();
			ctx.moveTo(12, 0.5);
			ctx.quadraticCurveTo(18.5, 1.5, 22, 3);
			ctx.quadraticCurveTo(15.5, 6, 11, 4.5);
			ctx.closePath();
			ctx.fill();
			ctx.restore();

			const legSwing = s.isMoving ? Math.sin(s.walkFrame * 2.2) * 8 : 0;

			ctx.save();
			ctx.translate(-3 - legSwing, -3);
			ctx.fillStyle = '#ffffff';
			ctx.lineWidth = 3.8;
			ctx.beginPath();
			ctx.moveTo(-14, 3);
			ctx.bezierCurveTo(-18, -4.5, -5, -6.5, 7, -3);
			ctx.bezierCurveTo(12, -1, 12, 3, 7, 4);
			ctx.lineTo(-12, 4);
			ctx.closePath();
			ctx.fill();
			ctx.stroke();
			ctx.restore();

			ctx.save();
			ctx.translate(2 + legSwing, -2);
			ctx.fillStyle = '#ffffff';
			ctx.lineWidth = 4.0;
			ctx.beginPath();
			ctx.moveTo(-16, 3);
			ctx.bezierCurveTo(-20, -4.5, -5, -7.5, 9, -3);
			ctx.bezierCurveTo(14, -1, 14, 3, 9, 4);
			ctx.lineTo(-14, 4);
			ctx.closePath();
			ctx.fill();
			ctx.stroke();
			ctx.lineWidth = 2.5;
			ctx.beginPath();
			ctx.moveTo(-11, -0.5); ctx.lineTo(-11, 3.6);
			ctx.moveTo(-6, -1.2); ctx.lineTo(-6, 3.6);
			ctx.moveTo(-1, -1.0); ctx.lineTo(-1, 3.6);
			ctx.stroke();
			ctx.restore();

			ctx.fillStyle = '#ffffff';
			ctx.lineWidth = 4.2;
			ctx.beginPath();
			ctx.moveTo(-2, -54 + breath * 0.35);
			ctx.bezierCurveTo(-10.5, -42, -13.5, -20, -6, -6);
			ctx.bezierCurveTo(-1, -2, 10, -2, 13, -9);
			ctx.bezierCurveTo(17.5, -22, 12.5, -43, 4, -54 + breath * 0.35);
			ctx.closePath();
			ctx.fill();
			ctx.stroke();

			drawMudSmudges(ctx);

			ctx.fillStyle = '#0d0d0d';
			ctx.beginPath();
			ctx.ellipse(12, -26 + breath * 0.3, 3.8, 6.8, -0.15, 0, Math.PI * 2);
			ctx.fill();

			drawOutfitOverlay(ctx, state.equippedOutfit);

			ctx.fillStyle = '#0d0d0d';
			ctx.beginPath();
			ctx.roundRect(-5.5, -57.5 + breath * 0.35, 14, 5.2, 2.6);
			ctx.fill();

			ctx.save();
			ctx.translate(2, -46 + breath * 0.35);
			let armAngle = s.isMoving ? -legSwing * 0.06 : 0.05;
			if (s.cookAnimTimer > 0) armAngle = -0.9 + Math.sin(Date.now() * 0.025) * 0.4;
			if (s.farmAnimTimer > 0) armAngle = -0.7 + Math.sin(Date.now() * 0.02) * 0.5;
			if (s.playAnimTimer > 0) armAngle = -2.2 + Math.sin(Date.now() * 0.03) * 0.35;
			if (s.cryAnimTimer > 0) armAngle = -1.7 + Math.sin(Date.now() * 0.035) * 0.45;
			if (s.bonkAnimTimer > 0) armAngle = -1.2 + Math.sin(Date.now() * 0.05) * 0.5;
			ctx.rotate(armAngle);
			ctx.fillStyle = '#ffffff';
			ctx.lineWidth = 3.6;
			ctx.beginPath();
			ctx.moveTo(-2.5, 0);
			ctx.bezierCurveTo(-5.5, 9, -4.5, 18.5, 0, 20.5);
			ctx.bezierCurveTo(4.5, 20.5, 5.5, 10, 2.5, 0);
			ctx.closePath();
			ctx.fill();
			ctx.stroke();
			ctx.restore();

			// SNOOPY HEAD
			ctx.save();
			ctx.translate(0, -58 + breath * 0.45);
			ctx.scale(1.16, 1.16);

			ctx.strokeStyle = '#0d0d0d';
			ctx.lineWidth = 3.0;
			ctx.beginPath();
			ctx.moveTo(4, -56);
			ctx.quadraticCurveTo(0, -64, -4.5, -59.5);
			ctx.stroke();

			ctx.fillStyle = '#ffffff';
			ctx.lineWidth = 4.4;
			ctx.beginPath();
			ctx.moveTo(-4, -36);
			ctx.bezierCurveTo(-22.5, -38.5, -43.5, -30.5, -44.5, -14);
			ctx.bezierCurveTo(-44.5, -1, -26.5, 4.5, -6, 1);
			ctx.bezierCurveTo(17.5, -1, 35.5, -14.5, 33.5, -35.5);
			ctx.bezierCurveTo(31.5, -53.5, 12, -61.5, -2, -55.5);
			ctx.bezierCurveTo(-8.5, -52.5, -8.5, -41.5, -4, -36);
			ctx.closePath();
			ctx.fill();
			ctx.stroke();

			ctx.fillStyle = '#0d0d0d';
			ctx.beginPath();
			ctx.ellipse(-46.5, -17, 7.2, 5.8, -0.2, 0, Math.PI * 2);
			ctx.fill();
			ctx.fillStyle = '#ffffff';
			ctx.beginPath();
			ctx.arc(-48.5, -19.2, 2.2, 0, Math.PI * 2);
			ctx.fill();

			ctx.strokeStyle = '#0d0d0d';
			ctx.lineWidth = 3.8;
			if (s.bonkAnimTimer > 0) {
			// Cute squeezed "O" / dizzy cute expression when tapped on face
			ctx.beginPath();
			ctx.moveTo(-11, -33); ctx.lineTo(-4, -29);
			ctx.moveTo(-11, -29); ctx.lineTo(-4, -33);
			ctx.stroke();
			} else if (s.cryAnimTimer > 0) {
			ctx.beginPath();
			ctx.moveTo(-11, -37); ctx.lineTo(-4, -33);
			ctx.stroke();
			ctx.beginPath();
			ctx.moveTo(-7, -31); ctx.lineTo(-7, -25);
			ctx.stroke();
			ctx.fillStyle = '#38bdf8';
			ctx.beginPath();
			ctx.arc(-12, -26, 2.6, 0, Math.PI * 2);
			ctx.fill();
			} else {
			ctx.beginPath();
			ctx.moveTo(-7, -34.5);
			ctx.lineTo(-7, -26.5);
			ctx.stroke();
			}

			ctx.strokeStyle = '#0d0d0d';
			ctx.lineWidth = 3.2;
			if (s.bonkAnimTimer > 0) {
			// Cute small "o" mouth
			ctx.beginPath();
			ctx.arc(-13, -6, 3.8, 0, Math.PI * 2);
			ctx.stroke();
			} else if (s.cryAnimTimer > 0) {
			ctx.beginPath();
			ctx.moveTo(-15, -6);
			ctx.quadraticCurveTo(-8, -10, -2, -6);
			ctx.quadraticCurveTo(3, -3, 6, -8);
			ctx.stroke();
			} else {
			ctx.beginPath();
			ctx.moveTo(-14, -4);
			ctx.quadraticCurveTo(-2, -6, 3, -15);
			ctx.stroke();
			ctx.beginPath();
			ctx.moveTo(1, -16);
			ctx.lineTo(5.5, -13.5);
			ctx.stroke();
			}

			drawHeadAccessoriesAndMakeup(ctx);

			if (state.equippedOutfit === 'nasa_astronaut') {
			ctx.save();
			ctx.strokeStyle = '#38bdf8';
			ctx.fillStyle = 'rgba(186, 230, 253, 0.16)';
			ctx.lineWidth = 3.2;
			ctx.beginPath();
			ctx.ellipse(-6, -26, 46, 36, -0.1, 0, Math.PI * 2);
			ctx.fill();
			ctx.stroke();
			ctx.restore();
			}

			ctx.save();
			ctx.translate(18, -32);
			ctx.rotate(s.isMoving ? Math.sin(s.walkFrame * 2) * 0.08 : 0);
			ctx.fillStyle = '#ffffff';
			ctx.lineWidth = 4.0;
			ctx.beginPath();
			ctx.moveTo(0, 0);
			ctx.bezierCurveTo(12.5, -2, 18.5, 12, 15.5, 26.5);
			ctx.bezierCurveTo(12.5, 36.5, 1, 36.5, -3, 25);
			ctx.bezierCurveTo(-6, 15, -5, 2, 0, 0);
			ctx.closePath();
			ctx.fill();
			ctx.stroke();

			ctx.fillStyle = '#0d0d0d';
			ctx.beginPath();
			ctx.moveTo(2, 4);
			ctx.bezierCurveTo(10.5, 3, 14.5, 13, 11.5, 24.5);
			ctx.bezierCurveTo(9, 30.5, 2, 30.5, 0, 22);
			ctx.bezierCurveTo(-2, 14, -2, 6, 2, 4);
			ctx.closePath();
			ctx.fill();

			ctx.strokeStyle = '#ffffff';
			ctx.lineWidth = 1.7;
			ctx.beginPath();
			ctx.moveTo(3.5, 9); ctx.lineTo(6.5, 24);
			ctx.moveTo(7.5, 11); ctx.lineTo(10, 22);
			ctx.moveTo(1.5, 16); ctx.lineTo(4, 26);
			ctx.stroke();
			ctx.restore();

			if (s.cookAnimTimer <= 0 && state.equippedAccessory !== 'non_la') {
			drawWoodstock(ctx, 4, -62, Math.abs(Math.sin(Date.now() * 0.008)) * 2.5);
			} else if (s.cookAnimTimer > 0) {
			ctx.fillStyle = '#ffffff';
			ctx.strokeStyle = '#0d0d0d';
			ctx.lineWidth = 2.8;
			ctx.beginPath();
			ctx.arc(4, -64, 11, Math.PI, 0);
			ctx.arc(13, -61, 7, -Math.PI * 0.5, Math.PI * 0.5);
			ctx.arc(-5, -61, 7, Math.PI * 0.5, Math.PI * 1.5);
			ctx.fill();
			ctx.stroke();
			ctx.fillRect(-6, -61, 20, 7);
			ctx.strokeRect(-6, -61, 20, 7);
			}

			ctx.restore();
			ctx.restore();
			}

			function drawSnoopySleeping(ctx) {
			ctx.save();
			ctx.translate(0, -16);
			ctx.strokeStyle = '#0d0d0d';
			ctx.fillStyle = '#ffffff';
			ctx.lineWidth = 3.8;

			ctx.beginPath();
			ctx.ellipse(18, 0, 28, 14, 0, 0, Math.PI * 2);
			ctx.fill();
			ctx.stroke();

			ctx.fillStyle = '#0d0d0d';
			ctx.beginPath();
			ctx.ellipse(22, -10, 8, 4, 0, 0, Math.PI * 2);
			ctx.fill();

			ctx.fillStyle = '#ffffff';
			ctx.beginPath();
			ctx.ellipse(-20, -6, 22, 16, -0.1, 0, Math.PI * 2);
			ctx.fill();
			ctx.stroke();

			ctx.fillStyle = '#0d0d0d';
			ctx.beginPath();
			ctx.arc(-42, -5, 5.2, 0, Math.PI * 2);
			ctx.fill();

			ctx.lineWidth = 2.8;
			ctx.beginPath();
			ctx.arc(-20, -10, 5, 0.1, Math.PI - 0.1);
			ctx.stroke();

			ctx.fillStyle = '#0d0d0d';
			ctx.beginPath();
			ctx.ellipse(-6, 2, 7, 13, 0.2, 0, Math.PI * 2);
			ctx.fill();

			const t = Date.now() * 0.0025;
			ctx.fillStyle = '#fde047';
			ctx.font = 'bold 16px Quicksand';
			for (let i = 0; i < 3; i++) {
    const phase = (t + i * 0.33) % 1;
    ctx.globalAlpha = 1 - phase;
    ctx.fillText('Z', -25 - phase * 22, -26 - phase * 38);
  }
  ctx.globalAlpha = 1;
  ctx.restore();
}

/**
 * ============================================================================
 * 6. CƠ CHẾ BÀN ĂN GÓC CẬN CẢNH TRONG NHÀ BẾP & ĐÚT TỪNG MIẾNG BẰNG MUỖNG
 * ============================================================================
 */
const diningCanvas = document.getElementById('diningCanvas');
const dCtx = diningCanvas.getContext('2d');
let diningRafId = null;

const diningState = {
  activeFoodUid: null,
  activeRecipe: null,
  bites: [],
  spoon: { x: 540, y: 265, holdingBite: null, dragging: false },
  snoopyMouthOpen: false,
  snoopyChewTimer: 0,
  particles: []
};

function openDiningTableModal() {
  if (state.isSleeping) {
    showToast('💤 Snoopy đang ngủ! Hãy đánh thức Snoopy trước nhé.');
    return;
  }
  if (state.scene !== 2) switchScene(2);

  diningState.spoon = { x: 545, y: 265, holdingBite: null, dragging: false };
  diningState.snoopyMouthOpen = false;
  diningState.snoopyChewTimer = 0;
  diningState.particles = [];

  if (diningState.bites.length === 0 && state.cookedTray.length > 0) {
			serveDishToPlate(state.cookedTray[0].uid);
			} else {
			updateDiningHint();
			}

			renderDiningInventory();
			openModal('diningModal');

			if (diningRafId) cancelAnimationFrame(diningRafId);
			diningLoop();
			}

			function closeDiningTableModal() {
			if (diningRafId) {
			cancelAnimationFrame(diningRafId);
			diningRafId = null;
			}
			closeModal('diningModal');
			}

			function updateDiningHint() {
			const hint = document.getElementById('diningHintBanner');
			if (diningState.spoon.holdingBite) {
			hint.textContent = '🥄 Đưa chiếc muỗng lên miệng Snoopy đang há to nhé!';
			} else if (diningState.bites.length > 0) {
			hint.textContent = '🥄 Kéo chiếc muỗng chạm vào miếng thức ăn trên đĩa để múc!';
			} else if (state.cookedTray.length > 0) {
			hint.textContent = '👇 Chọn một món ăn bên dưới để bày lên đĩa!';
			} else {
			hint.textContent = '🍳 Hết món rồi! Hãy vào Bếp nấu thêm hoặc mua tại Siêu thị!';
			}
			}

			function renderDiningInventory() {
			const list = document.getElementById('diningInventoryList');
			if (state.cookedTray.length === 0) {
			list.innerHTML = `<span class="text-xs text-slate-400 italic px-2">Khay trống — Nấu trong Bếp hoặc mua bánh kẹo ở Siêu thị nhé!</span>`;
			return;
			}
			list.innerHTML = state.cookedTray.map(item => {
			const rec = RECIPES.find(r => r.id === item.recipeId);
			const isServed = diningState.activeFoodUid === item.uid;
			return `
			<button
			  onclick="serveDishToPlate(${item.uid})"
			  class="btn-festive shrink-0 px-3 py-1.5 rounded-2xl border ${isServed ? 'bg-amber-500/35 border-amber-300 ring-2 ring-amber-400' : 'bg-slate-800 hover:bg-slate-700 border-slate-600'} flex items-center gap-2 text-left transition"
      >
				<span class="text-2xl">${rec.icon}</span>
				<div>
					<div class="text-xs font-extrabold text-amber-200 leading-tight">${rec.name}</div>
					<div class="text-[10px] text-emerald-300">+${rec.hunger} No • +${rec.exp} EXP</div>
				</div>
			</button>
			`;
			}).join('');
			}

			function serveDishToPlate(uid) {
			const item = state.cookedTray.find(f => f.uid === uid);
			if (!item) return;
			const rec = RECIPES.find(r => r.id === item.recipeId);

			diningState.activeFoodUid = uid;
			diningState.activeRecipe = rec;
			diningState.spoon.holdingBite = null;
			diningState.spoon.x = 545;
			diningState.spoon.y = 265;

			diningState.bites = [
			{ id: 1, dx: -36, dy: 4,   icon: rec.icon, scale: 0.92 },
			{ id: 2, dx: 36,  dy: 4,   icon: rec.icon, scale: 0.92 },
			{ id: 3, dx: 0,   dy: -10, icon: rec.icon, scale: 1.0 }
			];

			audio.playSfx('jump');
			renderDiningInventory();
			updateDiningHint();
			}

			function getDiningCanvasPos(e) {
			const rect = diningCanvas.getBoundingClientRect();
			return {
			x: (e.clientX - rect.left) * (diningCanvas.width / rect.width),
			y: (e.clientY - rect.top) * (diningCanvas.height / rect.height)
			};
			}

			diningCanvas.addEventListener('pointerdown', (e) => {
			const pos = getDiningCanvasPos(e);
			diningState.spoon.x = pos.x;
			diningState.spoon.y = pos.y;
			diningState.spoon.dragging = true;
			diningCanvas.setPointerCapture(e.pointerId);
			});

			diningCanvas.addEventListener('pointermove', (e) => {
			if (!diningState.spoon.dragging) return;
			const pos = getDiningCanvasPos(e);
			diningState.spoon.x = Math.max(40, Math.min(diningCanvas.width - 40, pos.x));
			diningState.spoon.y = Math.max(40, Math.min(diningCanvas.height - 25, pos.y));

			const plateX = 360, plateY = 278;

			if (!diningState.spoon.holdingBite && diningState.bites.length > 0) {
			for (let i = diningState.bites.length - 1; i >= 0; i--) {
			const b = diningState.bites[i];
			if (Math.hypot(diningState.spoon.x - (plateX + b.dx), diningState.spoon.y - (plateY + b.dy)) < 38) {
        diningState.spoon.holdingBite = b;
        diningState.bites.splice(i, 1);
        audio.playSfx('jump');
        updateDiningHint();
        break;
      }
    }
  }

  const mouthDist = Math.hypot(diningState.spoon.x - 360, diningState.spoon.y - 146);
  diningState.snoopyMouthOpen = Boolean(diningState.spoon.holdingBite && mouthDist < 125);

  if (diningState.spoon.holdingBite && mouthDist < 48) {
    consumeScoopedBite();
  }
});

diningCanvas.addEventListener('pointerup', () => {
  diningState.spoon.dragging = false;
  diningState.snoopyMouthOpen = false;
});

function consumeScoopedBite() {
  const rec = diningState.activeRecipe;
  if (!rec) return;

  diningState.spoon.holdingBite = null;
  diningState.snoopyMouthOpen = false;
  diningState.snoopyChewTimer = 38;

  const biteHunger = Math.ceil(rec.hunger / 3);
  const biteHappy = Math.ceil(rec.happy / 3);
  const biteExp = Math.ceil(rec.exp / 3);

  state.hunger = Math.min(100, state.hunger + biteHunger);
  state.happiness = Math.min(100, state.happiness + biteHappy);
  addExp(biteExp);

  for (let i = 0; i < 6; i++) {
    diningState.particles.push({
      x: 360 + (Math.random() - 0.5) * 90,
      y: 120 + (Math.random() - 0.5) * 40,
      vy: 1.2 + Math.random() * 1.2,
      icon: i % 2 === 0 ? '❤️' : '✨',
      life: 1.0
    });
  }

  audio.playSfx('eat');

  if (diningState.bites.length === 0) {
    const idx = state.cookedTray.findIndex(f => f.uid === diningState.activeFoodUid);
    if (idx !== -1) state.cookedTray.splice(idx, 1);
    diningState.activeFoodUid = null;
    diningState.activeRecipe = null;
    progressQuest('q_feed', 1);
    showToast(`😋 Snoopy đã ăn sạch đĩa ${rec.name}!`);
    renderDiningInventory();
  } else {
    showToast(`😋 Mlem! Ngon quá (+${biteHunger} No, +${biteExp} EXP)`);
  }

  updateDiningHint();
  updateHUD();
}

function diningLoop() {
  const cw = diningCanvas.width;
  const ch = diningCanvas.height;
  dCtx.clearRect(0, 0, cw, ch);

  const bg = dCtx.createLinearGradient(0, 0, 0, ch);
  bg.addColorStop(0, '#451a03');
  bg.addColorStop(0.65, '#78350f');
  bg.addColorStop(1, '#92400e');
  dCtx.fillStyle = bg;
  dCtx.fillRect(0, 0, cw, ch);

  drawChristmasTree(dCtx, 115, 255, 0.95, false);
  drawChristmasTree(dCtx, 605, 255, 0.95, false);

  dCtx.strokeStyle = '#14532d';
  dCtx.lineWidth = 4;
  dCtx.beginPath();
  dCtx.moveTo(0, 26);
  dCtx.quadraticCurveTo(cw / 2, 58, cw, 26);
  dCtx.stroke();
  const bulbColors = ['#ef4444', '#facc15', '#38bdf8', '#4ade80'];
  for (let bx = 35; bx < cw; bx += 55) {
    const by = 26 + Math.sin((bx / cw) * Math.PI) * 16;
    dCtx.fillStyle = bulbColors[Math.floor(bx / 55) % bulbColors.length];
    dCtx.beginPath();
    dCtx.arc(bx, by + 5, 5.5, 0, Math.PI * 2);
    dCtx.fill();
  }

  drawCloseUpDiningSnoopy(dCtx, 360, 232);

  dCtx.fillStyle = '#b91c1c';
  dCtx.beginPath();
  dCtx.roundRect(60, 224, cw - 120, 136, 22);
  dCtx.fill();
  dCtx.strokeStyle = '#facc15';
  dCtx.lineWidth = 4;
  dCtx.stroke();

  dCtx.fillStyle = '#fef2f2';
  dCtx.fillRect(210, 226, 300, 134);
  dCtx.fillStyle = '#f59e0b';
  dCtx.fillRect(210, 226, 8, 134);
  dCtx.fillRect(502, 226, 8, 134);

  dCtx.fillStyle = 'rgba(0,0,0,0.22)';
  dCtx.beginPath();
  dCtx.ellipse(360, 290, 96, 34, 0, 0, Math.PI * 2);
  dCtx.fill();

  dCtx.fillStyle = '#ffffff';
  dCtx.strokeStyle = '#cbd5e1';
  dCtx.lineWidth = 3;
  dCtx.beginPath();
  dCtx.ellipse(360, 282, 94, 32, 0, 0, Math.PI * 2);
  dCtx.fill();
  dCtx.stroke();

  dCtx.strokeStyle = '#f59e0b';
  dCtx.lineWidth = 1.8;
  dCtx.beginPath();
  dCtx.ellipse(360, 282, 72, 22, 0, 0, Math.PI * 2);
  dCtx.stroke();

  diningState.bites.forEach((b) => {
    dCtx.save();
    dCtx.font = `${Math.round(36 * b.scale)}px sans-serif`;
    dCtx.textAlign = 'center';
    dCtx.textBaseline = 'middle';
    dCtx.fillText(b.icon, 360 + b.dx, 280 + b.dy);
    dCtx.restore();
  });

  drawInteractiveSpoon(dCtx, diningState.spoon.x, diningState.spoon.y, diningState.spoon.holdingBite);

  for (let i = diningState.particles.length - 1; i >= 0; i--) {
    const p = diningState.particles[i];
    p.y -= p.vy;
    p.life -= 0.022;
    if (p.life <= 0) {
			diningState.particles.splice(i, 1);
			} else {
			dCtx.save();
			dCtx.globalAlpha = p.life;
			dCtx.font = '24px sans-serif';
			dCtx.fillText(p.icon, p.x, p.y);
			dCtx.restore();
			}
			}

			if (diningState.snoopyChewTimer > 0) diningState.snoopyChewTimer--;
			diningRafId = requestAnimationFrame(diningLoop);
			}

			function drawCloseUpDiningSnoopy(ctx, cx, tableY) {
			ctx.save();
			const isChewing = !diningState.snoopyMouthOpen && diningState.snoopyChewTimer > 0;
			const chewSquash = isChewing ? Math.sin(Date.now() * 0.045) * 0.04 : 0;
			const bob = Math.abs(Math.sin(Date.now() * 0.008)) * 3;

			ctx.translate(cx, tableY - bob);
			ctx.scale(1.22 * (1 + chewSquash), 1.22 * (1 - chewSquash));
			ctx.lineCap = 'round';
			ctx.lineJoin = 'round';
			ctx.strokeStyle = '#0d0d0d';

			ctx.fillStyle = '#ffffff';
			ctx.lineWidth = 4.0;
			ctx.beginPath();
			ctx.moveTo(-12, -46);
			ctx.bezierCurveTo(-24, -28, -26, -6, -22, 6);
			ctx.lineTo(22, 6);
			ctx.bezierCurveTo(26, -6, 24, -28, 12, -46);
			ctx.closePath();
			ctx.fill();
			ctx.stroke();

			ctx.fillStyle = '#0d0d0d';
			ctx.beginPath();
			ctx.roundRect(-13, -50, 26, 6, 3);
			ctx.fill();

			const pawBounce = Math.sin(Date.now() * 0.02) * 2;
			ctx.fillStyle = '#ffffff';
			ctx.lineWidth = 3.6;
			ctx.beginPath();
			ctx.ellipse(-28, -2 + pawBounce, 12, 8, -0.2, 0, Math.PI * 2);
			ctx.fill();
			ctx.stroke();

			ctx.beginPath();
			ctx.ellipse(28, -2 - pawBounce, 12, 8, 0.2, 0, Math.PI * 2);
			ctx.fill();
			ctx.stroke();

			ctx.save();
			ctx.translate(0, -96);

			const earWave = Math.sin(Date.now() * 0.018) * 0.14;
			ctx.save();
			ctx.translate(-42, -2);
			ctx.rotate(0.2 + earWave);
			ctx.fillStyle = '#ffffff';
			ctx.lineWidth = 4.2;
			ctx.beginPath();
			ctx.ellipse(-7, 15, 13, 26, 0.15, 0, Math.PI * 2);
			ctx.fill();
			ctx.stroke();
			ctx.fillStyle = '#0d0d0d';
			ctx.beginPath();
			ctx.ellipse(-7, 16, 8, 19, 0.15, 0, Math.PI * 2);
			ctx.fill();
			ctx.strokeStyle = '#ffffff';
			ctx.lineWidth = 1.7;
			ctx.beginPath();
			ctx.moveTo(-9, 8); ctx.lineTo(-7, 24);
			ctx.moveTo(-4, 9); ctx.lineTo(-3, 23);
			ctx.stroke();
			ctx.restore();

			ctx.save();
			ctx.translate(42, -2);
			ctx.rotate(-0.2 - earWave);
			ctx.fillStyle = '#ffffff';
			ctx.lineWidth = 4.2;
			ctx.beginPath();
			ctx.ellipse(7, 15, 13, 26, -0.15, 0, Math.PI * 2);
			ctx.fill();
			ctx.stroke();
			ctx.fillStyle = '#0d0d0d';
			ctx.beginPath();
			ctx.ellipse(7, 16, 8, 19, -0.15, 0, Math.PI * 2);
			ctx.fill();
			ctx.strokeStyle = '#ffffff';
			ctx.lineWidth = 1.7;
			ctx.beginPath();
			ctx.moveTo(4, 9); ctx.lineTo(3, 23);
			ctx.moveTo(9, 8); ctx.lineTo(7, 24);
			ctx.stroke();
			ctx.restore();

			ctx.fillStyle = '#ffffff';
			ctx.lineWidth = 4.4;
			ctx.beginPath();
			ctx.moveTo(-32, -14);
			ctx.bezierCurveTo(-34, -44, -18, -54, 0, -54);
			ctx.bezierCurveTo(18, -54, 34, -44, 32, -14);
			ctx.bezierCurveTo(52, -9, 54, 22, 32, 34);
			ctx.bezierCurveTo(15, 42, -15, 42, -32, 34);
			ctx.bezierCurveTo(-54, 22, -52, -9, -32, -14);
			ctx.closePath();
			ctx.fill();
			ctx.stroke();

			ctx.lineWidth = 3.0;
			ctx.beginPath();
			ctx.arc(-14, -29, 6, Math.PI * 1.15, Math.PI * 1.75);
			ctx.stroke();
			ctx.beginPath();
			ctx.arc(14, -29, 6, Math.PI * 1.25, Math.PI * 1.85);
			ctx.stroke();

			ctx.lineWidth = 4.0;
			ctx.beginPath();
			ctx.arc(-16, -16, 8, Math.PI * 1.1, Math.PI * 1.9);
			ctx.stroke();
			ctx.beginPath();
			ctx.arc(16, -16, 8, Math.PI * 1.1, Math.PI * 1.9);
			ctx.stroke();

			const mk = MAKEUP_COLORS.find(m => m.id === state.equippedMakeup);
			ctx.fillStyle = (mk && mk.hex) ? mk.hex : 'rgba(251, 113, 133, 0.5)';
			ctx.beginPath();
			ctx.ellipse(-31, 3, 8, 5, 0, 0, Math.PI * 2);
			ctx.ellipse(31, 3, 8, 5, 0, 0, Math.PI * 2);
			ctx.fill();

			ctx.fillStyle = '#0d0d0d';
			ctx.beginPath();
			ctx.ellipse(0, -4, 10.5, 7.8, 0, 0, Math.PI * 2);
			ctx.fill();
			ctx.fillStyle = '#ffffff';
			ctx.beginPath();
			ctx.ellipse(-3, -6.5, 3, 1.8, -0.3, 0, Math.PI * 2);
			ctx.fill();

			if (diningState.snoopyMouthOpen) {
			ctx.fillStyle = '#881337';
			ctx.strokeStyle = '#0d0d0d';
			ctx.lineWidth = 3.8;
			ctx.beginPath();
			ctx.moveTo(-22, 9);
			ctx.quadraticCurveTo(0, 13, 22, 9);
			ctx.bezierCurveTo(26, 27, 15, 37, 0, 37);
			ctx.bezierCurveTo(-15, 37, -26, 27, -22, 9);
			ctx.closePath();
			ctx.fill();
			ctx.stroke();

			ctx.fillStyle = '#fb7185';
			ctx.beginPath();
			ctx.ellipse(0, 29, 12, 7.5, 0, 0, Math.PI * 2);
			ctx.fill();
			} else {
			ctx.strokeStyle = (mk && mk.lip) ? mk.lip : '#0d0d0d';
			ctx.lineWidth = 4.2;
			ctx.beginPath();
			ctx.arc(0, 10, 21, 0.15 * Math.PI, 0.85 * Math.PI);
			ctx.stroke();
			ctx.strokeStyle = '#0d0d0d';
			ctx.lineWidth = 2.8;
			ctx.beginPath();
			ctx.moveTo(-23, 14); ctx.lineTo(-18, 18);
			ctx.moveTo(23, 14); ctx.lineTo(18, 18);
			ctx.stroke();
			}

			drawWoodstock(ctx, 2, -58, Math.abs(Math.sin(Date.now() * 0.015)) * 4);

			ctx.restore();
			ctx.restore();
			}

			function drawInteractiveSpoon(ctx, x, y, holdingBite) {
			ctx.save();
			ctx.translate(x, y);
			ctx.rotate(-0.35);

			const grad = ctx.createLinearGradient(0, 0, 95, 0);
			grad.addColorStop(0, '#e2e8f0');
			grad.addColorStop(0.5, '#cbd5e1');
			grad.addColorStop(1, '#94a3b8');
			ctx.fillStyle = grad;
			ctx.strokeStyle = '#334155';
			ctx.lineWidth = 2.2;

			ctx.beginPath();
			ctx.roundRect(14, -5, 86, 10, 5);
			ctx.fill();
			ctx.stroke();

			ctx.fillStyle = '#f8fafc';
			ctx.beginPath();
			ctx.ellipse(0, 0, 22, 13, 0, 0, Math.PI * 2);
			ctx.fill();
			ctx.stroke();

			if (holdingBite) {
			ctx.rotate(0.35);
			ctx.font = '32px sans-serif';
			ctx.textAlign = 'center';
			ctx.textBaseline = 'middle';
			ctx.fillText(holdingBite.icon, 0, -6);
			}

			ctx.restore();
			}

			/**
			* ============================================================================
			* 7. CÂY THÔNG, HỘP QUÀ & 8 CẢNH CHI TIẾT (THÊM BỒN TẮM BỌT, DỌN ĐỒ CHƠI,
			*    NGƯỜI NGOÀI HÀNH TINH & ÔNG GIÀ NOEL BÁN BOOSTER TRÊN MẶT TRĂNG)
			* ============================================================================
			*/
			function drawChristmasTree(ctx, x, y, scale = 1, snowCovered = true) {
			ctx.save();
			ctx.translate(x, y);
			ctx.scale(scale, scale);

			ctx.fillStyle = '#5c3a21';
			ctx.fillRect(-10, -24, 20, 24);

			const tiers = [
			{ top: -155, bot: -90, w: 40 },
			{ top: -120, bot: -55, w: 56 },
			{ top: -82,  bot: -20, w: 74 }
			];

			tiers.forEach((t) => {
			const grad = ctx.createLinearGradient(0, t.top, 0, t.bot);
			grad.addColorStop(0, '#16a34a');
			grad.addColorStop(1, '#064e3b');
			ctx.fillStyle = grad;
			ctx.beginPath();
			ctx.moveTo(0, t.top);
			ctx.lineTo(-t.w, t.bot);
			ctx.lineTo(t.w, t.bot);
			ctx.closePath();
			ctx.fill();

			if (snowCovered) {
			ctx.fillStyle = 'rgba(248, 250, 252, 0.88)';
			ctx.beginPath();
			ctx.moveTo(0, t.top);
			ctx.lineTo(-t.w * 0.42, t.top + (t.bot - t.top) * 0.42);
			ctx.quadraticCurveTo(0, t.top + (t.bot - t.top) * 0.32, t.w * 0.42, t.top + (t.bot - t.top) * 0.42);
			ctx.closePath();
			ctx.fill();
			}
			});

			ctx.strokeStyle = 'rgba(250, 204, 21, 0.65)';
			ctx.lineWidth = 2.2;
			ctx.beginPath();
			ctx.moveTo(-24, -100); ctx.quadraticCurveTo(0, -88, 26, -102);
			ctx.moveTo(-40, -64);  ctx.quadraticCurveTo(0, -48, 42, -66);
			ctx.stroke();

			const blink = Math.floor(Date.now() / 420) % 2;
			const ornaments = [
			{ ox: -18, oy: -40, c: '#ef4444' },
			{ ox: 22,  oy: -35, c: '#facc15' },
			{ ox: -25, oy: -68, c: '#38bdf8' },
			{ ox: 15,  oy: -72, c: '#f472b6' },
			{ ox: -10, oy: -105, c: '#facc15' },
			{ ox: 12,  oy: -112, c: '#ef4444' },
			{ ox: 0,   oy: -55, c: '#a855f7' }
			];
			ornaments.forEach((o, i) => {
			ctx.fillStyle = o.c;
			ctx.beginPath();
			ctx.arc(o.ox, o.oy, 4.5, 0, Math.PI * 2);
			ctx.fill();
			if ((i + blink) % 2 === 0) {
			ctx.fillStyle = 'rgba(255, 255, 210, 0.6)';
			ctx.beginPath();
			ctx.arc(o.ox, o.oy, 8.5, 0, Math.PI * 2);
			ctx.fill();
			}
			});

			ctx.save();
			ctx.translate(0, -162);
			ctx.fillStyle = '#fde047';
			ctx.shadowColor = '#facc15';
			ctx.shadowBlur = 16;
			ctx.beginPath();
			for (let i = 0; i < 10; i++) {
    const r = i % 2 === 0 ? 14 : 6;
    const a = (i * Math.PI) / 5 - Math.PI / 2;
    if (i === 0) ctx.moveTo(Math.cos(a) * r, Math.sin(a) * r);
    else ctx.lineTo(Math.cos(a) * r, Math.sin(a) * r);
  }
  ctx.closePath();
  ctx.fill();
  ctx.restore();

  ctx.restore();
}

function drawGiftBox(ctx, x, y, w = 28, h = 24, boxColor = '#dc2626', ribbonColor = '#facc15') {
  ctx.save();
  ctx.translate(x, y - h);
  ctx.fillStyle = boxColor;
  ctx.beginPath();
  ctx.roundRect(0, 0, w, h, 4);
  ctx.fill();

  ctx.fillStyle = boxColor;
  ctx.beginPath();
  ctx.roundRect(-2, -4, w + 4, 7, 3);
  ctx.fill();

  ctx.fillStyle = ribbonColor;
  ctx.fillRect(w / 2 - 3, -4, 6, h + 4);
  ctx.fillRect(0, h / 2 - 2.5, w, 5);

  ctx.beginPath();
  ctx.arc(w / 2 - 4, -6, 4, 0, Math.PI * 2);
  ctx.arc(w / 2 + 4, -6, 4, 0, Math.PI * 2);
  ctx.fill();
  ctx.restore();
}

function drawFestiveStringLights(ctx, yBase = 24) {
  ctx.save();
  ctx.strokeStyle = 'rgba(22, 101, 52, 0.85)';
  ctx.lineWidth = 3.5;
  ctx.beginPath();
  for (let x = 0; x <= W; x += 120) {
			ctx.moveTo(x, yBase);
			ctx.quadraticCurveTo(x + 60, yBase + 26, x + 120, yBase);
			}
			ctx.stroke();

			const blink = Math.floor(Date.now() / 450);
			const cols = ['#ef4444', '#facc15', '#38bdf8', '#4ade80', '#f472b6'];
			for (let x = 24; x < W; x += 40) {
    const localT = (x % 120) / 120;
    const py = yBase + 4 * localT * (1 - localT) * 26;
    const c = cols[(Math.floor(x / 40) + blink) % cols.length];
    ctx.fillStyle = c;
    ctx.beginPath();
    ctx.arc(x, py + 6, 5, 0, Math.PI * 2);
    ctx.fill();
    ctx.fillStyle = 'rgba(255,255,220,0.28)';
    ctx.beginPath();
    ctx.arc(x, py + 6, 10, 0, Math.PI * 2);
    ctx.fill();
  }
  ctx.restore();
}

function drawCandyCane(ctx, x, y, scale = 1) {
  ctx.save();
  ctx.translate(x, y);
  ctx.scale(scale, scale);
  ctx.strokeStyle = '#dc2626';
  ctx.lineWidth = 7;
  ctx.lineCap = 'round';
  ctx.beginPath();
  ctx.moveTo(0, 0);
  ctx.lineTo(0, -34);
  ctx.arc(10, -34, 10, Math.PI, 0, false);
  ctx.stroke();

  ctx.strokeStyle = '#ffffff';
  ctx.lineWidth = 4;
  ctx.setLineDash([5, 5]);
  ctx.beginPath();
  ctx.moveTo(0, -2);
  ctx.lineTo(0, -34);
  ctx.arc(10, -34, 10, Math.PI, 0, false);
  ctx.stroke();
  ctx.setLineDash([]);
  ctx.restore();
}

function renderScene() {
  const groundY = getGroundY();
  ctx.clearRect(0, 0, W, H);

  if (state.scene === 0) drawOutdoorScene(groundY);
  else if (state.scene === 1) drawBedroomScene(groundY);
  else if (state.scene === 2) drawKitchenScene(groundY);
  else if (state.scene === 3) drawGardenScene(groundY);
  else if (state.scene === 4) drawSupermarketScene(groundY);
  else if (state.scene === 5) drawWardrobeScene(groundY);
  else if (state.scene === 6) drawArtemisLaunchpadScene(groundY);
  else if (state.scene === 7) drawMoonScene(groundY);

  drawSnoopy(ctx, state.snoopy.x, groundY, state.snoopy);

  // Bath foam & bubbles overlay when bathing in tub
  if (state.scene === 1 && state.bathAnimTimer > 0) {
			drawBathBubblesOverlay(ctx, W * 0.22, groundY);
			}

			state.snoopy.heartParticles.forEach((p) => {
			ctx.save();
			ctx.globalAlpha = p.alpha;
			ctx.font = '22px sans-serif';
			ctx.fillText(p.icon || '❤️', p.x, p.y);
			ctx.restore();
			});

			updateProximityInteraction(groundY);
			}

			function drawBathBubblesOverlay(ctx, tubX, groundY) {
			const t = Date.now() * 0.005;
			ctx.save();
			ctx.fillStyle = 'rgba(255, 255, 255, 0.85)';
			ctx.strokeStyle = '#7dd3fc';
			ctx.lineWidth = 1.6;
			for (let i = 0; i < 14; i++) {
    const bx = tubX - 42 + ((i * 19 + Math.sin(t + i) * 6) % 84);
    const by = groundY - 38 - ((t * 18 + i * 13) % 45);
    const br = 5 + (i % 4) * 3.2;
    ctx.beginPath();
    ctx.arc(bx, by, br, 0, Math.PI * 2);
    ctx.fill();
    ctx.stroke();
  }
  ctx.restore();
}

// SCENE 0: OUTDOOR
function drawOutdoorScene(groundY) {
  const hour = (state.gameMinutes / 60) % 24;
  const isDay = (hour >= 7 && hour < 17);
  const isDawn = (hour >= 5.5 && hour < 7);
  const isDusk = (hour >= 17 && hour < 18);
  const isNight = !isDay && !isDawn && !isDusk;

			const skyGrad = ctx.createLinearGradient(0, 0, 0, groundY);
			if (isDay) {
			skyGrad.addColorStop(0, '#0284c7');
			skyGrad.addColorStop(0.55, '#38bdf8');
			skyGrad.addColorStop(1, '#bae6fd');
			} else if (isDawn) {
			skyGrad.addColorStop(0, '#1e3a8a');
			skyGrad.addColorStop(0.5, '#f472b6');
			skyGrad.addColorStop(1, '#fed7aa');
			} else if (isDusk) {
			skyGrad.addColorStop(0, '#1e1b4b');
			skyGrad.addColorStop(0.5, '#c026d3');
			skyGrad.addColorStop(1, '#fb923c');
			} else {
			skyGrad.addColorStop(0, '#02040f');
			skyGrad.addColorStop(0.5, '#090d24');
			skyGrad.addColorStop(1, '#17153b');
			}
			ctx.fillStyle = skyGrad;
			ctx.fillRect(0, 0, W, groundY);

			const now = Date.now() * 0.003;

			if (isDay || isDawn || isDusk) {
			const dayProgress = Math.max(0, Math.min(1, (hour - 5.5) / 12.5));
			const sunX = W * (0.15 + dayProgress * 0.7);
			const sunY = groundY * (0.48 - Math.sin(dayProgress * Math.PI) * 0.34);

			ctx.save();
			ctx.fillStyle = isDay ? '#fef08a' : '#fb923c';
			ctx.shadowColor = isDay ? '#facc15' : '#f97316';
			ctx.shadowBlur = 45;
			ctx.beginPath();
			ctx.arc(sunX, sunY, 38, 0, Math.PI * 2);
			ctx.fill();
			ctx.restore();

			clouds.forEach((cl) => {
			cl.x += cl.speed;
			if (cl.x > W + 140) cl.x = -140;
			drawFluffyCloud(ctx, cl.x, cl.y, cl.scale, isDay ? 0.94 : 0.75);
			});
			}

			if (isNight || isDusk || isDawn) {
			const nightAlpha = isNight ? 1 : 0.35;
			ctx.save();
			ctx.globalAlpha = nightAlpha;
			const mwGrad = ctx.createLinearGradient(0, groundY * 0.75, W, 0);
			mwGrad.addColorStop(0, 'rgba(56, 189, 248, 0.05)');
			mwGrad.addColorStop(0.35, 'rgba(168, 85, 247, 0.16)');
			mwGrad.addColorStop(0.5, 'rgba(244, 114, 182, 0.18)');
			mwGrad.addColorStop(0.7, 'rgba(56, 189, 248, 0.14)');
			mwGrad.addColorStop(1, 'rgba(15, 23, 42, 0.02)');
			ctx.fillStyle = mwGrad;
			ctx.beginPath();
			ctx.moveTo(0, groundY * 0.55);
			ctx.lineTo(W * 0.65, 0);
			ctx.lineTo(W, 0);
			ctx.lineTo(W, groundY * 0.28);
			ctx.lineTo(W * 0.35, groundY * 0.82);
			ctx.lineTo(0, groundY * 0.82);
			ctx.closePath();
			ctx.fill();

			milkyWayStars.forEach((ms) => {
			ctx.fillStyle = ms.hue;
			ctx.globalAlpha = nightAlpha * ms.alpha * (0.65 + 0.35 * Math.sin(now + ms.nx * 20));
			ctx.beginPath();
			ctx.arc(ms.nx * W, ms.ny * groundY, ms.r, 0, Math.PI * 2);
			ctx.fill();
			});
			ctx.restore();

			stars.forEach((st) => {
			const alpha = nightAlpha * (0.4 + 0.6 * Math.abs(Math.sin(now + st.twinkle)));
			ctx.fillStyle = `rgba(255, 255, 245, ${alpha})`;
			ctx.beginPath();
			ctx.arc(st.x * W, st.y * groundY, st.r, 0, Math.PI * 2);
			ctx.fill();
			});
			}

			if (isNight) {
			ctx.save();
			for (let band = 0; band < 3; band++) {
      const auroraGrad = ctx.createLinearGradient(0, 35 + band * 32, 0, 210 + band * 28);
      auroraGrad.addColorStop(0, 'rgba(16, 185, 129, 0)');
      auroraGrad.addColorStop(0.45, band % 2 === 0 ? 'rgba(52, 211, 153, 0.25)' : 'rgba(168, 85, 247, 0.20)');
      auroraGrad.addColorStop(1, 'rgba(56, 189, 248, 0)');
      ctx.fillStyle = auroraGrad;

      ctx.beginPath();
      ctx.moveTo(0, 185);
      for (let x = 0; x <= W; x += 28) {
			const wave = Math.sin(x * 0.006 + now * 0.6 + band * 1.5) * 34 + Math.cos(x * 0.012 - now * 0.4) * 16;
			ctx.lineTo(x, 105 + band * 26 + wave);
			}
			ctx.lineTo(W, 250);
			ctx.lineTo(0, 250);
			ctx.closePath();
			ctx.fill();
			}
			ctx.restore();

			ctx.save();
			ctx.fillStyle = '#fef08a';
			ctx.shadowColor = '#fde047';
			ctx.shadowBlur = 28;
			ctx.beginPath();
			ctx.arc(W * 0.84, 110, 32, 0, Math.PI * 2);
			ctx.fill();
			ctx.fillStyle = '#070b1e';
			ctx.beginPath();
			ctx.arc(W * 0.84 - 11, 103, 28, 0, Math.PI * 2);
			ctx.fill();
			ctx.restore();

			drawSantaSleigh(ctx, santaSleigh.x, santaSleigh.y + Math.sin(now) * 8);
			}

			shootingStars.forEach((ss) => {
			ctx.save();
			const grad = ctx.createLinearGradient(ss.x, ss.y, ss.x - ss.vx * 12, ss.y - ss.vy * 12);
			grad.addColorStop(0, `rgba(255, 255, 255, ${ss.life})`);
			grad.addColorStop(1, 'rgba(255, 255, 255, 0)');
			ctx.strokeStyle = grad;
			ctx.lineWidth = 2.8;
			ctx.beginPath();
			ctx.moveTo(ss.x, ss.y);
			ctx.lineTo(ss.x - ss.vx * 12, ss.y - ss.vy * 12);
			ctx.stroke();
			ctx.restore();
			});

			ctx.fillStyle = isDay ? '#93c5fd' : '#1e293b';
			ctx.beginPath();
			ctx.moveTo(0, groundY);
			ctx.lineTo(W * 0.16, groundY - 135);
			ctx.lineTo(W * 0.36, groundY - 45);
			ctx.lineTo(W * 0.58, groundY - 155);
			ctx.lineTo(W * 0.82, groundY - 50);
			ctx.lineTo(W, groundY - 120);
			ctx.lineTo(W, groundY);
			ctx.fill();

			ctx.fillStyle = isDay ? '#ffffff' : '#cbd5e1';
			ctx.beginPath();
			ctx.moveTo(W * 0.16, groundY - 135);
			ctx.lineTo(W * 0.12, groundY - 102);
			ctx.lineTo(W * 0.16, groundY - 94);
			ctx.lineTo(W * 0.20, groundY - 104);
			ctx.closePath();
			ctx.fill();

			drawCandyCane(ctx, W * 0.18, groundY, 0.9);
			drawCandyCane(ctx, W * 0.81, groundY, 0.95);

			drawChristmasTree(ctx, W * 0.12, groundY, 1.24, true);
			drawChristmasTree(ctx, W * 0.24, groundY, 0.86, true);
			drawChristmasTree(ctx, W * 0.87, groundY, 1.28, true);

			drawGiftBox(ctx, W * 0.12 - 42, groundY, 30, 26, '#dc2626', '#facc15');
			drawGiftBox(ctx, W * 0.12 + 22, groundY, 24, 20, '#2563eb', '#f8fafc');
			drawGiftBox(ctx, W * 0.87 - 38, groundY, 34, 28, '#16a34a', '#ef4444');
			drawGiftBox(ctx, W * 0.87 + 25, groundY, 26, 22, '#9333ea', '#fde047');

			drawFireworkBox(ctx, W * 0.36, groundY);
			drawProgressiveSnowman(ctx, W * 0.50, groundY, state.snowmanStage);
			drawParkedSled(ctx, W * 0.63, groundY);
			drawSnowballPlayPile(ctx, W * 0.75, groundY);

			const snowGrad = ctx.createLinearGradient(0, groundY, 0, H);
			snowGrad.addColorStop(0, isDay ? '#ffffff' : '#f1f5f9');
			snowGrad.addColorStop(1, isDay ? '#e2e8f0' : '#cbd5e1');
			ctx.fillStyle = snowGrad;
			ctx.fillRect(0, groundY, W, H - groundY);

			drawFallenStar(ctx);

			for (let i = outdoorSnowballs.length - 1; i >= 0; i--) {
			const sb = outdoorSnowballs[i];
			sb.x += sb.vx;
			sb.y += sb.vy;
			sb.vy += 0.32;
			ctx.fillStyle = '#ffffff';
			ctx.strokeStyle = '#94a3b8';
			ctx.lineWidth = 1.5;
			ctx.beginPath();
			ctx.arc(sb.x, sb.y, 7, 0, Math.PI * 2);
			ctx.fill();
			ctx.stroke();
			if (sb.y >= groundY) outdoorSnowballs.splice(i, 1);
			}

			updateAndDrawFireworks();
			drawSnowflakes();
			}

			function drawFluffyCloud(ctx, x, y, scale = 1, alpha = 0.92) {
			ctx.save();
			ctx.translate(x, y);
			ctx.scale(scale, scale);
			ctx.fillStyle = `rgba(255, 255, 255, ${alpha})`;
			ctx.beginPath();
			ctx.arc(0, 0, 26, 0, Math.PI * 2);
			ctx.arc(24, -8, 30, 0, Math.PI * 2);
			ctx.arc(52, -2, 25, 0, Math.PI * 2);
			ctx.arc(72, 6, 18, 0, Math.PI * 2);
			ctx.arc(-22, 6, 18, 0, Math.PI * 2);
			ctx.fill();
			ctx.restore();
			}

			function drawFireworkBox(ctx, x, groundY) {
			ctx.save();
			ctx.translate(x, groundY);
			ctx.fillStyle = '#b91c1c';
			ctx.strokeStyle = '#facc15';
			ctx.lineWidth = 2;
			ctx.beginPath();
			ctx.roundRect(-22, -26, 44, 26, 5);
			ctx.fill();
			ctx.stroke();

			[-11, 0, 11].forEach((rx, idx) => {
			ctx.fillStyle = idx % 2 === 0 ? '#facc15' : '#38bdf8';
			ctx.fillRect(rx - 3, -38, 6, 12);
			ctx.fillStyle = '#ef4444';
			ctx.beginPath();
			ctx.moveTo(rx - 5, -38);
			ctx.lineTo(rx + 5, -38);
			ctx.lineTo(rx, -47);
			ctx.closePath();
			ctx.fill();
			});
			ctx.restore();
			}

			function drawProgressiveSnowman(ctx, x, groundY, stage) {
			ctx.save();
			ctx.translate(x, groundY);
			ctx.fillStyle = '#ffffff';
			ctx.strokeStyle = '#94a3b8';
			ctx.lineWidth = 2;

			ctx.beginPath();
			ctx.arc(0, -24, 24, 0, Math.PI * 2);
			ctx.fill();
			ctx.stroke();

			if (stage >= 2) {
			ctx.beginPath();
			ctx.arc(0, -58, 17, 0, Math.PI * 2);
			ctx.fill();
			ctx.stroke();
			ctx.fillStyle = '#f97316';
			ctx.beginPath();
			ctx.moveTo(0, -58); ctx.lineTo(-14, -55); ctx.lineTo(0, -53);
			ctx.fill();
			ctx.fillStyle = '#0f172a';
			ctx.beginPath();
			ctx.arc(-6, -63, 2.2, 0, Math.PI * 2);
			ctx.arc(5, -63, 2.2, 0, Math.PI * 2);
			ctx.fill();
			}

			if (stage >= 3) {
			ctx.fillStyle = '#ef4444';
			ctx.fillRect(-15, -44, 30, 7);
			ctx.fillRect(6, -44, 7, 18);

			ctx.fillStyle = '#1e293b';
			ctx.fillRect(-16, -77, 32, 5);
			ctx.fillRect(-10, -93, 20, 16);
			ctx.fillStyle = '#dc2626';
			ctx.fillRect(-10, -81, 20, 4);

			ctx.strokeStyle = '#78350f';
			ctx.lineWidth = 3;
			ctx.beginPath();
			ctx.moveTo(-21, -28); ctx.lineTo(-38, -42);
			ctx.moveTo(21, -28); ctx.lineTo(38, -42);
			ctx.stroke();
			}
			ctx.restore();
			}

			function drawParkedSled(ctx, x, groundY) {
			ctx.save();
			ctx.translate(x, groundY);
			ctx.fillStyle = '#dc2626';
			ctx.strokeStyle = '#facc15';
			ctx.lineWidth = 2.2;
			ctx.beginPath();
			ctx.roundRect(-26, -18, 52, 11, 5);
			ctx.fill();
			ctx.stroke();
			ctx.beginPath();
			ctx.moveTo(-30, -2); ctx.lineTo(28, -2);
			ctx.quadraticCurveTo(36, -2, 38, -11);
			ctx.stroke();
			ctx.restore();
			}

			function drawSnowballPlayPile(ctx, x, groundY) {
			ctx.save();
			ctx.translate(x, groundY);
			const balls = [
			{ bx: -14, by: -8, r: 9 },
			{ bx: 0,   by: -8, r: 9 },
			{ bx: 14,  by: -8, r: 9 },
			{ bx: -7,  by: -20, r: 8 },
			{ bx: 7,   by: -20, r: 8 },
			{ bx: 0,   by: -31, r: 8 }
			];
			balls.forEach(b => {
			ctx.fillStyle = '#ffffff';
			ctx.strokeStyle = '#94a3b8';
			ctx.lineWidth = 1.6;
			ctx.beginPath();
			ctx.arc(b.bx, b.by, b.r, 0, Math.PI * 2);
			ctx.fill();
			ctx.stroke();
			});
			ctx.restore();
			}

			function drawSantaSleigh(ctx, x, y) {
			ctx.save();
			ctx.translate(x, y);
			ctx.fillStyle = '#92400e';
			ctx.beginPath();
			ctx.ellipse(90, 8, 16, 8, 0, 0, Math.PI * 2);
			ctx.fill();
			ctx.beginPath();
			ctx.arc(105, 0, 6, 0, Math.PI * 2);
			ctx.fill();
			ctx.fillStyle = '#ef4444';
			ctx.beginPath();
			ctx.arc(111, 0, 2.5, 0, Math.PI * 2);
			ctx.fill();
			ctx.strokeStyle = '#fef3c7';
			ctx.lineWidth = 1.5;
			ctx.beginPath();
			ctx.moveTo(104, -5); ctx.lineTo(102, -13);
			ctx.moveTo(106, -5); ctx.lineTo(109, -12);
			ctx.stroke();

			ctx.strokeStyle = '#facc15';
			ctx.lineWidth = 1.2;
			ctx.beginPath();
			ctx.moveTo(42, 6); ctx.lineTo(90, 6);
			ctx.stroke();

			ctx.fillStyle = '#dc2626';
			ctx.beginPath();
			ctx.roundRect(0, 0, 46, 18, 6);
			ctx.fill();
			ctx.strokeStyle = '#facc15';
			ctx.lineWidth = 2;
			ctx.beginPath();
			ctx.moveTo(-4, 21); ctx.lineTo(50, 21);
			ctx.stroke();

			ctx.fillStyle = '#ef4444';
			ctx.beginPath();
			ctx.arc(22, -5, 9, 0, Math.PI * 2);
			ctx.fill();
			ctx.fillStyle = '#fde68a';
			ctx.beginPath();
			ctx.arc(24, -14, 5, 0, Math.PI * 2);
			ctx.fill();
			ctx.fillStyle = '#dc2626';
			ctx.beginPath();
			ctx.moveTo(18, -17); ctx.lineTo(30, -17); ctx.lineTo(20, -26);
			ctx.fill();
			ctx.restore();
			}

			// SCENE 1: BEDROOM (Detailed Bubble Bathtub + Toy Box + Messy Toys)
			function drawBedroomScene(groundY) {
			const wallGrad = ctx.createLinearGradient(0, 0, 0, groundY);
			wallGrad.addColorStop(0, '#3b1506');
			wallGrad.addColorStop(1, '#78350f');
			ctx.fillStyle = wallGrad;
			ctx.fillRect(0, 0, W, groundY);

			drawFestiveStringLights(ctx, 26);

			[W * 0.34, W * 0.44, W * 0.54].forEach((sx, idx) => {
			ctx.fillStyle = idx % 2 === 0 ? '#dc2626' : '#16a34a';
			ctx.beginPath();
			ctx.roundRect(sx - 8, groundY - 190, 16, 26, 4);
			ctx.fill();
			ctx.beginPath();
			ctx.roundRect(sx - 8, groundY - 172, 24, 12, 5);
			ctx.fill();
			ctx.fillStyle = '#ffffff';
			ctx.fillRect(sx - 9, groundY - 192, 18, 5);
			});

			ctx.strokeStyle = '#15803d';
			ctx.lineWidth = 8;
			ctx.beginPath();
			for (let gx = 0; gx < W; gx += 160) {
    ctx.moveTo(gx, 95);
    ctx.quadraticCurveTo(gx + 80, 130, gx + 160, 95);
  }
  ctx.stroke();

  // Detailed Bubble Bathtub + Faucet + Duckie
  const tubX = W * 0.22;
  ctx.strokeStyle = '#94a3b8';
  ctx.lineWidth = 5;
  ctx.beginPath();
  ctx.moveTo(tubX - 44, groundY - 46);
  ctx.lineTo(tubX - 44, groundY - 68);
  ctx.lineTo(tubX - 30, groundY - 68);
  ctx.stroke();
  ctx.fillStyle = '#facc15';
  ctx.beginPath();
  ctx.arc(tubX - 30, groundY - 68, 4.5, 0, Math.PI * 2);
  ctx.fill();

  ctx.fillStyle = '#e0f2fe';
  ctx.strokeStyle = '#0284c7';
  ctx.lineWidth = 3.2;
  ctx.beginPath();
  ctx.roundRect(tubX - 52, groundY - 48, 104, 48, [6, 6, 24, 24]);
  ctx.fill();
  ctx.stroke();
  // Golden claw feet
  ctx.fillStyle = '#f59e0b';
  ctx.fillRect(tubX - 38, groundY - 4, 10, 6);
  ctx.fillRect(tubX + 28, groundY - 4, 10, 6);

  // Fluffy foam & rubber duck
  ctx.fillStyle = 'rgba(255,255,255,0.92)';
  [-30, -14, 4, 20, 34].forEach((bx, idx) => {
    ctx.beginPath();
    ctx.arc(tubX + bx, groundY - 50 - (idx % 2) * 5, 9.5, 0, Math.PI * 2);
    ctx.fill();
  });
  ctx.font = '18px sans-serif';
  ctx.fillText('🐥', tubX + 16, groundY - 54);

  const fpX = W * 0.43;
  ctx.fillStyle = '#991b1b';
  ctx.fillRect(fpX - 70, groundY - 145, 140, 145);
  ctx.fillStyle = '#fef3c7';
  ctx.fillRect(fpX - 78, groundY - 155, 156, 12);
  ctx.fillStyle = '#1c1917';
  ctx.beginPath();
  ctx.arc(fpX, groundY - 48, 40, Math.PI, 0);
  ctx.lineTo(fpX + 40, groundY);
  ctx.lineTo(fpX - 40, groundY);
  ctx.fill();

  const flicker = Math.sin(Date.now() * 0.02) * 5;
  ctx.fillStyle = '#f97316';
  ctx.beginPath();
  ctx.moveTo(fpX - 24, groundY - 5);
  ctx.quadraticCurveTo(fpX, groundY - 62 - flicker, fpX + 24, groundY - 5);
  ctx.fill();
  ctx.fillStyle = '#fde047';
  ctx.beginPath();
  ctx.moveTo(fpX - 13, groundY - 5);
  ctx.quadraticCurveTo(fpX, groundY - 40 + flicker, fpX + 13, groundY - 5);
  ctx.fill();

  // Toy Box Chest next to bed
  const boxX = W * 0.54;
  ctx.fillStyle = '#b45309';
  ctx.strokeStyle = '#fde047';
  ctx.lineWidth = 2.5;
  ctx.beginPath();
  ctx.roundRect(boxX - 24, groundY - 34, 48, 34, 6);
  ctx.fill();
  ctx.stroke();
  ctx.fillStyle = '#fef08a';
  ctx.font = 'bold 10px Quicksand';
  ctx.textAlign = 'center';
  ctx.fillText('ĐỒ CHƠI', boxX, groundY - 14);
  ctx.textAlign = 'left';

  // Messy toys scattered on the bedroom floor
  state.messyToys.forEach((mt) => {
    ctx.font = '24px sans-serif';
    ctx.fillText(mt.icon, W * mt.xRatio, groundY + mt.yOff);
  });

  drawChristmasTree(ctx, W * 0.88, groundY, 1.2, false);
  drawGiftBox(ctx, W * 0.88 - 45, groundY, 28, 24, '#dc2626', '#facc15');
  drawGiftBox(ctx, W * 0.88 + 22, groundY, 25, 20, '#0284c7', '#ffffff');
  drawCandyCane(ctx, W * 0.80, groundY, 0.85);

  const bedX = W * 0.72;
  ctx.fillStyle = '#7c2d12';
  ctx.fillRect(bedX - 88, groundY - 68, 14, 68);
  ctx.fillRect(bedX + 78, groundY - 44, 12, 44);
  ctx.fillStyle = '#fef2f2';
  ctx.fillRect(bedX - 75, groundY - 38, 154, 24);
  ctx.fillStyle = '#dc2626';
  ctx.beginPath();
  ctx.roundRect(bedX - 42, groundY - 40, 122, 28, 6);
  ctx.fill();
  ctx.fillStyle = '#15803d';
  ctx.fillRect(bedX - 42, groundY - 40, 18, 28);
  ctx.fillStyle = '#ffffff';
  ctx.beginPath();
  ctx.roundRect(bedX - 70, groundY - 48, 32, 14, 7);
  ctx.fill();

  ctx.fillStyle = '#451a03';
  ctx.fillRect(0, groundY, W, H - groundY);
  ctx.fillStyle = '#b91c1c';
  ctx.beginPath();
  ctx.ellipse(W * 0.5, groundY + 26, W * 0.34, 18, 0, 0, Math.PI * 2);
  ctx.fill();

  if (state.isSleeping) {
    ctx.fillStyle = 'rgba(2, 6, 23, 0.52)';
    ctx.fillRect(0, 0, W, H);
  }
}

// SCENE 2: KITCHEN
function drawKitchenScene(groundY) {
  const wall = ctx.createLinearGradient(0, 0, 0, groundY);
  wall.addColorStop(0, '#fef3c7');
  wall.addColorStop(1, '#fde68a');
  ctx.fillStyle = wall;
  ctx.fillRect(0, 0, W, groundY);

  drawFestiveStringLights(ctx, 24);

  ctx.strokeStyle = 'rgba(217, 119, 6, 0.14)';
  ctx.lineWidth = 1.5;
  for (let tx = 0; tx < W; tx += 48) {
    ctx.beginPath(); ctx.moveTo(tx, groundY - 210); ctx.lineTo(tx, groundY); ctx.stroke();
  }
  for (let ty = groundY - 210; ty < groundY; ty += 42) {
    ctx.beginPath(); ctx.moveTo(0, ty); ctx.lineTo(W, ty); ctx.stroke();
  }

  ctx.save();
  ctx.translate(W * 0.55, groundY - 175);
  ctx.strokeStyle = '#15803d';
  ctx.lineWidth = 9;
  ctx.beginPath(); ctx.arc(0, 0, 24, 0, Math.PI * 2); ctx.stroke();
  ctx.fillStyle = '#ef4444';
  ctx.beginPath(); ctx.arc(0, -24, 6, 0, Math.PI * 2); ctx.fill();
  ctx.restore();

  const fridgeX = W * 0.18;
  ctx.fillStyle = '#f8fafc';
  ctx.strokeStyle = '#64748b';
  ctx.lineWidth = 3;
  ctx.beginPath();
  ctx.roundRect(fridgeX - 50, groundY - 215, 100, 215, 14);
  ctx.fill();
  ctx.stroke();
  ctx.beginPath();
  ctx.moveTo(fridgeX - 50, groundY - 132); ctx.lineTo(fridgeX + 50, groundY - 132);
  ctx.stroke();
  ctx.fillStyle = '#475569';
  ctx.fillRect(fridgeX + 32, groundY - 185, 6, 36);
  ctx.fillRect(fridgeX + 32, groundY - 112, 6, 56);

  const stoveX = W * 0.42;
  ctx.fillStyle = '#92400e';
  ctx.beginPath();
  ctx.roundRect(stoveX - 95, groundY - 96, 190, 96, 6);
  ctx.fill();
  ctx.fillStyle = '#334155';
  ctx.fillRect(stoveX - 42, groundY - 96, 84, 96);
  ctx.fillStyle = '#f97316';
  ctx.beginPath();
  ctx.roundRect(stoveX - 28, groundY - 70, 56, 40, 6);
  ctx.fill();

  ctx.fillStyle = '#dc2626';
  ctx.beginPath();
  ctx.roundRect(stoveX - 28, groundY - 126, 56, 30, 6);
  ctx.fill();
  ctx.fillStyle = '#991b1b';
  ctx.fillRect(stoveX - 32, groundY - 130, 64, 6);

  const t = Date.now() * 0.003;
  ctx.strokeStyle = 'rgba(255,255,255,0.85)';
  ctx.lineWidth = 3;
  for (let i = 0; i < 3; i++) {
    const p = (t + i * 0.33) % 1;
    ctx.beginPath();
    ctx.arc(stoveX - 12 + i * 12, groundY - 138 - p * 44, 6 + p * 6, 0, Math.PI);
    ctx.stroke();
  }

  const tableX = W * 0.68;
  ctx.fillStyle = '#78350f';
  ctx.fillRect(tableX - 68, groundY - 56, 12, 56);
  ctx.fillRect(tableX + 56, groundY - 56, 12, 56);
  ctx.fillStyle = '#dc2626';
  ctx.strokeStyle = '#facc15';
  ctx.lineWidth = 2.5;
  ctx.beginPath();
  ctx.roundRect(tableX - 82, groundY - 68, 164, 18, 6);
  ctx.fill();
  ctx.stroke();
  ctx.fillStyle = '#ffffff';
  ctx.beginPath();
  ctx.ellipse(tableX - 22, groundY - 71, 22, 5, 0, 0, Math.PI * 2);
  ctx.fill();
  ctx.fillStyle = '#facc15';
  ctx.fillRect(tableX + 26, groundY - 84, 8, 16);
  ctx.fillStyle = '#f97316';
  ctx.beginPath();
  ctx.arc(tableX + 30, groundY - 88, 4, 0, Math.PI * 2);
  ctx.fill();

  drawChristmasTree(ctx, W * 0.89, groundY, 1.08, false);
  drawGiftBox(ctx, W * 0.89 - 36, groundY, 24, 20, '#16a34a', '#facc15');
  drawCandyCane(ctx, W * 0.81, groundY, 0.8);

  ctx.fillStyle = '#78350f';
  ctx.fillRect(0, groundY, W, H - groundY);
}

// SCENE 3: GARDEN (Mud patches when planting/watering -> can make Snoopy muddy!)
function drawGardenScene(groundY) {
  const sky = ctx.createLinearGradient(0, 0, 0, groundY);
  sky.addColorStop(0, '#0369a1');
  sky.addColorStop(1, '#7dd3fc');
  ctx.fillStyle = sky;
  ctx.fillRect(0, 0, W, groundY);

  drawFestiveStringLights(ctx, 22);

  clouds.forEach((cl) => {
    cl.x += cl.speed * 0.7;
    if (cl.x > W + 140) cl.x = -140;
    drawFluffyCloud(ctx, cl.x, cl.y + 15, cl.scale * 0.85, 0.85);
  });

  ctx.fillStyle = '#78350f';
  for (let fx = 20; fx < W; fx += 55) {
    ctx.fillRect(fx, groundY - 62, 14, 62);
  }
  ctx.fillRect(0, groundY - 48, W, 10);
  ctx.fillRect(0, groundY - 24, W, 10);

  drawChristmasTree(ctx, W * 0.1, groundY, 1.1, true);
  drawGiftBox(ctx, W * 0.1 + 20, groundY, 26, 22, '#dc2626', '#fde047');
  drawChristmasTree(ctx, W * 0.9, groundY, 1.15, true);
  drawGiftBox(ctx, W * 0.9 - 35, groundY, 28, 22, '#2563eb', '#facc15');
  drawCandyCane(ctx, W * 0.16, groundY, 0.85);

  ctx.fillStyle = '#f1f5f9';
  ctx.fillRect(0, groundY, W, H - groundY);

  // Mud puddles on garden path
  ctx.fillStyle = 'rgba(120, 53, 15, 0.45)';
  ctx.beginPath();
  ctx.ellipse(W * 0.34, groundY + 18, 36, 9, 0.05, 0, Math.PI * 2);
  ctx.ellipse(W * 0.62, groundY + 22, 42, 10, -0.05, 0, Math.PI * 2);
  ctx.fill();

  const startX = W * 0.22;
  const plotGap = Math.min(115, (W * 0.58) / 6);
  state.plots.forEach((plot, idx) => {
    const px = startX + idx * plotGap;
    ctx.fillStyle = plot.watered ? '#451a03' : '#78350f';
    ctx.beginPath();
    ctx.roundRect(px - 36, groundY - 12, 72, 22, 8);
    ctx.fill();
    ctx.strokeStyle = '#92400e';
    ctx.lineWidth = 2;
    ctx.stroke();

    if (plot.crop) {
      const ing = INGREDIENTS[plot.crop];
      if (plot.progress < 40) {
        ctx.font = '20px sans-serif';
        ctx.fillText('🌱', px - 10, groundY - 14);
      } else if (plot.progress < 100) {
        ctx.font = '26px sans-serif';
        ctx.fillText('🌿', px - 13, groundY - 15);
      } else {
        const bob = Math.sin(Date.now() * 0.006 + idx) * 3;
        ctx.font = '32px sans-serif';
        ctx.fillText(ing.icon, px - 16, groundY - 18 + bob);
      }
      ctx.fillStyle = '#1e293b';
      ctx.fillRect(px - 24, groundY + 13, 48, 5);
      ctx.fillStyle = plot.progress >= 100 ? '#4ade80' : '#facc15';
      ctx.fillRect(px - 24, groundY + 13, 48 * (plot.progress / 100), 5);
    }
  });

  drawSnowflakes();
}

// SCENE 4: SUPERMARKET
function drawSupermarketScene(groundY) {
  const wall = ctx.createLinearGradient(0, 0, 0, groundY);
  wall.addColorStop(0, '#450a0a');
  wall.addColorStop(0.5, '#7f1d1d');
  wall.addColorStop(1, '#991b1b');
  ctx.fillStyle = wall;
  ctx.fillRect(0, 0, W, groundY);

  const stripeW = 48;
  for (let sx = 0; sx < W + stripeW; sx += stripeW) {
    ctx.fillStyle = (Math.floor(sx / stripeW) % 2 === 0) ? '#dc2626' : '#f8fafc';
    ctx.beginPath();
    ctx.moveTo(sx, 72);
    ctx.lineTo(sx + stripeW, 72);
    ctx.lineTo(sx + stripeW, 118);
    ctx.arc(sx + stripeW / 2, 118, stripeW / 2, 0, Math.PI);
    ctx.closePath();
    ctx.fill();
  }

  [W * 0.28, W * 0.65].forEach((lx) => {
    ctx.strokeStyle = '#facc15';
    ctx.lineWidth = 3;
    ctx.beginPath(); ctx.moveTo(lx, 120); ctx.lineTo(lx, 165); ctx.stroke();
    ctx.fillStyle = '#fef08a';
    ctx.shadowColor = '#facc15';
    ctx.shadowBlur = 22;
    ctx.beginPath(); ctx.arc(lx, 172, 14, 0, Math.PI * 2); ctx.fill();
    ctx.shadowBlur = 0;
  });

  drawMarketShelf(ctx, W * 0.24, groundY, [
    ['🍪', '🎂', '🥧', '🍨'],
    ['🍖', '🍕', '🍣', '🥞'],
    ['☕', '🍝', '🥗', '🍯']
  ]);

  drawMarketShelf(ctx, W * 0.52, groundY, [
    ['🍓', '🍎', '🥕', '🍅'],
    ['🥛', '🥚', '🧀', '🍫'],
    ['🍗', '🐟', '🌾', '🌱']
  ]);

  const cashX = W * 0.74;
  ctx.fillStyle = '#065f46';
  ctx.strokeStyle = '#facc15';
  ctx.lineWidth = 2.5;
  ctx.beginPath();
  ctx.roundRect(cashX - 52, groundY - 82, 104, 82, 8);
  ctx.fill();
  ctx.stroke();

  ctx.fillStyle = '#facc15';
  ctx.beginPath();
  ctx.arc(cashX, groundY - 40, 18, 0, Math.PI * 2);
  ctx.fill();
  ctx.fillStyle = '#451a03';
  ctx.font = '900 18px Quicksand';
  ctx.textAlign = 'center';
  ctx.fillText('N', cashX, groundY - 34);
  ctx.textAlign = 'left';

  drawChristmasTree(ctx, W * 0.90, groundY, 1.22, false);
  drawGiftBox(ctx, W * 0.90 - 42, groundY, 30, 24, '#dc2626', '#facc15');
  drawGiftBox(ctx, W * 0.90 + 20, groundY, 26, 22, '#16a34a', '#ffffff');
  drawCandyCane(ctx, W * 0.82, groundY, 0.85);

  ctx.fillStyle = '#fef3c7';
  ctx.fillRect(0, groundY, W, H - groundY);
  ctx.fillStyle = '#dc2626';
  for (let fx = 0; fx < W; fx += 64) {
    ctx.fillRect(fx, groundY, 32, H - groundY);
  }
}

function drawMarketShelf(ctx, cx, groundY, rows) {
  const w = 185, h = 195;
  ctx.save();
  ctx.translate(cx - w / 2, groundY - h);

  ctx.fillStyle = '#78350f';
  ctx.strokeStyle = '#f59e0b';
  ctx.lineWidth = 3;
  ctx.beginPath();
  ctx.roundRect(0, 0, w, h, 10);
  ctx.fill();
  ctx.stroke();

  ctx.fillStyle = '#451a03';
  ctx.fillRect(8, 10, w - 16, h - 18);

  rows.forEach((items, rIdx) => {
    const sy = 56 + rIdx * 58;
    ctx.fillStyle = '#b45309';
    ctx.fillRect(6, sy, w - 12, 7);

    items.forEach((icon, cIdx) => {
      const ix = 22 + cIdx * 40;
      ctx.font = '26px sans-serif';
      ctx.fillText(icon, ix, sy - 6);
    });
  });

  ctx.restore();
}

// SCENE 5: WARDROBE & DRESSING ROOM
function drawWardrobeScene(groundY) {
  const grad = ctx.createLinearGradient(0, 0, 0, groundY);
  grad.addColorStop(0, '#4a044e');
  grad.addColorStop(0.55, '#701a75');
  grad.addColorStop(1, '#86198f');
  ctx.fillStyle = grad;
  ctx.fillRect(0, 0, W, groundY);

  drawFestiveStringLights(ctx, 24);

  const cabX = W * 0.25;
  ctx.fillStyle = '#78350f';
  ctx.strokeStyle = '#f59e0b';
  ctx.lineWidth = 3;
  ctx.beginPath();
  ctx.roundRect(cabX - 75, groundY - 210, 150, 210, 12);
  ctx.fill();
  ctx.stroke();
  ctx.beginPath();
  ctx.moveTo(cabX, groundY - 206); ctx.lineTo(cabX, groundY - 4);
  ctx.stroke();
  ctx.fillStyle = '#fde047';
  ctx.beginPath();
  ctx.arc(cabX - 12, groundY - 105, 5, 0, Math.PI * 2);
  ctx.arc(cabX + 12, groundY - 105, 5, 0, Math.PI * 2);
  ctx.fill();

  const mirX = W * 0.56;
  ctx.fillStyle = '#fef3c7';
  ctx.strokeStyle = '#f472b6';
  ctx.lineWidth = 4;
  ctx.beginPath();
  ctx.ellipse(mirX, groundY - 145, 48, 66, 0, 0, Math.PI * 2);
  ctx.fill();
  ctx.stroke();
  ctx.fillStyle = '#9d174d';
  ctx.beginPath();
  ctx.roundRect(mirX - 65, groundY - 70, 130, 70, 8);
  ctx.fill();
  ctx.font = '20px sans-serif';
  ctx.fillText('💄', mirX - 42, groundY - 74);
  ctx.fillText('💎', mirX + 6, groundY - 74);

  const rackX = W * 0.78;
  ctx.fillStyle = '#1e1b4b';
  ctx.strokeStyle = '#c084fc';
  ctx.lineWidth = 2.5;
  ctx.beginPath();
  ctx.roundRect(rackX - 55, groundY - 155, 110, 155, 10);
  ctx.fill();
  ctx.stroke();
  ctx.font = '24px sans-serif';
  ctx.fillText('🧊', rackX - 38, groundY - 115);
  ctx.fillText('🚀', rackX + 6, groundY - 115);
  ctx.fillText('📷', rackX - 38, groundY - 65);
  ctx.fillText('👒', rackX + 6, groundY - 65);

  drawChristmasTree(ctx, W * 0.92, groundY, 1.05, false);
  drawGiftBox(ctx, W * 0.92 - 35, groundY, 26, 22, '#f43f5e', '#fde047');

  ctx.fillStyle = '#500724';
  ctx.fillRect(0, groundY, W, H - groundY);
}

// SCENE 6: ARTEMIS II LAUNCHPAD
function drawArtemisLaunchpadScene(groundY) {
  const sky = ctx.createLinearGradient(0, 0, 0, groundY);
  sky.addColorStop(0, '#020617');
  sky.addColorStop(0.55, '#0f172a');
  sky.addColorStop(1, '#1e3a8a');
  ctx.fillStyle = sky;
  ctx.fillRect(0, 0, W, groundY);

  const now = Date.now() * 0.003;
  stars.forEach((st) => {
    ctx.fillStyle = `rgba(255, 255, 255, ${0.4 + 0.6 * Math.abs(Math.sin(now + st.twinkle))})`;
    ctx.beginPath();
    ctx.arc(st.x * W, st.y * groundY, st.r, 0, Math.PI * 2);
    ctx.fill();
  });

  ctx.save();
  ctx.fillStyle = '#2563eb';
  ctx.beginPath();
  ctx.arc(W * 0.82, 115, 34, 0, Math.PI * 2);
  ctx.fill();
  ctx.fillStyle = '#22c55e';
  ctx.beginPath();
  ctx.arc(W * 0.82 - 8, 108, 13, 0, Math.PI * 2);
  ctx.arc(W * 0.82 + 10, 122, 10, 0, Math.PI * 2);
  ctx.fill();
  ctx.restore();

  drawChristmasTree(ctx, W * 0.12, groundY, 1.1, true);
  drawGiftBox(ctx, W * 0.12 + 20, groundY, 26, 20, '#dc2626', '#facc15');

  const padX = W * 0.66;
  ctx.strokeStyle = '#64748b';
  ctx.lineWidth = 4;
  ctx.strokeRect(padX - 68, groundY - 235, 32, 235);
  for (let ty = groundY - 220; ty < groundY - 10; ty += 28) {
    ctx.beginPath();
    ctx.moveTo(padX - 68, ty); ctx.lineTo(padX - 36, ty + 28);
    ctx.stroke();
  }

  if (rocketAnim.active) {
    rocketAnim.yOffset += rocketAnim.vy;
    rocketAnim.vy += 0.35;
  }
  const ry = groundY - rocketAnim.yOffset;

  ctx.save();
  ctx.translate(padX, ry);

  if (rocketAnim.active) {
    ctx.fillStyle = '#f97316';
    ctx.beginPath();
    ctx.moveTo(-18, 0);
    ctx.lineTo(0, 58 + Math.random() * 24);
    ctx.lineTo(18, 0);
    ctx.closePath();
    ctx.fill();
    ctx.fillStyle = '#fde047';
    ctx.beginPath();
    ctx.moveTo(-9, 0);
    ctx.lineTo(0, 32 + Math.random() * 14);
    ctx.lineTo(9, 0);
    ctx.closePath();
    ctx.fill();
  }

  ctx.fillStyle = '#f8fafc';
  ctx.strokeStyle = '#334155';
  ctx.lineWidth = 2;
  ctx.fillRect(-26, -135, 10, 135);
  ctx.strokeRect(-26, -135, 10, 135);
  ctx.fillRect(16, -135, 10, 135);
  ctx.strokeRect(16, -135, 10, 135);

  ctx.fillStyle = '#ea580c';
  ctx.beginPath();
  ctx.roundRect(-14, -175, 28, 175, 5);
  ctx.fill();
  ctx.stroke();

  ctx.fillStyle = '#ffffff';
  ctx.beginPath();
  ctx.moveTo(-14, -175);
  ctx.lineTo(14, -175);
  ctx.lineTo(0, -218);
  ctx.closePath();
  ctx.fill();
  ctx.stroke();

  ctx.fillStyle = '#1d4ed8';
  ctx.fillRect(-12, -165, 24, 8);

  ctx.restore();

  ctx.fillStyle = '#334155';
  ctx.fillRect(padX - 85, groundY - 12, 170, 12);

  ctx.fillStyle = '#1e293b';
  ctx.fillRect(0, groundY, W, H - groundY);
  ctx.fillStyle = '#e2e8f0';
  ctx.fillRect(0, groundY, W, 6);
}

// SCENE 7: MOON SURFACE (Earth + Lander + Friendly Alien + Santa Booster Shop)
function drawMoonScene(groundY) {
  const spaceGrad = ctx.createLinearGradient(0, 0, 0, groundY);
  spaceGrad.addColorStop(0, '#01030a');
  spaceGrad.addColorStop(0.6, '#060c24');
  spaceGrad.addColorStop(1, '#111827');
  ctx.fillStyle = spaceGrad;
  ctx.fillRect(0, 0, W, groundY);

  const now = Date.now() * 0.003;
  stars.forEach((st) => {
    ctx.fillStyle = `rgba(255, 255, 255, ${0.45 + 0.55 * Math.abs(Math.sin(now + st.twinkle))})`;
    ctx.beginPath();
    ctx.arc(st.x * W, st.y * groundY, st.r, 0, Math.PI * 2);
    ctx.fill();
  });

  const ex = W * 0.76, ey = 128, er = 56;
  ctx.save();
  ctx.fillStyle = 'rgba(56, 189, 248, 0.22)';
  ctx.beginPath(); ctx.arc(ex, ey, er + 14, 0, Math.PI * 2); ctx.fill();

  const earthGrad = ctx.createRadialGradient(ex - 16, ey - 16, 8, ex, ey, er);
  earthGrad.addColorStop(0, '#60a5fa');
  earthGrad.addColorStop(0.7, '#1d4ed8');
  earthGrad.addColorStop(1, '#1e3a8a');
  ctx.fillStyle = earthGrad;
  ctx.beginPath(); ctx.arc(ex, ey, er, 0, Math.PI * 2); ctx.fill();

  ctx.fillStyle = '#22c55e';
  ctx.beginPath();
  ctx.ellipse(ex - 14, ey - 10, 18, 12, -0.3, 0, Math.PI * 2);
  ctx.ellipse(ex + 16, ey + 12, 15, 16, 0.4, 0, Math.PI * 2);
  ctx.fill();

  ctx.fillStyle = 'rgba(255,255,255,0.65)';
  ctx.beginPath();
  ctx.ellipse(ex - 4, ey - 24, 22, 5, 0.2, 0, Math.PI * 2);
  ctx.ellipse(ex + 6, ey + 26, 20, 4.5, -0.2, 0, Math.PI * 2);
  ctx.fill();
  ctx.restore();

  // Lunar Lander + Booster Part badge if bought
  const lx = W * 0.22;
  ctx.fillStyle = '#facc15';
  ctx.strokeStyle = '#475569';
  ctx.lineWidth = 2;
  ctx.beginPath();
  ctx.roundRect(lx - 28, groundY - 72, 56, 36, 6);
  ctx.fill();
  ctx.stroke();
  if (state.boosterParts > 0) {
    ctx.fillStyle = '#ea580c';
    ctx.fillRect(lx - 34, groundY - 40, 12, 34);
    ctx.fillRect(lx + 22, groundY - 40, 12, 34);
  }
  ctx.strokeStyle = '#cbd5e1';
  ctx.lineWidth = 3;
  ctx.beginPath();
  ctx.moveTo(lx - 24, groundY - 36); ctx.lineTo(lx - 42, groundY);
  ctx.moveTo(lx + 24, groundY - 36); ctx.lineTo(lx + 42, groundY);
  ctx.stroke();

  // Friendly Moon Alien (waving!)
  const ax = W * 0.48;
  const alienWave = Math.sin(now * 2.5) * 4;
  ctx.save();
  ctx.translate(ax, groundY);
  ctx.fillStyle = '#4ade80';
  ctx.strokeStyle = '#14532d';
  ctx.lineWidth = 2.4;
  ctx.beginPath();
  ctx.ellipse(0, -22, 11, 16, 0, 0, Math.PI * 2);
  ctx.fill(); ctx.stroke();
  ctx.beginPath();
  ctx.ellipse(0, -44, 16, 12, 0, 0, Math.PI * 2);
  ctx.fill(); ctx.stroke();
  // Antenna
  ctx.beginPath(); ctx.moveTo(0, -56); ctx.lineTo(0, -68); ctx.stroke();
  ctx.fillStyle = '#fde047';
  ctx.beginPath(); ctx.arc(0, -70, 4.5, 0, Math.PI * 2); ctx.fill();
  // Big cute alien eyes
  ctx.fillStyle = '#0f172a';
  ctx.beginPath();
  ctx.ellipse(-6, -44, 3.5, 5, -0.2, 0, Math.PI * 2);
  ctx.ellipse(6, -44, 3.5, 5, 0.2, 0, Math.PI * 2);
  ctx.fill();
  // Waving arm
  ctx.strokeStyle = '#4ade80';
  ctx.lineWidth = 4;
  ctx.beginPath(); ctx.moveTo(10, -28); ctx.lineTo(22, -40 + alienWave); ctx.stroke();
  ctx.restore();

  // Santa Claus selling Rocket Booster Parts on the Moon
  const sx = W * 0.64;
  ctx.save();
  ctx.translate(sx, groundY);
  ctx.fillStyle = '#dc2626';
  ctx.beginPath(); ctx.roundRect(-14, -44, 28, 34, 8); ctx.fill();
  ctx.fillStyle = '#fde68a';
  ctx.beginPath(); ctx.arc(0, -54, 12, 0, Math.PI * 2); ctx.fill();
  ctx.fillStyle = '#ffffff';
  ctx.beginPath(); ctx.arc(0, -48, 12, 0, Math.PI); ctx.fill();
  ctx.fillStyle = '#dc2626';
  ctx.beginPath(); ctx.moveTo(-12, -62); ctx.lineTo(12, -62); ctx.lineTo(0, -78); ctx.closePath(); ctx.fill();
  ctx.fillStyle = '#fde047';
  ctx.font = 'bold 10px Quicksand';
  ctx.textAlign = 'center';
  ctx.fillText('BOOSTER 10N', 0, -84);
  ctx.textAlign = 'left';
  ctx.restore();

  drawChristmasTree(ctx, W * 0.88, groundY, 1.05, false);
  drawGiftBox(ctx, W * 0.88 - 32, groundY, 24, 20, '#ef4444', '#fde047');

  const moonGrad = ctx.createLinearGradient(0, groundY, 0, H);
  moonGrad.addColorStop(0, '#94a3b8');
  moonGrad.addColorStop(1, '#475569');
  ctx.fillStyle = moonGrad;
  ctx.fillRect(0, groundY, W, H - groundY);

  [0.15, 0.38, 0.58, 0.82].forEach((cxRatio, idx) => {
    ctx.fillStyle = 'rgba(51, 65, 85, 0.45)';
    ctx.beginPath();
    ctx.ellipse(W * cxRatio, groundY + 18 + (idx % 2) * 14, 34, 9, 0, 0, Math.PI * 2);
    ctx.fill();
  });
}

function drawSnowflakes() {
  ctx.fillStyle = 'rgba(255, 255, 255, 0.85)';
  snowflakes.forEach((sf) => {
    ctx.beginPath();
    ctx.arc(sf.x, sf.y, sf.r, 0, Math.PI * 2);
    ctx.fill();
  });
}

/**
 * ============================================================================
 * 8. NÚT TƯƠNG TÁC KHI LẠI GẦN VẬT THỂ (TẮM BỌT, DỌN ĐỒ CHƠI, NGƯỜI NGOÀI
 *    HÀNH TINH, ÔNG GIÀ NOEL BÁN BOOSTER)
 * ============================================================================
 */
let currentProximityAction = null;
const proxContainer = document.getElementById('proximityActionContainer');
const proxBtn = document.getElementById('proximityActionBtn');
const proxIcon = document.getElementById('proxIcon');
const proxLabel = document.getElementById('proxLabel');

proxBtn.addEventListener('click', () => {
  if (currentProximityAction && typeof currentProximityAction.fn === 'function') {
			currentProximityAction.fn();
			}
			});

			function updateProximityInteraction(groundY) {
			if (state.isSleeping) {
			proxContainer.classList.add('hidden');
			currentProximityAction = null;
			return;
			}

			const sx = state.snoopy.x;
			let candidate = null;

			if (state.scene === 0) {
			if (fallenStar && fallenStar.state === 'landed' && Math.abs(sx - fallenStar.x) < 55) {
      candidate = {
        x: fallenStar.x,
        y: fallenStar.y - 45,
        icon: '🌟',
        label: 'Nhặt sao băng phóng pháo hoa (+5 Nola)',
        fn: () => triggerFallenStarLaunch()
      };
    } else if (Math.abs(sx - W * 0.12) < 62) {
      candidate = {
        x: W * 0.12,
        y: groundY - 175,
        icon: '🔔',
        label: 'Rung chuông nhận quà',
        fn: () => {
          if (state.bellCooldown > 0) {
            showToast(`⏳ Chuông đang ngân vang, đợi ${state.bellCooldown}s nữa nhé!`);
            return;
          }
          state.bellCooldown = 15;
          const giftCoins = 3 + Math.floor(Math.random() * 4);
          state.coins += giftCoins;
          state.happiness = Math.min(100, state.happiness + 8);
          state.snoopy.playAnimTimer = 50;
          audio.playSfx('bell');
          addExp(15);
          progressQuest('q_outdoor', 1);
          showToast(`🔔 Leng keng! Ông già Noel tặng +${giftCoins} Nola! (+15 EXP)`);
          updateHUD();
        }
      };
    } else if (Math.abs(sx - W * 0.36) < 58) {
      candidate = {
        x: W * 0.36,
        y: groundY - 82,
        icon: '🎆',
        label: 'Bắn pháo hoa',
        fn: () => launchFirework(W * 0.36, groundY)
      };
    } else if (Math.abs(sx - W * 0.50) < 58) {
      const stageLabels = ['Đắp đầu người tuyết', 'Đội mũ & quàng khăn', 'Chơi với Người tuyết'];
      candidate = {
        x: W * 0.50,
        y: groundY - 105,
        icon: '⛄',
        label: stageLabels[state.snowmanStage - 1],
        fn: () => {
          if (state.snowmanStage < 3) {
            state.snowmanStage += 1;
            showToast(`⛄ Tuyệt vời! Người tuyết đã nâng lên cấp ${state.snowmanStage}/3!`);
          } else {
            showToast('⛄ Snoopy nhảy múa vui vẻ quanh Người tuyết!');
          }
          state.happiness = Math.min(100, state.happiness + 9);
          state.snoopy.playAnimTimer = 55;
          audio.playSfx('jump');
          addExp(14);
          progressQuest('q_outdoor', 1);
          updateHUD();
        }
      };
    } else if (Math.abs(sx - W * 0.63) < 58) {
      candidate = {
        x: W * 0.63,
        y: groundY - 62,
        icon: '🛷',
        label: 'Lướt xe trượt tuyết',
        fn: () => {
          state.sledRideTimer = 140;
          state.snoopy.dir = 1;
          state.happiness = Math.min(100, state.happiness + 11);
          audio.playSfx('win');
          addExp(16);
          progressQuest('q_outdoor', 1);
          showToast('🛷 Vù vù! Snoopy lướt xe trượt tuyết Giáng sinh!');
          updateHUD();
        }
      };
    } else if (Math.abs(sx - W * 0.75) < 58) {
      candidate = {
        x: W * 0.75,
        y: groundY - 68,
        icon: '❄️',
        label: 'Ném cầu tuyết',
        fn: () => {
          audio.playSfx('throw');
          for (let k = 0; k < 4; k++) {
            outdoorSnowballs.push({
              x: sx,
              y: groundY - 50,
              vx: state.snoopy.dir * (6 + Math.random() * 4),
              vy: -5 - Math.random() * 3
            });
          }
          state.happiness = Math.min(100, state.happiness + 7);
          state.snoopy.playAnimTimer = 40;
          addExp(12);
          progressQuest('q_outdoor', 1);
          showToast('❄️ Bụp bụp! Snoopy ném cầu tuyết tung tóe!');
          updateHUD();
        }
      };
    }
  } else if (state.scene === 1) {
    if (Math.abs(sx - W * 0.22) < 75) {
      candidate = { x: W * 0.22, y: groundY - 82, icon: '🛁', label: 'Tắm bọt & chải lông', fn: () => groomSnoopy() };
    } else if (state.messyToys.length > 0 && Math.abs(sx - W * 0.60) < 95) {
      candidate = { x: W * 0.60, y: groundY - 75, icon: '📦', label: 'Dọn đồ chơi vào hộp', fn: () => tidyBedroomToys() };
    } else if (Math.abs(sx - W * 0.72) < 95) {
      candidate = { x: W * 0.72, y: groundY - 95, icon: '💤', label: 'Đi ngủ trên giường', fn: () => startSleeping() };
    }
  } else if (state.scene === 2) {
    if (Math.abs(sx - W * 0.18) < 68) {
      candidate = { x: W * 0.18, y: groundY - 230, icon: '🧊', label: 'Mở Tủ lạnh', fn: () => openKitchenModal() };
    } else if (Math.abs(sx - W * 0.42) < 82) {
      candidate = { x: W * 0.42, y: groundY - 160, icon: '🍳', label: 'Nấu ăn', fn: () => openKitchenModal() };
    } else if (Math.abs(sx - W * 0.68) < 88) {
      candidate = { x: W * 0.68, y: groundY - 115, icon: '🍽️', label: 'Ngồi Bàn Ăn (Góc cận)', fn: () => openDiningTableModal() };
    }
  } else if (state.scene === 3) {
    if (sx >= W * 0.18 && sx <= W * 0.78) {
			candidate = { x: sx, y: groundY - 115, icon: '🌱', label: 'Chăm sóc vườn', fn: () => openGardenModal() };
			}
			} else if (state.scene === 4) {
			if (Math.abs(sx - W * 0.24) < 95) {
      candidate = { x: W * 0.24, y: groundY - 210, icon: '🛍️', label: 'Xem kệ đồ ăn', fn: () => openShopModal() };
    } else if (Math.abs(sx - W * 0.52) < 95) {
      candidate = { x: W * 0.52, y: groundY - 210, icon: '🛒', label: 'Mua nguyên liệu', fn: () => openShopModal() };
    }
  } else if (state.scene === 5) {
    if (Math.abs(sx - W * 0.25) < 85) {
      candidate = { x: W * 0.25, y: groundY - 215, icon: '👔', label: 'Mở Tủ Đồ & Thay Đồ', fn: () => openWardrobeModal('outfits') };
    } else if (Math.abs(sx - W * 0.56) < 85) {
      candidate = { x: W * 0.56, y: groundY - 215, icon: '💄', label: 'Bàn Trang Điểm & Son', fn: () => openWardrobeModal('makeup') };
    } else if (Math.abs(sx - W * 0.78) < 85) {
      candidate = { x: W * 0.78, y: groundY - 165, icon: '💎', label: 'Shop Đồ Chơi & Trang Sức', fn: () => openStyleShopModal() };
    }
  } else if (state.scene === 6) {
    if (Math.abs(sx - W * 0.66) < 110) {
      candidate = { x: W * 0.66, y: groundY - 230, icon: '🚀', label: 'Phóng Tên Lửa Artemis II lên Mặt Trăng!', fn: () => launchArtemisToMoon() };
    }
  } else if (state.scene === 7) {
    if (Math.abs(sx - W * 0.48) < 75) {
      candidate = {
        x: W * 0.48,
        y: groundY - 95,
        icon: '👽',
        label: 'Trò chuyện với Người Ngoài Hành Tinh (+3 Nola)',
        fn: () => {
          state.coins += 3;
          state.happiness = Math.min(100, state.happiness + 10);
          state.snoopy.playAnimTimer = 45;
          audio.playSfx('win');
          addExp(15);
          showToast('👽 "Zorblax chào Snoopy!" Người ngoài hành tinh tặng +3 Nola!');
          updateHUD();
        }
      };
    } else if (Math.abs(sx - W * 0.64) < 75) {
      candidate = {
        x: W * 0.64,
        y: groundY - 105,
        icon: '🎅',
        label: state.boosterParts > 0 ? 'Đã có Tầng đẩy Booster!' : 'Mua Tầng đẩy Booster về Trái Đất (10 Nola)',
        fn: () => buyMoonBooster()
      };
    } else if (Math.abs(sx - W * 0.22) < 95) {
      candidate = { x: W * 0.22, y: groundY - 95, icon: '🌍', label: 'Bay Tên Lửa Về Trái Đất', fn: () => returnFromMoonToEarth() };
    }
  }

  if (candidate) {
    currentProximityAction = candidate;
    proxIcon.textContent = candidate.icon;
    proxLabel.textContent = candidate.label;
    proxContainer.style.left = Math.max(105, Math.min(W - 105, candidate.x)) + 'px';
    proxContainer.style.top = Math.max(95, candidate.y) + 'px';
    proxContainer.classList.remove('hidden');
  } else {
    currentProximityAction = null;
    proxContainer.classList.add('hidden');
  }
}

function tidyBedroomToys() {
  if (state.messyToys.length === 0) return;
  state.messyToys = [];
  state.toyBoxFull = true;
  state.happiness = Math.min(100, state.happiness + 8);
  state.snoopy.playAnimTimer = 45;
  audio.playSfx('win');
  addExp(15);
  showToast('📦 Snoopy đã dọn gọn đồ chơi vào hộp rồi! Phòng ngủ ngăn nắp hẳn!');
  updateHUD();
}

function buyMoonBooster() {
  if (state.boosterParts > 0) {
    showToast('🚀 Bạn đã có Tầng đẩy Booster rồi! Lại tàu đổ bộ để bay về Trái Đất nhé!');
    return;
  }
  if (state.coins < 10) {
    showToast('❌ Cần 10 Nola để mua Tầng đẩy Booster từ Ông già Noel!');
    return;
  }
  state.coins -= 10;
  state.boosterParts = 1;
  audio.playSfx('coin');
  addExp(20);
  showToast('🎅 Đã mua Tầng đẩy Booster! Giờ có thể bay về Trái Đất rồi!');
  updateHUD();
}

function groomSnoopy() {
  if (state.isSleeping) {
    showToast('💤 Snoopy đang ngủ ngon lành!');
    return;
  }
  if (state.scene !== 1) switchScene(1);
  state.snoopy.x = W * 0.22;
  state.bathAnimTimer = 95;
  state.cleanliness = Math.min(100, state.cleanliness + 35);
  state.muddy = false;
  state.happiness = Math.min(100, state.happiness + 10);
  state.snoopy.playAnimTimer = 60;
  audio.playSfx('bell');
  addExp(15);
  spawnHearts(state.snoopy.x, getGroundY() - 90, '🛁');
  showToast('🛁 Snoopy tắm bọt & chải lông thơm tho sạch bong (+35% Sạch sẽ, +15 EXP)!');
  updateHUD();
}

/**
 * ============================================================================
 * 9. PHÒNG THAY ĐỒ, TRANG ĐIỂM (BẢNG MÀU) & CỬA HÀNG ĐỒ CHƠI / TRANG SỨC
 * ============================================================================
 */
let currentWardrobeTab = 'outfits';
let previewRafId = null;

function openWardrobeModal(tab = null) {
  if (tab) currentWardrobeTab = tab;
  switchWardrobeTab(currentWardrobeTab);
  openModal('wardrobeModal');
  if (previewRafId) cancelAnimationFrame(previewRafId);
  drawWardrobePreviewLoop();
}

function switchWardrobeTab(tab) {
  currentWardrobeTab = tab;
  ['outfits', 'accessories', 'makeup'].forEach(t => {
    const el = document.getElementById('wTab_' + t);
    if (t === tab) {
      el.className = 'flex-1 py-1.5 rounded-xl text-xs font-extrabold bg-fuchsia-600 text-white';
    } else {
      el.className = 'flex-1 py-1.5 rounded-xl text-xs font-extrabold bg-slate-700 text-slate-200';
    }
  });
  renderWardrobeTabContent();
}

function renderWardrobeTabContent() {
  const area = document.getElementById('wardrobeContentArea');

  if (currentWardrobeTab === 'outfits') {
    area.innerHTML = `
      <div class="text-xs font-extrabold text-fuchsia-300 mb-1.5">Chọn trang phục cho Snoopy (Vest, Đầm, Áo dài, Quần, Phi hành gia NASA):</div>
			<div class="grid grid-cols-2 sm:grid-cols-3 gap-2">
				${OUTFITS.map(o => {
				const owned = state.ownedOutfits.includes(o.id);
				const active = state.equippedOutfit === o.id;
				return `
				<button onclick="selectOutfit('${o.id}')" class="p-2.5 rounded-2xl border text-left transition flex flex-col justify-between ${active ? 'bg-fuchsia-600/35 border-fuchsia-300 ring-2 ring-fuchsia-400' : (owned ? 'bg-slate-900/90 hover:bg-slate-800 border-slate-600' : 'bg-slate-900/50 border-slate-700 opacity-85')}">
					<div class="flex items-center gap-2">
						<span class="text-2xl">${o.icon}</span>
						<div class="leading-tight">
							<div class="text-xs font-extrabold text-white">${o.name}</div>
							<div class="text-[10px] ${active ? 'text-amber-300 font-bold' : (owned ? 'text-emerald-300' : 'text-amber-300')}">
								${active ? '✓ Đang mặc' : (owned ? 'Bấm để mặc' : `Mua ${o.price} Nola`)}
							</div>
						</div>
					</div>
				</button>
				`;
				}).join('')}
			</div>
			`;
			} else if (currentWardrobeTab === 'accessories') {
			area.innerHTML = `
			<div class="text-xs font-extrabold text-amber-300 mb-1.5">Chọn Nón lá, Nón Noel, Nơ, Cà vạt, Trang sức & Đồ chơi:</div>
			<div class="grid grid-cols-2 sm:grid-cols-3 gap-2">
				${ACCESSORIES.map(a => {
				const owned = state.ownedAccessories.includes(a.id);
				const active = state.equippedAccessory === a.id;
				return `
				<button onclick="selectAccessory('${a.id}')" class="p-2.5 rounded-2xl border text-left transition flex flex-col justify-between ${active ? 'bg-amber-500/30 border-amber-300 ring-2 ring-amber-400' : (owned ? 'bg-slate-900/90 hover:bg-slate-800 border-slate-600' : 'bg-slate-900/50 border-slate-700 opacity-85')}">
					<div class="flex items-center gap-2">
						<span class="text-2xl">${a.icon}</span>
						<div class="leading-tight">
							<div class="text-xs font-extrabold text-white">${a.name}</div>
							<div class="text-[10px] ${active ? 'text-amber-300 font-bold' : (owned ? 'text-emerald-300' : 'text-amber-300')}">
								${active ? '✓ Đang dùng' : (owned ? 'Bấm để đeo/cầm' : `Mua ${a.price} Nola`)}
							</div>
						</div>
					</div>
				</button>
				`;
				}).join('')}
			</div>
			`;
			} else {
			area.innerHTML = `
			<div class="text-xs font-extrabold text-pink-300 mb-1.5">Bảng Màu Trang Điểm & Son Môi (Đỏ, Vàng, Xanh, Tím • Sáng / Tối / Ấm / Lạnh):</div>
			<div class="grid grid-cols-2 sm:grid-cols-3 gap-2">
				${MAKEUP_COLORS.map(m => {
				const owned = state.ownedMakeup.includes(m.id);
				const active = state.equippedMakeup === m.id;
				return `
				<button onclick="selectMakeup('${m.id}')" class="p-2.5 rounded-2xl border text-left transition flex items-center gap-2.5 ${active ? 'bg-pink-600/35 border-pink-300 ring-2 ring-pink-400' : 'bg-slate-900/90 hover:bg-slate-800 border-slate-600'}">
					<span class="w-7 h-7 rounded-full border-2 border-white/80 shrink-0 flex items-center justify-center text-[10px] font-black" style="background: ${m.hex || '#334155'}">
						${m.hex ? '' : '✕'}
					</span>
					<div class="leading-tight">
						<div class="text-xs font-extrabold text-white">${m.name}</div>
						<div class="text-[10px] text-slate-300">${m.group}</div>
						<div class="text-[10px] ${active ? 'text-amber-300 font-bold' : (owned ? 'text-emerald-300' : 'text-amber-300')}">
							${active ? '✓ Đang dùng' : (owned ? 'Bấm để thoa' : `Mua ${m.price} Nola`)}
						</div>
					</div>
				</button>
				`;
				}).join('')}
			</div>
			`;
			}
			}

			function selectOutfit(id) {
			const item = OUTFITS.find(o => o.id === id);
			if (!item) return;
			if (!state.ownedOutfits.includes(id)) {
			if (state.coins < item.price) {
      showToast(`❌ Cần ${item.price} Nola để mua ${item.name}!`);
      return;
    }
    state.coins -= item.price;
    state.ownedOutfits.push(id);
    audio.playSfx('coin');
    showToast(`🛍️ Đã mua ${item.name}!`);
  } else {
    audio.playSfx('jump');
  }
  state.equippedOutfit = id;
  state.happiness = Math.min(100, state.happiness + 4);
  addExp(6);
  updateHUD();
  renderWardrobeTabContent();
}

function selectAccessory(id) {
  const item = ACCESSORIES.find(a => a.id === id);
  if (!item) return;
  if (!state.ownedAccessories.includes(id)) {
    if (state.coins < item.price) {
      showToast(`❌ Cần ${item.price} Nola để mua ${item.name}!`);
      return;
    }
    state.coins -= item.price;
    state.ownedAccessories.push(id);
    audio.playSfx('coin');
    showToast(`🛍️ Đã mua ${item.name}!`);
  } else {
    audio.playSfx('jump');
  }
  state.equippedAccessory = id;
  state.happiness = Math.min(100, state.happiness + 4);
  addExp(6);
  updateHUD();
  renderWardrobeTabContent();
}

function selectMakeup(id) {
  const item = MAKEUP_COLORS.find(m => m.id === id);
  if (!item) return;
  if (!state.ownedMakeup.includes(id)) {
    if (state.coins < item.price) {
      showToast(`❌ Cần ${item.price} Nola để mua màu ${item.name}!`);
      return;
    }
    state.coins -= item.price;
    state.ownedMakeup.push(id);
    audio.playSfx('coin');
    showToast(`💄 Đã mua màu trang điểm ${item.name}!`);
  } else {
    audio.playSfx('jump');
  }
  state.equippedMakeup = id;
  addExp(5);
  updateHUD();
  renderWardrobeTabContent();
}

function clearOutfit() {
  state.equippedOutfit = 'none';
  state.equippedAccessory = 'none';
  renderWardrobeTabContent();
}

function clearMakeup() {
  state.equippedMakeup = 'none';
  renderWardrobeTabContent();
}

function randomizeStyle() {
  const ownedO = OUTFITS.filter(o => state.ownedOutfits.includes(o.id));
  const ownedA = ACCESSORIES.filter(a => state.ownedAccessories.includes(a.id));
  const ownedM = MAKEUP_COLORS.filter(m => state.ownedMakeup.includes(m.id));
  if (ownedO.length) state.equippedOutfit = ownedO[Math.floor(Math.random() * ownedO.length)].id;
  if (ownedA.length) state.equippedAccessory = ownedA[Math.floor(Math.random() * ownedA.length)].id;
  if (ownedM.length) state.equippedMakeup = ownedM[Math.floor(Math.random() * ownedM.length)].id;
  audio.playSfx('win');
  renderWardrobeTabContent();
}

function drawWardrobePreviewLoop() {
  const modal = document.getElementById('wardrobeModal');
  if (modal.classList.contains('hidden')) {
    previewRafId = null;
    return;
  }
  const pCanvas = document.getElementById('wardrobePreviewCanvas');
  const pCtx = pCanvas.getContext('2d');
  pCtx.clearRect(0, 0, pCanvas.width, pCanvas.height);

  pCtx.fillStyle = '#312e81';
  pCtx.fillRect(0, pCanvas.height - 32, pCanvas.width, 32);

  const mockSnoopy = {
    x: pCanvas.width / 2,
    y: 0,
    dir: 1,
    isMoving: false,
    walkFrame: 0,
    cookAnimTimer: 0,
    farmAnimTimer: 0,
    playAnimTimer: 20,
    cryAnimTimer: 0,
    bonkAnimTimer: 0
  };
  drawSnoopy(pCtx, pCanvas.width / 2, pCanvas.height - 32, mockSnoopy);
  previewRafId = requestAnimationFrame(drawWardrobePreviewLoop);
}

function openStyleShopModal() {
  document.getElementById('styleShopCoinText').textContent = state.coins;
  const body = document.getElementById('styleShopBody');

  const toyItems = ACCESSORIES.filter(a => a.cat === 'toy' || a.cat === 'jewelry' || a.cat === 'hat');
  const outfitItems = OUTFITS.filter(o => o.price > 0);

  body.innerHTML = `
    <div>
				<h3 class="text-sm font-extrabold text-amber-300 mb-2">🎅 Ông Già Noel — Linh Kiện Tên Lửa Về Trái Đất</h3>
				<div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
					<div class="bg-slate-800/90 border border-amber-400/50 rounded-2xl p-3 flex items-center justify-between">
						<div class="flex items-center gap-2.5">
							<span class="text-3xl">🚀</span>
							<div>
								<div class="text-xs font-extrabold text-white">Tầng Đẩy Booster Artemis</div>
								<div class="text-[11px] text-slate-300">
									Đang có: <b class="text-emerald-300">${state.boosterParts}</b> tầng đẩy
								</div>
							</div>
						</div>
						<button onclick="buyMoonBooster(); openStyleShopModal();" class="bg-amber-400 hover:bg-amber-300 text-slate-950 px-3 py-1.5 rounded-xl text-xs font-extrabold">Mua 10N</button>
					</div>
				</div>
			</div>

			<div>
				<h3 class="text-sm font-extrabold text-sky-300 mb-2">🧸 Đồ Chơi, Trang Sức & Nón (Rubik, Máy ảnh, Tên lửa đồ chơi, Nón lá)</h3>
				<div class="grid grid-cols-2 sm:grid-cols-4 gap-2.5">
					${toyItems.map(t => {
					const owned = state.ownedAccessories.includes(t.id);
					return `
					<div class="bg-slate-800/90 border border-slate-700 rounded-2xl p-2.5 flex flex-col justify-between">
						<div class="flex items-center gap-2">
							<span class="text-2xl">${t.icon}</span>
							<div class="text-xs font-extrabold text-white leading-tight">${t.name}</div>
						</div>
						<button onclick="selectAccessory('${t.id}'); openStyleShopModal();" class="mt-2 w-full py-1.5 rounded-xl text-xs font-extrabold ${owned ? 'bg-emerald-700 text-emerald-100' : 'bg-amber-400 hover:bg-amber-300 text-slate-950'}">
							${owned ? '✓ Đã sở hữu' : `Mua ${t.price} Nola`}
						</button>
					</div>
					`;
					}).join('')}
				</div>
			</div>

			<div>
				<h3 class="text-sm font-extrabold text-fuchsia-300 mb-2">👔 Bộ Sưu Tập Trang Phục (Vest, Đầm, Áo Dài, Quần & NASA)</h3>
				<div class="grid grid-cols-2 sm:grid-cols-4 gap-2.5">
					${outfitItems.map(o => {
					const owned = state.ownedOutfits.includes(o.id);
					return `
					<div class="bg-slate-800/90 border border-slate-700 rounded-2xl p-2.5 flex flex-col justify-between">
						<div class="flex items-center gap-2">
							<span class="text-2xl">${o.icon}</span>
							<div class="text-xs font-extrabold text-white leading-tight">${o.name}</div>
						</div>
						<button onclick="selectOutfit('${o.id}'); openStyleShopModal();" class="mt-2 w-full py-1.5 rounded-xl text-xs font-extrabold ${owned ? 'bg-emerald-700 text-emerald-100' : 'bg-fuchsia-500 hover:bg-fuchsia-400 text-white'}">
							${owned ? '✓ Đã sở hữu' : `Mua ${o.price} Nola`}
						</button>
					</div>
					`;
					}).join('')}
				</div>
			</div>
			`;
			openModal('styleShopModal');
			}

			/**
			* ============================================================================
			* 10. ĐIỀU KHIỂN DI CHUYỂN (A, S, D/B), NHẢY & CHẠM VÀO SNOOPY
			* ============================================================================
			*/
			const keys = {};
			window.addEventListener('keydown', (e) => {
			const k = e.key.toLowerCase();
			keys[k] = true;
			if (k === 's' || k === ' ') {
			if (document.querySelectorAll('.fixed:not(.hidden) #kitchenModal, .fixed:not(.hidden) #shopModal, .fixed:not(.hidden) #gardenModal, .fixed:not(.hidden) #questModal, .fixed:not(.hidden) #minigameModal, .fixed:not(.hidden) #diningModal, .fixed:not(.hidden) #wardrobeModal, .fixed:not(.hidden) #styleShopModal, .fixed:not(.hidden) #accountModal').length === 0) {
			e.preventDefault();
			triggerJump();
			}
			}
			});
			window.addEventListener('keyup', (e) => {
			keys[e.key.toLowerCase()] = false;
			});

			function bindHoldButton(id, keyName) {
			const btn = document.getElementById(id);
			btn.addEventListener('pointerdown', (e) => { e.preventDefault(); keys[keyName] = true; });
			btn.addEventListener('pointerup', () => { keys[keyName] = false; });
			btn.addEventListener('pointerleave', () => { keys[keyName] = false; });
			btn.addEventListener('pointercancel', () => { keys[keyName] = false; });
			}
			bindHoldButton('btnTouchLeft', 'a');
			bindHoldButton('btnTouchRight', 'd');
			document.getElementById('btnTouchJump').addEventListener('pointerdown', (e) => {
			e.preventDefault();
			triggerJump();
			});

			function triggerJump() {
			if (state.isSleeping || state.rocketLaunching) return;
			if (state.snoopy.y <= 0.5) {
			state.snoopy.vy = 11.5;
			audio.playSfx('jump');
			}
			}

			// Tapping Snoopy's head/body triggers a cute bonk/reaction + hearts!
			canvas.addEventListener('pointerdown', (e) => {
			if (state.isSleeping || state.rocketLaunching) return;
			const rect = canvas.getBoundingClientRect();
			const cx = e.clientX - rect.left;
			const cy = e.clientY - rect.top;
			const groundY = getGroundY();

			const sx = state.snoopy.x;
			const sy = groundY - state.snoopy.y;
			if (Math.abs(cx - sx) < 42 && cy < groundY + 10 && cy > sy - 135) {
			state.snoopy.bonkAnimTimer = 28;
			state.snoopy.vy = 7.5;
			state.happiness = Math.min(100, state.happiness + 3);
			audio.playSfx('bonk');
			spawnHearts(sx, sy - 95, '💫');
			updateHUD();
			return;
			}

			if (state.scene === 0 && fallenStar && fallenStar.state === 'landed') {
			const starY = fallenStar.y + Math.sin(fallenStar.bobPhase) * 4;
			if (Math.hypot(cx - fallenStar.x, cy - starY) < 42) {
      triggerFallenStarLaunch();
      return;
    }
  }

  state.snoopy.targetX = Math.max(48, Math.min(W - 48, cx));
});

function updateSnoopyPhysics() {
  const s = state.snoopy;
  const groundY = getGroundY();

  if (state.sledRideTimer > 0) {
    state.sledRideTimer--;
    s.isMoving = true;
    s.dir = 1;
    s.x += 6.2;
    s.walkFrame += 0.25;
    if (s.x > W + 40) {
      s.x = -40;
      switchScene((state.scene + 1) % TOTAL_SCENES);
    }
    return;
  }

  if (state.isSleeping || state.rocketLaunching) {
    s.isMoving = false;
    return;
  }

  let moveDir = 0;
  if (keys['a'] || keys['arrowleft']) moveDir -= 1;
  if (keys['d'] || keys['b'] || keys['arrowright']) moveDir += 1;

  const speed = (state.scene === 7) ? 3.4 : 4.6;

  if (moveDir !== 0) {
    s.targetX = null;
    s.dir = moveDir;
    s.x += moveDir * speed;
    s.isMoving = true;
    s.walkFrame += 0.18;
  } else if (s.targetX !== null) {
    const diff = s.targetX - s.x;
    if (Math.abs(diff) > 4) {
      s.dir = diff > 0 ? 1 : -1;
      s.x += s.dir * Math.min(speed, Math.abs(diff));
      s.isMoving = true;
      s.walkFrame += 0.18;
    } else {
      s.targetX = null;
      s.isMoving = false;
    }
  } else {
    s.isMoving = false;
  }

  // Stepping in garden mud puddles can smudge Snoopy!
  if (state.scene === 3 && s.isMoving) {
			const onPuddle = Math.abs(s.x - W * 0.34) < 34 || Math.abs(s.x - W * 0.62) < 38;
    if (onPuddle && Math.random() < 0.03 && !state.muddy) {
			state.muddy = true;
			state.cleanliness = Math.max(25, state.cleanliness - 22);
			showToast('🟤 Úi! Snoopy bước trúng vũng bùn trong vườn rồi! Hãy tắm bọt nhé!');
			updateHUD();
			}
			}

			if (s.x < 22) {
    const prevScene = (state.scene - 1 + TOTAL_SCENES) % TOTAL_SCENES;
    switchScene(prevScene);
    s.x = W - 42;
  } else if (s.x > W - 22) {
    const nextScene = (state.scene + 1) % TOTAL_SCENES;
    switchScene(nextScene);
    s.x = 42;
  }

  const gravity = (state.scene === 7) ? 0.32 : 0.56;
  if (s.y > 0 || s.vy > 0) {
    s.y += s.vy;
    s.vy -= gravity;
    if (s.y <= 0) {
			s.y = 0;
			s.vy = 0;
			}
			}

			if (s.cookAnimTimer > 0) s.cookAnimTimer--;
			if (s.farmAnimTimer > 0) s.farmAnimTimer--;
			if (s.playAnimTimer > 0) s.playAnimTimer--;
			if (s.cryAnimTimer > 0) s.cryAnimTimer--;
			if (s.bonkAnimTimer > 0) s.bonkAnimTimer--;
			if (state.bathAnimTimer > 0) state.bathAnimTimer--;

			for (let i = s.heartParticles.length - 1; i >= 0; i--) {
			const p = s.heartParticles[i];
			p.y -= 1.1;
			p.alpha -= 0.02;
			if (p.alpha <= 0) s.heartParticles.splice(i, 1);
			}
			}

			function switchScene(idx) {
			state.scene = idx;
			state.snoopy.targetX = null;
			if (idx === 1 && state.toyBoxFull) {
			// Occasional toy drops out when entering bedroom
			if (Math.random() < 0.35) {
      state.messyToys.push({ icon: '🧊', xRatio: 0.58, yOff: -8 });
      state.toyBoxFull = false;
    }
  }
  if (idx === 0 && !fallenStar) {
			fallenStarSpawnTimer = Math.min(fallenStarSpawnTimer, 4);
			}
			for (let i = 0; i < TOTAL_SCENES; i++) {
    const btn = document.getElementById('navScene' + i);
    if (!btn) continue;
    if (i === idx) {
      btn.className = 'scene-btn btn-festive w-full px-2 py-1 rounded-xl text-[11px] sm:text-xs font-bold flex items-center gap-1.5 border border-emerald-400 bg-emerald-600/85 text-white shadow cursor-pointer';
    } else {
      btn.className = 'scene-btn btn-festive w-full px-2 py-1 rounded-xl text-[11px] sm:text-xs font-bold flex items-center gap-1.5 border border-transparent text-slate-300 hover:bg-slate-800 cursor-pointer';
    }
  }
  updateContextAreaButton();
}

/**
 * ============================================================================
 * 11. NGỦ, THỜI GIAN, TIẾNG SNOOPY KÊU ĐÓI, TUỔI (1 -> 101) & NHIỆM VỤ
 * ============================================================================
 */
function toggleSleepState() {
  if (state.isSleeping) wakeUpSnoopy();
  else startSleeping();
}

function startSleeping() {
  if (state.scene !== 1) switchScene(1);
  state.isSleeping = true;
  state.snoopy.x = W * 0.72;
  state.snoopy.targetX = null;
  document.getElementById('btnSleepToggle').innerHTML = '<span>☀️</span><span>Thức dậy</span>';
			updateContextAreaButton();
			showToast('💤 Snoopy đang ngủ ngon lành... Năng lượng hồi phục nhanh!');
			}

			function wakeUpSnoopy() {
			state.isSleeping = false;
			document.getElementById('btnSleepToggle').innerHTML = '<span>💤</span><span>Đi ngủ</span>';
			updateContextAreaButton();
			showToast('☀️ Chào buổi sáng! Snoopy đã thức dậy tràn đầy năng lượng!');
			updateHUD();
			}

			function addExp(amount) {
			state.exp += amount;
			while (state.exp >= state.expToNext && state.age < state.maxAge) {
    state.exp -= state.expToNext;
    state.age += 1;
    state.expToNext = Math.round(state.expToNext * 1.06);
    state.coins += 5;
    audio.playSfx('win');
    spawnHearts(state.snoopy.x, getGroundY() - 90, '🎉');
    showToast(`🎂 Chúc mừng! Snoopy lên ${state.age} Tuổi! +5 Nola!`);
  }
  if (state.age >= state.maxAge) {
    state.age = state.maxAge;
    state.exp = Math.min(state.exp, state.expToNext);
  }
  updateHUD();
}

function spawnHearts(x, y, icon = '❤️') {
  for (let i = 0; i < 6; i++) {
    state.snoopy.heartParticles.push({
      x: x + (Math.random() - 0.5) * 40,
      y: y + (Math.random() - 0.5) * 20,
      alpha: 1,
      icon
    });
  }
}

setInterval(() => {
  const timeStep = state.fastTime ? 15 : 2;
  state.gameMinutes += timeStep;
  if (state.gameMinutes >= 24 * 60) {
    state.gameMinutes -= 24 * 60;
    state.day += 1;
    saveAccountProgress(false);
  }

  if (state.isSleeping) {
    state.energy = Math.min(100, state.energy + (state.fastTime ? 8 : 3));
    state.hunger = Math.max(0, state.hunger - 0.4);
    if (state.energy >= 100) wakeUpSnoopy();
  } else {
    state.hunger = Math.max(0, state.hunger - 0.55);
    state.energy = Math.max(0, state.energy - 0.35);
    if (state.hunger < 25 || state.energy < 20) {
      state.happiness = Math.max(0, state.happiness - 0.5);
    }
    if (state.hunger <= 30 && state.hungryCryCooldown <= 0) {
			state.hungryCryCooldown = 14;
			state.snoopy.cryAnimTimer = 45;
			audio.playHungryCry();
			spawnHearts(state.snoopy.x, getGroundY() - 95, '🍗');
			}
			}

			if (state.bellCooldown > 0) state.bellCooldown = Math.max(0, state.bellCooldown - 1);
			if (state.hungryCryCooldown > 0) state.hungryCryCooldown = Math.max(0, state.hungryCryCooldown - 1);
			if (state.giftCooldown > 0) {
			state.giftCooldown = Math.max(0, state.giftCooldown - 1);
			if (state.giftCooldown === 0) {
			document.getElementById('giftReadyDot').classList.remove('hidden');
			}
			}

			if (!fallenStar) {
			fallenStarSpawnTimer -= 1;
			if (fallenStarSpawnTimer <= 0) {
			fallenStarSpawnTimer = 22 + Math.floor(Math.random() * 14);
			spawnFallenStarOutdoors();
			}
			}

			let grewAny = false;
			state.plots.forEach((p) => {
			if (p.crop && p.progress < 100) {
      const rate = p.watered ? 12 : 5;
      p.progress = Math.min(100, p.progress + rate);
      grewAny = true;
    }
  });
  if (grewAny && !document.getElementById('gardenModal').classList.contains('hidden')) {
			renderGardenModal();
			}

			updateHUD();
			}, 1000);

			document.getElementById('btnFastTime').addEventListener('click', () => {
			state.fastTime = !state.fastTime;
			showToast(state.fastTime ? '⏩ Đang tua nhanh thời gian!' : '⏱️ Thời gian trở lại bình thường.');
			});

			function updateHUD() {
			document.getElementById('ageDisplay').textContent = `${state.age} Tuổi`;
			const expPct = Math.min(100, Math.round((state.exp / state.expToNext) * 100));
			document.getElementById('expBar').style.width = expPct + '%';
			document.getElementById('expText').textContent = `${state.exp}/${state.expToNext}`;

			const h = Math.round(state.hunger);
			const e = Math.round(state.energy);
			const hp = Math.round(state.happiness);
			const cl = Math.round(state.cleanliness);

			document.getElementById('hungerVal').textContent = h + '%';
			document.getElementById('hungerBar').style.width = h + '%';
			document.getElementById('energyVal').textContent = e + '%';
			document.getElementById('energyBar').style.width = e + '%';
			document.getElementById('happyVal').textContent = hp + '%';
			document.getElementById('happyBar').style.width = hp + '%';
			document.getElementById('cleanVal').textContent = cl + '%';
			document.getElementById('cleanBar').style.width = cl + '%';

			document.getElementById('coinDisplay').textContent = state.coins;
			document.getElementById('foodCountBadge').textContent = state.cookedTray.length;

			const hrs = Math.floor(state.gameMinutes / 60) % 24;
			const mins = state.gameMinutes % 60;
			document.getElementById('clockTime').textContent = `${String(hrs).padStart(2, '0')}:${String(mins).padStart(2, '0')}`;
			document.getElementById('dayDisplay').textContent = `Ngày ${state.day}`;
			document.getElementById('clockIcon').textContent = (hrs >= 6 && hrs < 18) ? '☀️' : '🌙';

  document.getElementById('hungerAlertBanner').classList.toggle('hidden', !(h <= 30 && !state.isSleeping));
			const isNightTime = (hrs >= 21 || hrs < 6);
  document.getElementById('sleepAlertBanner').classList.toggle('hidden', !((isNightTime || e <= 25) && !state.isSleeping));
			}

			/**
			* ============================================================================
			* 12. NHÀ BẾP, SIÊU THỊ, KHU VƯỜN & NHIỆM VỤ
			* ============================================================================
			*/
			function openKitchenModal() {
			if (state.isSleeping) {
			showToast('💤 Snoopy đang ngủ! Hãy đánh thức Snoopy trước nhé.');
			return;
			}
			renderKitchenModal();
			openModal('kitchenModal');
			}

			function renderKitchenModal() {
			const fridgeGrid = document.getElementById('fridgeGrid');
			fridgeGrid.innerHTML = Object.keys(INGREDIENTS).map(key => {
			const ing = INGREDIENTS[key];
			const cnt = state.fridge[key] || 0;
			return `
			<div class="bg-slate-900/90 border ${cnt > 0 ? 'border-sky-500/40' : 'border-slate-700 opacity-60'} rounded-xl p-2 flex flex-col items-center text-center">
				<span class="text-2xl">${ing.icon}</span>
				<span class="text-[11px] font-bold text-slate-200 mt-0.5">${ing.name}</span>
				<span class="text-xs font-extrabold ${cnt > 0 ? 'text-sky-300' : 'text-rose-400'}">x${cnt}</span>
			</div>
			`;
			}).join('');

			const recipeList = document.getElementById('recipeList');
			recipeList.innerHTML = RECIPES.map(rec => {
			const canCook = Object.entries(rec.req).every(([ingKey, need]) => (state.fridge[ingKey] || 0) >= need);
			const reqBadges = Object.entries(rec.req).map(([ingKey, need]) => {
			const ing = INGREDIENTS[ingKey];
			const have = state.fridge[ingKey] || 0;
			return `<span class="text-[10px] px-1.5 py-0.5 rounded ${have >= need ? 'bg-emerald-900/80 text-emerald-200' : 'bg-rose-950/90 text-rose-300'}">${ing.icon}${have}/${need}</span>`;
			}).join(' ');

			return `
			<div class="bg-slate-900/90 border border-slate-700 rounded-2xl p-2.5 flex flex-col justify-between gap-2">
				<div class="flex items-start gap-2">
					<span class="text-2xl">${rec.icon}</span>
					<div class="flex-1 min-w-0">
						<div class="text-xs font-extrabold text-amber-200 truncate">${rec.name}</div>
						<div class="text-[10px] text-slate-400">+${rec.hunger} No • +${rec.happy} Vui • +${rec.exp} EXP</div>
						<div class="flex flex-wrap gap-1 mt-1">${reqBadges}</div>
					</div>
				</div>
				<button
				  onclick="cookRecipe('${rec.id}')"
					canCook="" ? '' :=''
				  class="w-full py-1.5 rounded-xl text-xs font-extrabold ${canCook ? 'bg-gradient-to-r from-orange-500 to-amber-500 text-slate-950 hover:brightness-110 cursor-pointer' : 'bg-slate-800 text-slate-500 cursor-not-allowed'}"
        >
					${canCook ? '🔥 Nấu & Dọn Ra Khay' : 'Thiếu nguyên liệu'}
				</button>
			</div>
			`;
			}).join('');
			}

			function cookRecipe(recipeId) {
			const rec = RECIPES.find(r => r.id === recipeId);
			if (!rec) return;
			const canCook = Object.entries(rec.req).every(([ingKey, need]) => (state.fridge[ingKey] || 0) >= need);
			if (!canCook) return;

			Object.entries(rec.req).forEach(([ingKey, need]) => {
			state.fridge[ingKey] -= need;
			});

			state.cookedTray.push({ uid: Date.now() + Math.random(), recipeId: rec.id });
			state.snoopy.cookAnimTimer = 65;
			audio.playSfx('cook');
			addExp(15);
			progressQuest('q_cook', 1);
			showToast(`👨‍🍳 Đã nấu xong ${rec.name}! Bấm "Bàn ăn" để đút cho Snoopy!`);
			updateHUD();
			renderKitchenModal();
			}

			function openShopModal() {
			renderShopModal();
			openModal('shopModal');
			}

			function renderShopModal() {
			document.getElementById('shopCoinText').textContent = state.coins;

			const readyGrid = document.getElementById('shopReadyFoodGrid');
			readyGrid.innerHTML = RECIPES.slice(0, 8).map(rec => `
			<div class="bg-slate-800/90 border border-slate-700 rounded-2xl p-2.5 flex flex-col justify-between">
				<div class="flex items-center gap-2">
					<span class="text-2xl">${rec.icon}</span>
					<div class="leading-tight">
						<div class="text-xs font-extrabold text-white">${rec.name}</div>
						<div class="text-[10px] text-emerald-300">+${rec.hunger} No</div>
					</div>
				</div>
				<button onclick="buyReadyFood('${rec.id}')" class="mt-2 w-full py-1.5 rounded-xl bg-rose-600 hover:bg-rose-500 text-white text-xs font-extrabold flex items-center justify-center gap-1 cursor-pointer">
					<span>Mua</span>
					<b class="text-amber-200">${rec.shopPrice}N</b>
				</button>
			</div>
			`).join('');

			const ingGrid = document.getElementById('shopIngredientsGrid');
			ingGrid.innerHTML = Object.values(INGREDIENTS).filter(i => i.source === 'shop').map(ing => `
			<div class="bg-slate-800/90 border border-slate-700 rounded-2xl p-2.5 flex flex-col justify-between">
				<div class="flex items-center gap-2">
					<span class="text-2xl">${ing.icon}</span>
					<div>
						<div class="text-xs font-extrabold text-white">${ing.name}</div>
						<div class="text-[10px] text-slate-400">Trong tủ: ${state.fridge[ing.id] || 0}</div>
					</div>
				</div>
				<button onclick="buyIngredient('${ing.id}')" class="mt-2 w-full py-1.5 rounded-xl bg-amber-500 hover:bg-amber-400 text-slate-950 text-xs font-extrabold cursor-pointer">
					Mua ${ing.price} Nola
				</button>
			</div>
			`).join('');

			const seedGrid = document.getElementById('shopSeedsGrid');
			seedGrid.innerHTML = SEEDS.map(sd => `
			<div class="bg-slate-800/90 border border-slate-700 rounded-2xl p-2.5 flex flex-col justify-between">
				<div class="flex items-center gap-2">
					<span class="text-2xl">${sd.icon}</span>
					<div>
						<div class="text-xs font-extrabold text-white">${sd.name}</div>
						<div class="text-[10px] text-lime-300">Đang có: ${state.seeds[sd.id] || 0}</div>
					</div>
				</div>
				<button onclick="buySeed('${sd.id}')" class="mt-2 w-full py-1.5 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white text-xs font-extrabold cursor-pointer">
					Mua ${sd.price} Nola
				</button>
			</div>
			`).join('');
			}

			function buyReadyFood(recipeId) {
			const rec = RECIPES.find(r => r.id === recipeId);
			if (!rec) return;
			if (state.coins < rec.shopPrice) {
    showToast('❌ Không đủ Nola rồi! Chơi trò chơi hoặc làm nhiệm vụ để kiếm thêm nhé!');
    return;
  }
  state.coins -= rec.shopPrice;
  state.cookedTray.push({ uid: Date.now() + Math.random(), recipeId: rec.id });
  audio.playSfx('coin');
  showToast(`🛍️ Đã mua ${rec.name}! Bấm "Bàn ăn" để đút cho Snoopy!`);
  updateHUD();
  renderShopModal();
}

function buyIngredient(id) {
  const ing = INGREDIENTS[id];
  if (state.coins < ing.price) {
    showToast('❌ Không đủ Nola rồi!');
    return;
  }
  state.coins -= ing.price;
  state.fridge[id] = (state.fridge[id] || 0) + 1;
  audio.playSfx('coin');
  showToast(`🛒 Đã mua 1 ${ing.name} cất vào Tủ lạnh!`);
  updateHUD();
  renderShopModal();
}

function buySeed(seedId) {
  const sd = SEEDS.find(s => s.id === seedId);
  if (state.coins < sd.price) {
    showToast('❌ Không đủ Nola rồi!');
    return;
  }
  state.coins -= sd.price;
  state.seeds[seedId] = (state.seeds[seedId] || 0) + 1;
  state.selectedSeed = seedId;
  audio.playSfx('coin');
  showToast(`🌱 Đã mua 1 ${sd.name}!`);
  updateHUD();
  renderShopModal();
}

function openGardenModal() {
  if (state.isSleeping) {
    showToast('💤 Snoopy đang ngủ! Hãy đánh thức Snoopy trước nhé.');
    return;
  }
  renderGardenModal();
  openModal('gardenModal');
}

function renderGardenModal() {
  const bag = document.getElementById('seedBagUI');
  bag.innerHTML = SEEDS.map(sd => {
    const cnt = state.seeds[sd.id] || 0;
    const active = state.selectedSeed === sd.id;
    return `
      <button onclick="state.selectedSeed='${sd.id}'; renderGardenModal();" class="px-2.5 py-1.5 rounded-xl text-xs font-bold border ${active ? 'bg-lime-600 border-lime-300 text-white' : 'bg-slate-900 border-slate-600 text-slate-300'}">
				${sd.icon} ${sd.name} (x${cnt})
			</button>
			`;
			}).join('');

			const plotsUI = document.getElementById('gardenPlotsUI');
			plotsUI.innerHTML = state.plots.map(p => {
			if (!p.crop) {
			return `
			<div class="bg-slate-800/90 border border-dashed border-slate-600 rounded-2xl p-3 flex flex-col items-center justify-between gap-2">
				<div class="text-xs text-slate-400">Ô đất trống #${p.id + 1}</div>
				<button onclick="plantPlot(${p.id})" class="w-full py-1.5 rounded-xl bg-lime-600 hover:bg-lime-500 text-white text-xs font-extrabold">🌱 Gieo hạt</button>
			</div>
			`;
			}
			const ing = INGREDIENTS[p.crop];
			const ready = p.progress >= 100;
			return `
			<div class="bg-slate-800/90 border ${ready ? 'border-emerald-400' : 'border-slate-700'} rounded-2xl p-3 flex flex-col items-center justify-between gap-2">
				<div class="text-2xl">${ready ? ing.icon : '🌿'}</div>
				<div class="text-xs font-extrabold text-white">${ing.name} (${Math.round(p.progress)}%)</div>
				${ready
				? `<button onclick="harvestPlot(${p.id})" class="w-full py-1.5 rounded-xl bg-amber-400 hover:bg-amber-300 text-slate-950 text-xs font-extrabold">🧺 Thu hoạch</button>`
				: `<button onclick="waterPlot(${p.id})" class="w-full py-1.5 rounded-xl ${p.watered ? 'bg-sky-900 text-sky-300' : 'bg-sky-600 hover:bg-sky-500 text-white'} text-xs font-extrabold">${p.watered ? '💧 Đã tưới' : '🚿 Tưới nước'}</button>`
				}
			</div>
			`;
			}).join('');
			}

			function plantPlot(id) {
			const sd = SEEDS.find(s => s.id === state.selectedSeed);
			if (!sd || (state.seeds[sd.id] || 0) <= 0) {
			showToast('🌱 Hết hạt giống này rồi! Hãy mua thêm ở Siêu thị nhé!');
			return;
			}
			state.seeds[sd.id] -= 1;
			state.plots[id] = { id, crop: sd.crop, progress: 25, watered: false };
			state.snoopy.farmAnimTimer = 45;
			if (Math.random() < 0.45) {
    state.muddy = true;
    state.cleanliness = Math.max(30, state.cleanliness - 15);
  }
  audio.playSfx('jump');
  addExp(8);
  renderGardenModal();
  updateHUD();
}

function waterPlot(id) {
  const p = state.plots[id];
  if (!p || !p.crop) return;
  p.watered = true;
  p.progress = Math.min(100, p.progress + 30);
  state.snoopy.farmAnimTimer = 45;
  audio.playSfx('jump');
  addExp(6);
  renderGardenModal();
  updateHUD();
}

function harvestPlot(id) {
  const p = state.plots[id];
  if (!p || !p.crop || p.progress < 100) return;
  const ing = INGREDIENTS[p.crop];
  state.fridge[p.crop] = (state.fridge[p.crop] || 0) + 2;
  state.plots[id] = { id, crop: null, progress: 0, watered: false };
  state.snoopy.farmAnimTimer = 50;
  audio.playSfx('win');
  addExp(16);
  progressQuest('q_harvest', 1);
  showToast(`🧺 Thu hoạch được 2 ${ing.name} cất vào Tủ lạnh! (+16 EXP)`);
  updateHUD();
  renderGardenModal();
}

function progressQuest(questId, delta) {
  const q = state.quests.find(item => item.id === questId);
  if (!q || q.claimed) return;
  q.current = Math.min(q.target, q.current + delta);
  updateQuestBadge();
}

function updateQuestBadge() {
  const claimable = state.quests.filter(q => !q.claimed && q.current >= q.target).length;
			const badge = document.getElementById('questBadge');
			if (claimable > 0) {
			badge.textContent = claimable;
			badge.classList.add('animate-bounce');
			} else {
			badge.textContent = '✓';
			badge.classList.remove('animate-bounce');
			}
			}

			function renderQuestsModal() {
			const list = document.getElementById('questListUI');
			list.innerHTML = state.quests.map(q => {
			const done = q.current >= q.target;
			return `
			<div class="bg-slate-800/90 border ${done && !q.claimed ? 'border-amber-400' : 'border-slate-700'} rounded-2xl p-3 flex items-center justify-between gap-3">
				<div>
					<div class="text-xs sm:text-sm font-extrabold text-white">${q.title}</div>
					<div class="text-xs text-slate-300 mt-0.5">
						Tiến độ: <b class="text-amber-300">${q.current}/${q.target}</b> • Thưởng: <b class="text-amber-300">+${q.rewardCoins} Nola</b> & <b class="text-emerald-300">+${q.rewardExp} EXP</b>
					</div>
				</div>
				${q.claimed
				? `<span class="px-3 py-1.5 rounded-xl bg-slate-700 text-slate-400 text-xs font-bold">Đã nhận</span>`
				: (done
				? `<button onclick="claimQuest('${q.id}')" class="px-3.5 py-1.5 rounded-xl bg-amber-400 hover:bg-amber-300 text-slate-950 text-xs font-extrabold shadow cursor-pointer">Nhận thưởng</button>`
				: `<span class="px-3 py-1.5 rounded-xl bg-slate-900 text-slate-400 text-xs font-bold">Đang làm</span>`
				)
				}
			</div>
			`;
			}).join('');
			}

			function claimQuest(id) {
			const q = state.quests.find(item => item.id === id);
			if (!q || q.claimed || q.current < q.target) return;
  q.claimed = true;
  state.coins += q.rewardCoins;
  audio.playSfx('win');
  addExp(q.rewardExp);
  showToast(`🏆 Nhận thưởng nhiệm vụ: +${q.rewardCoins} Nola & +${q.rewardExp} EXP!`);
  updateQuestBadge();
  renderQuestsModal();
  updateHUD();
}

/**
 * ============================================================================
 * 13. KHU VUI CHƠI - 6 TRÒ CHƠI GIÁNG SINH (ĐỘ KHÓ TĂNG DẦN THEO CẤP)
 * ============================================================================
 */
let activeMinigameLoop = null;
let activeMinigameKeyHandler = null;

function openModal(id) {
  document.getElementById(id).classList.remove('hidden');
  if (id === 'questModal') renderQuestsModal();
}

function closeModal(id) {
  document.getElementById(id).classList.add('hidden');
  if (id === 'wardrobeModal' && previewRafId) {
			cancelAnimationFrame(previewRafId);
			previewRafId = null;
			}
			}

			function closeMinigameModal() {
			stopMinigameLoops();
			closeModal('minigameModal');
			}

			function stopMinigameLoops() {
			if (activeMinigameLoop) {
			cancelAnimationFrame(activeMinigameLoop);
			clearInterval(activeMinigameLoop);
			activeMinigameLoop = null;
			}
			if (activeMinigameKeyHandler) {
			window.removeEventListener('keydown', activeMinigameKeyHandler);
			activeMinigameKeyHandler = null;
			}
			}

			function rewardMinigameWin(gameKey, title) {
			state.mgLevels[gameKey] = (state.mgLevels[gameKey] || 1) + 1;
			const lvl = state.mgLevels[gameKey];
			const bonus = 5 + Math.min(10, lvl - 1);
			state.coins += bonus;
			state.happiness = Math.min(100, state.happiness + 12);
			state.snoopy.playAnimTimer = 50;
			audio.playSfx('win');
			addExp(22);
			progressQuest('q_play', 1);
			showToast(`🎉 Thắng ${title} (Cấp ${lvl - 1})! +${bonus} Nola! Lên Cấp ${lvl} (Khó hơn)!`);
			updateHUD();
			}

			function startMinigame(type) {
			stopMinigameLoops();
			document.querySelectorAll('.mg-tab').forEach(btn => {
			btn.className = 'mg-tab px-2 py-1.5 rounded-xl text-[11px] font-bold bg-slate-700 text-slate-200';
			});
			const activeTab = document.getElementById('tabMg_' + type);
			if (activeTab) activeTab.className = 'mg-tab px-2 py-1.5 rounded-xl text-[11px] font-bold bg-indigo-600 text-white';

			const body = document.getElementById('minigameBody');
			body.innerHTML = '';

			if (type === 'xo') initTicTacToe(body);
			else if (type === 'puzzle') initSlidePuzzle(body);
			else if (type === 'bounce') initBallBounce(body);
			else if (type === 'snowball') initSnowballThrow(body);
			else if (type === 'catch') initGiftCatch(body);
			else if (type === 'memory') initMemoryFlip(body);
			}

			// 1. XO
			function initTicTacToe(container) {
			const lvl = state.mgLevels.xo || 1;
			let board = Array(9).fill(null);
			let gameOver = false;

			container.innerHTML = `
			<div class="text-center mb-2">
				<div class="text-sm font-extrabold text-amber-300">Cờ X-O Giáng Sinh • Cấp độ ${lvl}</div>
				<div id="xoStatus" class="text-xs text-slate-300">Bạn là ❌ — Snoopy là ⭕</div>
			</div>
			<div id="xoGrid" class="grid grid-cols-3 gap-2 w-56 h-56"></div>
			<button onclick="startMinigame('xo')" class="mt-3 px-4 py-1.5 rounded-xl bg-slate-700 hover:bg-slate-600 text-xs font-bold">Ván mới</button>
			`;

			const grid = document.getElementById('xoGrid');
			const statusEl = document.getElementById('xoStatus');

			function checkWinner(b) {
			const lines = [[0,1,2],[3,4,5],[6,7,8],[0,3,6],[1,4,7],[2,5,8],[0,4,8],[2,4,6]];
			for (const [a,c,d] of lines) {
			if (b[a] && b[a] === b[c] && b[a] === b[d]) return b[a];
			}
			return b.every(Boolean) ? 'draw' : null;
			}

			function aiMove() {
			const empty = board.map((v, i) => v ? null : i).filter(v => v !== null);
			if (!empty.length) return;
			let choice = null;
			if (lvl >= 2) {
			for (const idx of empty) {
			const copy = [...board]; copy[idx] = 'O';
			if (checkWinner(copy) === 'O') { choice = idx; break; }
			}
			}
			if (choice === null && lvl >= 1) {
			for (const idx of empty) {
			const copy = [...board]; copy[idx] = 'X';
			if (checkWinner(copy) === 'X') { choice = idx; break; }
			}
			}
			if (choice === null) choice = empty[Math.floor(Math.random() * empty.length)];
			board[choice] = 'O';
			renderBoard();
			const res = checkWinner(board);
			if (res === 'O') { gameOver = true; statusEl.textContent = '🐶 Snoopy thắng rồi! Thử lại nhé!'; }
			else if (res === 'draw') { gameOver = true; statusEl.textContent = '🤝 Hòa nhau!'; }
			}

			function renderBoard() {
			grid.innerHTML = board.map((val, idx) => `
			<button class="rounded-2xl bg-slate-800 hover:bg-slate-700 border border-slate-600 text-3xl font-extrabold flex items-center justify-center" data-idx="${idx}">
				${val === 'X' ? '❌' : (val === 'O' ? '⭕' : '')}
			</button>
			`).join('');
			grid.querySelectorAll('button').forEach(btn => {
			btn.addEventListener('click', () => {
			const i = Number(btn.dataset.idx);
			if (gameOver || board[i]) return;
			board[i] = 'X';
			renderBoard();
			const res = checkWinner(board);
			if (res === 'X') {
			gameOver = true;
			statusEl.textContent = '🎉 Bạn thắng rồi!';
			rewardMinigameWin('xo', 'Cờ X-O');
			return;
			}
			if (res === 'draw') {
			gameOver = true;
			statusEl.textContent = '🤝 Hòa nhau!';
			return;
			}
			aiMove();
			});
			});
			}
			renderBoard();
			}

			// 2. Slide Puzzle
			function initSlidePuzzle(container) {
			const lvl = state.mgLevels.puzzle || 1;
			let tiles = [1, 2, 3, 4, 5, 6, 7, 8, 0];
			const shuffleSteps = 12 + lvl * 8;
			let emptyIdx = 8;
			for (let s = 0; s < shuffleSteps; s++) {
    const r = Math.floor(emptyIdx / 3), c = emptyIdx % 3;
    const dirs = [];
    if (r > 0) dirs.push(emptyIdx - 3);
    if (r < 2) dirs.push(emptyIdx + 3);
    if (c > 0) dirs.push(emptyIdx - 1);
    if (c < 2) dirs.push(emptyIdx + 1);
    const next = dirs[Math.floor(Math.random() * dirs.length)];
    [tiles[emptyIdx], tiles[next]] = [tiles[next], tiles[emptyIdx]];
    emptyIdx = next;
  }

  container.innerHTML = `
    <div class="text-center mb-2">
				<div class="text-sm font-extrabold text-amber-300">Xếp Hình Số Noel (1 → 8) • Cấp độ ${lvl}</div>
				<div id="pzStatus" class="text-xs text-slate-300">Bấm ô cạnh ô trống để trượt</div>
			</div>
			<div id="pzGrid" class="grid grid-cols-3 gap-2 w-56 h-56"></div>
			<button onclick="startMinigame('puzzle')" class="mt-3 px-4 py-1.5 rounded-xl bg-slate-700 hover:bg-slate-600 text-xs font-bold">Xáo lại</button>
			`;

			function drawPz() {
			const grid = document.getElementById('pzGrid');
			grid.innerHTML = tiles.map((num, idx) => `
			<button class="rounded-2xl font-extrabold text-xl flex items-center justify-center ${num === 0 ? 'bg-slate-900/40 border border-dashed border-slate-700' : 'bg-gradient-to-br from-red-600 to-amber-600 text-white shadow'}" data-idx="${idx}">
				${num === 0 ? '' : num}
			</button>
			`).join('');
			grid.querySelectorAll('button').forEach(btn => {
			btn.addEventListener('click', () => {
			const idx = Number(btn.dataset.idx);
			const eIdx = tiles.indexOf(0);
			const dist = Math.abs(Math.floor(idx / 3) - Math.floor(eIdx / 3)) + Math.abs((idx % 3) - (eIdx % 3));
			if (dist === 1) {
			[tiles[idx], tiles[eIdx]] = [tiles[eIdx], tiles[idx]];
			drawPz();
			if ([1,2,3,4,5,6,7,8,0].every((v, i) => tiles[i] === v)) {
			document.getElementById('pzStatus').textContent = '🎉 Hoàn thành xếp hình!';
			rewardMinigameWin('puzzle', 'Xếp Hình');
			}
			}
			});
			});
			}
			drawPz();
			}

			// 3. Ball Bounce
			function initBallBounce(container) {
			const lvl = state.mgLevels.bounce || 1;
			const targetHits = 4 + lvl * 2;
			container.innerHTML = `
			<div class="text-sm font-extrabold text-amber-300 mb-1">Chọi Bóng Giáng Sinh (Đỡ ${targetHits} lần) • Cấp ${lvl}</div>
			<canvas id="mgBounceCanvas" width="380" height="250" class="rounded-2xl bg-slate-950 border border-slate-700 max-w-full touch-none"></canvas>
			`;
			const c = document.getElementById('mgBounceCanvas');
			const g = c.getContext('2d');
			let paddleX = 150, hits = 0, won = false;
			let ball = { x: 190, y: 50, vx: (2.8 + lvl * 0.55) * (Math.random() < 0.5 ? -1 : 1), vy: 3.0 + lvl * 0.55, r: 10 };

  c.addEventListener('pointermove', (e) => {
    const rect = c.getBoundingClientRect();
    paddleX = ((e.clientX - rect.left) / rect.width) * c.width - 42;
  });

  function step() {
    if (won) return;
    g.clearRect(0, 0, c.width, c.height);
    ball.x += ball.vx;
    ball.y += ball.vy;
    if (ball.x < ball.r || ball.x > c.width - ball.r) ball.vx *= -1;
    if (ball.y < ball.r) ball.vy *= -1;
    if (ball.y + ball.r >= c.height - 20 && ball.x >= paddleX && ball.x <= paddleX + 84 && ball.vy > 0) {
			ball.vy *= -1;
			hits++;
			if (hits >= targetHits) {
			won = true;
			rewardMinigameWin('bounce', 'Chọi Bóng');
			return;
			}
			}
			if (ball.y > c.height + 15) {
			hits = 0;
			ball = { x: 190, y: 40, vx: (2.8 + lvl * 0.5) * (Math.random() < 0.5 ? -1 : 1), vy: 3.0 + lvl * 0.5, r: 10 };
    }
    g.fillStyle = '#facc15';
    g.beginPath(); g.arc(ball.x, ball.y, ball.r, 0, Math.PI * 2); g.fill();
    g.fillStyle = '#ef4444';
    g.beginPath(); g.roundRect(Math.max(0, Math.min(c.width - 84, paddleX)), c.height - 20, 84, 10, 5); g.fill();
    g.fillStyle = '#e2e8f0';
    g.font = 'bold 13px Quicksand';
    g.fillText(`Đã đỡ: ${hits}/${targetHits}`, 12, 22);
    activeMinigameLoop = requestAnimationFrame(step);
  }
  activeMinigameLoop = requestAnimationFrame(step);
}

// 4. Snowball Throw
function initSnowballThrow(container) {
  const lvl = state.mgLevels.snowball || 1;
  const goal = 5 + lvl * 2;
  container.innerHTML = `
    <div class="text-sm font-extrabold text-amber-300 mb-1">Ném Tuyết Trúng Mục Tiêu (${goal} lần) • Cấp ${lvl}</div>
			<canvas id="mgSnowCanvas" width="380" height="250" class="rounded-2xl bg-sky-950 border border-slate-700 max-w-full touch-none"></canvas>
			`;
			const c = document.getElementById('mgSnowCanvas');
			const g = c.getContext('2d');
			let score = 0, won = false;
			let target = { x: 190, y: 65, r: Math.max(16, 26 - lvl * 2), dir: 1, spd: 1.8 + lvl * 0.65 };
			let balls = [];

			c.addEventListener('pointerdown', (e) => {
			if (won) return;
			const rect = c.getBoundingClientRect();
			const tx = ((e.clientX - rect.left) / rect.width) * c.width;
			const ty = ((e.clientY - rect.top) / rect.height) * c.height;
			const ang = Math.atan2(ty - 220, tx - 190);
			audio.playSfx('throw');
			balls.push({ x: 190, y: 220, vx: Math.cos(ang) * 7.5, vy: Math.sin(ang) * 7.5 });
			});

			function step() {
			if (won) return;
			g.clearRect(0, 0, c.width, c.height);
			target.x += target.dir * target.spd;
			if (target.x < 35 || target.x > c.width - 35) target.dir *= -1;

    g.fillStyle = '#ef4444';
    g.beginPath(); g.arc(target.x, target.y, target.r, 0, Math.PI * 2); g.fill();
    g.fillStyle = '#ffffff';
    g.beginPath(); g.arc(target.x, target.y, target.r * 0.55, 0, Math.PI * 2); g.fill();

    for (let i = balls.length - 1; i >= 0; i--) {
      const b = balls[i];
      b.x += b.vx; b.y += b.vy;
      g.fillStyle = '#ffffff';
      g.beginPath(); g.arc(b.x, b.y, 6, 0, Math.PI * 2); g.fill();
      if (Math.hypot(b.x - target.x, b.y - target.y) < target.r + 6) {
        balls.splice(i, 1);
        score++;
        if (score >= goal) {
          won = true;
          rewardMinigameWin('snowball', 'Ném Tuyết');
          return;
        }
      } else if (b.x < 0 || b.x > c.width || b.y < 0 || b.y > c.height) {
        balls.splice(i, 1);
      }
    }
    g.fillStyle = '#fff';
    g.font = 'bold 13px Quicksand';
    g.fillText(`Trúng: ${score}/${goal}`, 12, 22);
    activeMinigameLoop = requestAnimationFrame(step);
  }
  activeMinigameLoop = requestAnimationFrame(step);
}

// 5. Gift Catch
function initGiftCatch(container) {
  const lvl = state.mgLevels.catch || 1;
  const goal = 7 + lvl * 2;
  container.innerHTML = `
    <div class="text-sm font-extrabold text-amber-300 mb-1">Hứng Quà Giáng Sinh (${goal} hộp) • Cấp ${lvl}</div>
			<canvas id="mgCatchCanvas" width="380" height="250" class="rounded-2xl bg-indigo-950 border border-slate-700 max-w-full touch-none"></canvas>
			`;
			const c = document.getElementById('mgCatchCanvas');
			const g = c.getContext('2d');
			let basketX = 155, caught = 0, won = false, spawnTick = 0;
			let items = [];

			c.addEventListener('pointermove', (e) => {
			const rect = c.getBoundingClientRect();
			basketX = ((e.clientX - rect.left) / rect.width) * c.width - 36;
			});

			function step() {
			if (won) return;
			g.clearRect(0, 0, c.width, c.height);
			spawnTick++;
			if (spawnTick % Math.max(22, 46 - lvl * 4) === 0) {
			const bad = lvl >= 2 && Math.random() < 0.25;
      items.push({ x: 24 + Math.random() * (c.width - 48), y: 10, vy: 2.2 + lvl * 0.5, bad });
    }
    for (let i = items.length - 1; i >= 0; i--) {
      const it = items[i];
      it.y += it.vy;
      g.font = '24px sans-serif';
      g.fillText(it.bad ? '💣' : '🎁', it.x - 12, it.y);
      if (it.y >= c.height - 26 && it.x >= basketX && it.x <= basketX + 72) {
			items.splice(i, 1);
			if (it.bad) caught = Math.max(0, caught - 2);
			else {
			caught++;
			if (caught >= goal) {
			won = true;
			rewardMinigameWin('catch', 'Hứng Quà');
			return;
			}
			}
			} else if (it.y > c.height + 20) items.splice(i, 1);
			}
			g.fillStyle = '#f59e0b';
			g.beginPath(); g.roundRect(Math.max(0, Math.min(c.width - 72, basketX)), c.height - 22, 72, 12, 6); g.fill();
			g.fillStyle = '#fff';
			g.font = 'bold 13px Quicksand';
			g.fillText(`Quà: ${caught}/${goal}`, 12, 22);
			activeMinigameLoop = requestAnimationFrame(step);
			}
			activeMinigameLoop = requestAnimationFrame(step);
			}

			// 6. Memory Flip
			function initMemoryFlip(container) {
			const lvl = state.mgLevels.memory || 1;
			const pairCount = Math.min(8, 5 + Math.floor((lvl - 1) / 2));
			const pool = ['🎄','🎅','⛄','🔔','🎁','⭐','🦌','🍪'].slice(0, pairCount);
			const deck = [...pool, ...pool].sort(() => Math.random() - 0.5);
			let flipped = [], matched = [], lock = false;

			container.innerHTML = `
			<div class="text-sm font-extrabold text-amber-300 mb-2">Lật Thẻ Giáng Sinh (${pairCount} cặp) • Cấp ${lvl}</div>
			<div id="memGrid" class="grid grid-cols-4 gap-2 w-64"></div>
			`;
			const grid = document.getElementById('memGrid');

			function drawCards() {
			grid.innerHTML = deck.map((icon, idx) => {
			const open = flipped.includes(idx) || matched.includes(idx);
			return `<button class="h-14 rounded-2xl text-2xl font-bold flex items-center justify-center border ${open ? 'bg-amber-500/30 border-amber-300' : 'bg-slate-800 hover:bg-slate-700 border-slate-600'}" data-idx="${idx}">${open ? icon : '❄️'}</button>`;
			}).join('');
			grid.querySelectorAll('button').forEach(btn => {
			btn.addEventListener('click', () => {
			if (lock) return;
			const idx = Number(btn.dataset.idx);
			if (flipped.includes(idx) || matched.includes(idx)) return;
			flipped.push(idx);
			drawCards();
			if (flipped.length === 2) {
			lock = true;
			const [a, b] = flipped;
			if (deck[a] === deck[b]) {
			matched.push(a, b);
			flipped = [];
			lock = false;
			drawCards();
			if (matched.length === deck.length) {
			rewardMinigameWin('memory', 'Lật Thẻ');
			}
			} else {
			setTimeout(() => { flipped = []; lock = false; drawCards(); }, 650);
			}
			}
			});
			});
			}
			drawCards();
			}

			function showToast(msg) {
			const box = document.getElementById('toastContainer');
			const el = document.createElement('div');
			el.className = 'floating-toast glass-panel border-amber-400/60 bg-slate-900/95 text-amber-200 px-4 py-1.5 rounded-full text-xs sm:text-sm font-extrabold shadow-xl';
			el.textContent = msg;
			box.appendChild(el);
			setTimeout(() => el.remove(), 1700);
			}

			function mainLoop() {
			updateSnoopyPhysics();

			santaSleigh.x += santaSleigh.speed;
			if (santaSleigh.x > W + 160) santaSleigh.x = -240;

			if (Math.random() < 0.0045) {
    shootingStars.push({
      x: Math.random() * W * 0.8 + W * 0.1,
      y: Math.random() * H * 0.25 + 20,
      vx: -4.5 - Math.random() * 2.5,
      vy: 2.2 + Math.random() * 1.8,
      life: 1.0
    });
  }
  for (let i = shootingStars.length - 1; i >= 0; i--) {
    const ss = shootingStars[i];
    ss.x += ss.vx;
    ss.y += ss.vy;
    ss.life -= 0.022;
    if (ss.life <= 0) shootingStars.splice(i, 1);
			}

			snowflakes.forEach((sf) => {
			sf.y += sf.vy;
			sf.x += sf.vx + Math.sin(Date.now() * 0.0015 + sf.phase) * 0.35;
			if (sf.y > H) {
			sf.y = -8;
			sf.x = Math.random() * W;
			}
			if (sf.x > W) sf.x = 0;
			if (sf.x < 0) sf.x = W;
  });

  renderScene();
  requestAnimationFrame(mainLoop);
}

updateHUD();
updateQuestBadge();
updateContextAreaButton();
renderAccountModalInfo();
setTimeout(spawnFallenStarOutdoors, 3500);
requestAnimationFrame(mainLoop);
		</script>
	</body>
</html>
