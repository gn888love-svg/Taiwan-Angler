<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>台灣頭足類海釣點 App</title>
    <!-- 載入 Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- 載入 Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <!-- 載入 Inter 字體 -->
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@100..900&display=swap');
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f7f7f7;
            color: #1f2937;
        }
        /* 自定義樣式 */
        .card {
            background-color: white;
            border-radius: 1rem;
            box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1), 0 2px 4px -2px rgba(0, 0, 0, 0.06);
            padding: 1.5rem;
        }
        .active-tab {
            border-bottom: 3px solid #06b6d4; /* 藍綠色 */
            color: #06b6d4;
            font-weight: 600;
        }
        .species-tag {
            display: inline-block;
            padding: 0.25rem 0.75rem;
            margin-right: 0.5rem;
            margin-bottom: 0.5rem;
            border-radius: 9999px;
            font-size: 0.875rem;
            line-height: 1.25rem;
            font-weight: 500;
        }
    </style>
</head>
<body class="min-h-screen flex flex-col">

    <!-- Header 頂部導航 -->
    <header class="bg-teal-600 text-white shadow-lg p-4 sticky top-0 z-10">
        <h1 class="text-xl font-bold text-center">台灣海釣點 (軟絲/透抽/章魚/魷魚)</h1>
    </header>

    <!-- 主內容區塊 -->
    <main class="flex-grow p-4 space-y-4">
        <div id="loading-indicator" class="text-center p-8 hidden">
            <svg class="animate-spin h-8 w-8 text-teal-600 mx-auto" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24">
                <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
                <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"></path>
            </svg>
            <p class="mt-2 text-gray-600">載入中，請稍候...</p>
        </div>

        <!-- Tab 導航 -->
        <div class="flex bg-white rounded-xl shadow-md overflow-hidden">
            <button id="tab-hotspots" onclick="switchTab('hotspots')" class="flex-1 p-3 text-center transition duration-200 hover:bg-gray-50 flex items-center justify-center space-x-2">
                <i data-lucide="map-pin" class="w-5 h-5"></i>
                <span>熱門釣點</span>
            </button>
            <button id="tab-private" onclick="switchTab('private')" class="flex-1 p-3 text-center transition duration-200 hover:bg-gray-50 flex items-center justify-center space-x-2 active-tab">
                <i data-lucide="bookmark" class="w-5 h-5"></i>
                <span>我的記錄</span>
            </button>
            <button id="tab-forecast" onclick="switchTab('forecast')" class="flex-1 p-3 text-center transition duration-200 hover:bg-gray-50 flex items-center justify-center space-x-2">
                <i data-lucide="cloud-lightning" class="w-5 h-5"></i>
                <span>環境預測</span>
            </button>
        </div>
        
        <!-- 授權資訊 (重要：用於識別使用者) -->
        <div id="auth-info" class="text-xs text-gray-500 text-center p-2 bg-gray-100 rounded-lg">
            使用者 ID: <span id="current-user-id">N/A</span>
        </div>

        <!-- 頁面內容區塊 -->
        <div id="content-hotspots" class="content-tab hidden">
            <div class="card p-4 mb-4">
                <h2 class="text-lg font-semibold text-teal-700 mb-2">釣點地圖 (模擬)</h2>
                <div class="bg-gray-200 h-48 rounded-lg flex items-center justify-center text-gray-500 text-sm italic">
                    [此處為地圖佔位符，用於手機App中顯示實際地圖與標記]
                </div>
            </div>

            <div class="card space-y-4">
                <h2 class="text-lg font-semibold text-teal-700 border-b pb-2">熱門釣點列表 (模擬資料)</h2>
                <div id="hotspot-list" class="space-y-4">
                    <!-- 熱門釣點將由 JS 載入 -->
                </div>
            </div>
        </div>

        <div id="content-private" class="content-tab">
            <div class="flex justify-end mb-4">
                <button onclick="openModal('add-edit-modal')" class="bg-teal-600 hover:bg-teal-700 text-white font-bold py-2 px-4 rounded-full transition duration-300 shadow-md flex items-center space-x-1">
                    <i data-lucide="plus" class="w-5 h-5"></i>
                    <span>新增釣點記錄</span>
                </button>
            </div>
            
            <div class="card">
                <h2 class="text-lg font-semibold text-teal-700 border-b pb-2 mb-4">我的私人釣點 (即時同步)</h2>
                <div id="private-spots-list" class="space-y-4">
                    <p id="no-private-spots" class="text-gray-500 italic text-center">您還沒有記錄任何釣點。</p>
                </div>
            </div>
        </div>

        <div id="content-forecast" class="content-tab hidden">
            <div class="card space-y-4">
                <h2 class="text-xl font-bold text-teal-700 mb-4">釣魚環境預測</h2>
                
                <div class="grid grid-cols-2 gap-4">
                    <!-- 潮汐預測 -->
                    <div class="bg-blue-50 p-4 rounded-xl shadow-inner">
                        <div class="flex items-center space-x-2 text-blue-700 mb-2">
                            <i data-lucide="ship-wheel" class="w-5 h-5"></i>
                            <span class="font-semibold">今日潮汐 (模擬)</span>
                        </div>
                        <p class="text-gray-700"><strong>滿潮：</strong> 09:30 AM / 09:50 PM</p>
                        <p class="text-gray-700"><strong>乾潮：</strong> 03:20 AM / 03:40 PM</p>
                        <p class="text-sm text-blue-500 mt-1">
                            軟絲/透抽：通常在滿潮前後1-2小時咬度最佳。
                        </p>
                    </div>

                    <!-- 月相與氣壓 -->
                    <div class="bg-yellow-50 p-4 rounded-xl shadow-inner">
                        <div class="flex items-center space-x-2 text-yellow-700 mb-2">
                            <i data-lucide="moon" class="w-5 h-5"></i>
                            <span class="font-semibold">月相 / 氣壓 (模擬)</span>
                        </div>
                        <p class="text-gray-700"><strong>月相：</strong> 上弦月 (月亮在下午出現)</p>
                        <p class="text-gray-700"><strong>氣壓：</strong> 1012 hPa (穩定)</p>
                        <p class="text-sm text-yellow-600 mt-1">
                            頭足類：滿月時夜釣能見度高，但魚群可能分散。
                        </p>
                    </div>
                </div>

                <div class="pt-4 border-t mt-4">
                    <h3 class="font-semibold text-gray-700 mb-2">建議釣魚時機</h3>
                    <ul class="list-disc list-inside text-gray-600 space-y-1">
                        <li>**軟絲/透抽：** 傍晚至清晨，搭配漲潮後一小時。</li>
                        <li>**章魚/魷魚：** 章魚多在低潮時的礁石區。魷魚夜釣光線很重要。</li>
                    </ul>
                </div>

            </div>
        </div>

    </main>

    <!-- Modal 彈窗：新增/編輯釣點 -->
    <div id="add-edit-modal" class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center p-4 z-50 hidden">
        <div class="card w-full max-w-md max-h-[90vh] overflow-y-auto transform transition-all duration-300">
            <h2 id="modal-title" class="text-xl font-bold text-teal-600 mb-4 border-b pb-2">新增私人釣點</h2>
            <form id="spot-form" onsubmit="saveSpot(event)">
                <input type="hidden" id="spot-id">
                
                <div class="mb-4">
                    <label for="spot-name" class="block text-gray-700 font-medium mb-1">釣點名稱 / 地點 (必填)</label>
                    <input type="text" id="spot-name" required
                           class="w-full p-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-teal-500 focus:border-teal-500"
                           placeholder="例如：基隆漁港東堤">
                </div>

                <div class="mb-4">
                    <label class="block text-gray-700 font-medium mb-1">目標魚種 (可多選)</label>
                    <div class="flex flex-wrap gap-2">
                        <label class="inline-flex items-center">
                            <input type="checkbox" name="target-species" value="軟絲" class="rounded text-teal-600 focus:ring-teal-500">
                            <span class="ml-2 text-sm">軟絲</span>
                        </label>
                        <label class="inline-flex items-center">
                            <input type="checkbox" name="target-species" value="透抽" class="rounded text-teal-600 focus:ring-teal-500">
                            <span class="ml-2 text-sm">透抽</span>
                        </label>
                        <label class="inline-flex items-center">
                            <input type="checkbox" name="target-species" value="章魚" class="rounded text-teal-600 focus:ring-teal-500">
                            <span class="ml-2 text-sm">章魚</span>
                        </label>
                        <label class="inline-flex items-center">
                            <input type="checkbox" name="target-species" value="魷魚" class="rounded text-teal-600 focus:ring-teal-500">
                            <span class="ml-2 text-sm">魷魚</span>
                        </label>
                    </div>
                </div>

                <div class="mb-4">
                    <label for="spot-notes" class="block text-gray-700 font-medium mb-1">釣況備註</label>
                    <textarea id="spot-notes" rows="3"
                              class="w-full p-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-teal-500 focus:border-teal-500"
                              placeholder="紀錄水深、潮水、使用餌料、釣獲時間等資訊..."></textarea>
                </div>

                <div class="flex justify-end space-x-3 mt-6">
                    <button type="button" onclick="closeModal('add-edit-modal')"
                            class="px-4 py-2 text-gray-600 border border-gray-300 rounded-full hover:bg-gray-100 transition duration-300">
                        取消
                    </button>
                    <button type="submit" id="save-button"
                            class="bg-teal-600 hover:bg-teal-700 text-white font-bold py-2 px-4 rounded-full transition duration-300 shadow-md">
                        儲存記錄
                    </button>
                </div>
            </form>
        </div>
    </div>

    <!-- Modal 彈窗：確認刪除 -->
    <div id="confirm-delete-modal" class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center p-4 z-50 hidden">
        <div class="card w-full max-w-sm transform transition-all duration-300">
            <h2 class="text-xl font-bold text-red-600 mb-4 border-b pb-2">確認刪除</h2>
            <p class="text-gray-700 mb-6">您確定要刪除這個釣點記錄嗎？此操作無法復原。</p>
            <div class="flex justify-end space-x-3">
                <button type="button" onclick="closeModal('confirm-delete-modal')"
                        class="px-4 py-2 text-gray-600 border border-gray-300 rounded-full hover:bg-gray-100 transition duration-300">
                    取消
                </button>
                <button type="button" id="confirm-delete-button"
                        class="bg-red-600 hover:bg-red-700 text-white font-bold py-2 px-4 rounded-full transition duration-300 shadow-md">
                    確認刪除
                </button>
            </div>
        </div>
    </div>


    <!-- Firebase 腳本 -->
    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import { getAuth, signInAnonymously, signInWithCustomToken, onAuthStateChanged } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
        import { getFirestore, collection, doc, setDoc, addDoc, deleteDoc, onSnapshot, query, serverTimestamp, orderBy, where, getDocs, updateDoc, getDoc } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";
        import { setLogLevel } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";
        
        // 設置 Firebase Log Level (除錯用)
        setLogLevel('debug');

        // --- 全域變數 ---
        let app;
        let db;
        let auth;
        let currentUserId = null;
        const APP_ID = typeof __app_id !== 'undefined' ? __app_id : 'default-cephalopod-app-id';
        const FIREBASE_CONFIG = typeof __firebase_config !== 'undefined' ? JSON.parse(__firebase_config) : null;
        const INITIAL_AUTH_TOKEN = typeof __initial_auth_token !== 'undefined' ? __initial_auth_token : null;
        
        const privateCollectionPath = (userId) => `/artifacts/${APP_ID}/users/${userId}/cephalopod_spots`;

        // --- 模擬資料：熱門釣點 ---
        const MOCK_HOTSPOTS = [
            { name: "基隆和平島公園", species: ["軟絲", "透抽"], location: "北海岸外礁區", notes: "岸拋木蝦熱點，注意安全。", date: "2025/11/20" },
            { name: "新北石門洞", species: ["章魚", "魷魚"], location: "潮間帶礁石區", notes: "章魚多藏於石縫，魷魚夜釣。", date: "2025/11/18" },
            { name: "宜蘭南方澳漁港", species: ["透抽", "軟絲"], location: "漁港堤防外側", notes: "夏季透抽大咬，需遠投。", date: "2025/11/15" },
            { name: "高雄西子灣堤防", species: ["軟絲"], location: "消波塊區", notes: "秋冬季軟絲較多，白天也可能中。", date: "2025/11/10" },
            { name: "澎湖馬公港", species: ["透抽", "魷魚"], location: "內海灣口", notes: "常有大型頭足類，潮流較強。", date: "2025/11/05" },
        ];


        // --- UI 輔助函數 ---
        window.switchTab = (tabName) => {
            document.querySelectorAll('.content-tab').forEach(el => el.classList.add('hidden'));
            document.querySelectorAll('[id^="tab-"]').forEach(el => el.classList.remove('active-tab'));

            document.getElementById(`content-${tabName}`).classList.remove('hidden');
            document.getElementById(`tab-${tabName}`).classList.add('active-tab');

            // 如果切換到私人釣點，確保列表已更新
            if (tabName === 'private' && currentUserId) {
                // 由於 onSnapshot 是持續監聽，這裡不需要手動重新載入
            }
            // 每次切換頁面後，重新解析 Lucide icons
            lucide.createIcons(); 
        };

        window.openModal = (modalId, spotData = null) => {
            const modal = document.getElementById(modalId);
            const form = document.getElementById('spot-form');
            const title = document.getElementById('modal-title');
            
            form.reset();
            document.getElementById('spot-id').value = '';

            if (modalId === 'add-edit-modal' && spotData) {
                // 編輯模式
                title.textContent = '編輯釣點記錄';
                document.getElementById('spot-id').value = spotData.id;
                document.getElementById('spot-name').value = spotData.name || '';
                document.getElementById('spot-notes').value = spotData.notes || '';

                // 設置魚種複選框
                const speciesCheckboxes = form.querySelectorAll('input[name="target-species"]');
                speciesCheckboxes.forEach(checkbox => {
                    checkbox.checked = spotData.species && spotData.species.includes(checkbox.value);
                });
            } else if (modalId === 'add-edit-modal') {
                // 新增模式
                title.textContent = '新增私人釣點';
            } else if (modalId === 'confirm-delete-modal' && spotData) {
                // 刪除確認模式
                document.getElementById('confirm-delete-button').onclick = () => deleteSpot(spotData.id);
            }

            modal.classList.remove('hidden');
        };

        window.closeModal = (modalId) => {
            document.getElementById(modalId).classList.add('hidden');
        };
        
        // 渲染物種標籤
        const renderSpeciesTags = (species) => {
            if (!species || species.length === 0) return '';
            return species.map(s => {
                let colorClass;
                switch(s) {
                    case '軟絲': colorClass = 'bg-pink-100 text-pink-700'; break;
                    case '透抽': colorClass = 'bg-sky-100 text-sky-700'; break;
                    case '章魚': colorClass = 'bg-orange-100 text-orange-700'; break;
                    case '魷魚': colorClass = 'bg-indigo-100 text-indigo-700'; break;
                    default: colorClass = 'bg-gray-100 text-gray-700';
                }
                return `<span class="species-tag ${colorClass}">${s}</span>`;
            }).join('');
        };

        // 渲染單一私人釣點卡片
        const renderPrivateSpotCard = (spot) => {
            const timestamp = spot.timestamp?.toDate ? spot.timestamp.toDate() : new Date();
            const dateString = timestamp.toLocaleDateString('zh-TW', { year: 'numeric', month: '2-digit', day: '2-digit' });

            return `
                <div class="card border border-teal-200 p-4 space-y-2" id="spot-${spot.id}">
                    <div class="flex justify-between items-start">
                        <h3 class="text-lg font-bold text-gray-800">${spot.name}</h3>
                        <div class="flex space-x-2">
                            <button onclick="editSpot('${spot.id}')" class="text-blue-500 hover:text-blue-700 p-1 rounded-full hover:bg-blue-50">
                                <i data-lucide="square-pen" class="w-4 h-4"></i>
                            </button>
                            <button onclick="confirmDelete('${spot.id}')" class="text-red-500 hover:text-red-700 p-1 rounded-full hover:bg-red-50">
                                <i data-lucide="trash-2" class="w-4 h-4"></i>
                            </button>
                        </div>
                    </div>
                    <div class="text-sm text-gray-500">
                        最後更新：${dateString}
                    </div>
                    <div class="flex flex-wrap items-center">
                        ${renderSpeciesTags(spot.species)}
                    </div>
                    <p class="text-gray-600 border-t pt-2 mt-2">${spot.notes || '無備註'}</p>
                </div>
            `;
        };

        // 渲染熱門釣點列表
        const renderHotspots = () => {
            const listContainer = document.getElementById('hotspot-list');
            listContainer.innerHTML = MOCK_HOTSPOTS.map(spot => `
                <div class="card border border-gray-200 p-4 space-y-2">
                    <h3 class="text-lg font-bold text-gray-800">${spot.name}</h3>
                    <div class="text-sm text-gray-500">
                        <i data-lucide="calendar" class="w-4 h-4 inline mr-1"></i>
                        最後回報：${spot.date}
                    </div>
                    <div class="flex flex-wrap items-center">
                        ${renderSpeciesTags(spot.species)}
                    </div>
                    <p class="text-gray-600 border-t pt-2 mt-2">地點：${spot.location} | 備註：${spot.notes}</p>
                </div>
            `).join('');
            lucide.createIcons();
        };

        // --- Firebase 相關函數 ---
        
        // 1. 初始化
        const initializeFirebase = async () => {
            if (FIREBASE_CONFIG) {
                app = initializeApp(FIREBASE_CONFIG);
                db = getFirestore(app);
                auth = getAuth(app);
                
                document.getElementById('loading-indicator').classList.remove('hidden');

                try {
                    // 使用 custom token 登入，如果沒有則匿名登入
                    if (INITIAL_AUTH_TOKEN) {
                        await signInWithCustomToken(auth, INITIAL_AUTH_TOKEN);
                        console.log("Firebase: Signed in with custom token.");
                    } else {
                        await signInAnonymously(auth);
                        console.log("Firebase: Signed in anonymously.");
                    }
                } catch (error) {
                    console.error("Firebase Auth Error:", error);
                    // 即使登入失敗，也設置 onAuthStateChanged 監聽器
                }
                
                // 設置認證狀態監聽器
                onAuthStateChanged(auth, (user) => {
                    document.getElementById('loading-indicator').classList.add('hidden');
                    if (user) {
                        currentUserId = user.uid;
                        document.getElementById('current-user-id').textContent = currentUserId;
                        console.log("Firestore ready. Current User ID:", currentUserId);
                        // 認證成功後，開始監聽資料
                        if (db) {
                            listenForPrivateSpots(currentUserId);
                        }
                    } else {
                        currentUserId = null;
                        document.getElementById('current-user-id').textContent = '未登入 (匿名模式)';
                        console.log("User signed out or failed to sign in.");
                    }
                });

            } else {
                console.error("Firebase config is missing.");
                document.getElementById('current-user-id').textContent = 'Firebase 配置錯誤';
            }
        };

        // 2. 監聽私人釣點 (即時同步)
        const listenForPrivateSpots = (userId) => {
            const q = query(collection(db, privateCollectionPath(userId)));

            onSnapshot(q, (snapshot) => {
                const listContainer = document.getElementById('private-spots-list');
                const noSpotsMessage = document.getElementById('no-private-spots');
                let spotsHtml = '';
                let hasSpots = false;

                snapshot.docChanges().forEach((change) => {
                    const spot = { id: change.doc.id, ...change.doc.data() };

                    if (change.type === "added") {
                        spotsHtml += renderPrivateSpotCard(spot);
                        hasSpots = true;
                    }
                    if (change.type === "modified") {
                        // 找到並替換修改後的卡片
                        const existingCard = document.getElementById(`spot-${spot.id}`);
                        if (existingCard) {
                            existingCard.outerHTML = renderPrivateSpotCard(spot);
                        }
                        hasSpots = true;
                    }
                    if (change.type === "removed") {
                        // 移除卡片
                        const existingCard = document.getElementById(`spot-${spot.id}`);
                        if (existingCard) {
                            existingCard.remove();
                        }
                    }
                });
                
                // 如果是第一次載入，或者有新增/刪除操作，重新渲染整個列表
                if (snapshot.docChanges().length > 0 || snapshot.empty) {
                    reRenderPrivateSpots(snapshot);
                }
            });
        };

        const reRenderPrivateSpots = (snapshot) => {
            const listContainer = document.getElementById('private-spots-list');
            const noSpotsMessage = document.getElementById('no-private-spots');
            
            if (snapshot.empty) {
                noSpotsMessage.classList.remove('hidden');
                listContainer.innerHTML = '';
            } else {
                noSpotsMessage.classList.add('hidden');
                listContainer.innerHTML = snapshot.docs.map(doc => renderPrivateSpotCard({ id: doc.id, ...doc.data() })).join('');
            }
            lucide.createIcons();
        }


        // 3. 儲存/更新釣點
        window.saveSpot = async (event) => {
            event.preventDefault();
            
            if (!currentUserId || !db) {
                console.error("Firebase or user not initialized.");
                // 這裡應該顯示一個友善的錯誤訊息給用戶
                return;
            }

            const spotId = document.getElementById('spot-id').value;
            const name = document.getElementById('spot-name').value.trim();
            const notes = document.getElementById('spot-notes').value.trim();
            const species = Array.from(document.querySelectorAll('input[name="target-species"]:checked')).map(el => el.value);

            if (!name) {
                alert("請輸入釣點名稱/地點！");
                return;
            }

            const spotData = {
                name,
                notes,
                species,
                timestamp: serverTimestamp()
            };

            const saveButton = document.getElementById('save-button');
            saveButton.disabled = true;
            saveButton.textContent = '儲存中...';

            try {
                if (spotId) {
                    // 更新現有釣點
                    const docRef = doc(db, privateCollectionPath(currentUserId), spotId);
                    await updateDoc(docRef, spotData);
                    console.log("Document updated successfully:", spotId);
                } else {
                    // 新增釣點
                    await addDoc(collection(db, privateCollectionPath(currentUserId)), spotData);
                    console.log("New document added successfully.");
                }
                closeModal('add-edit-modal');
            } catch (error) {
                console.error("Error saving document:", error);
                // 顯示錯誤訊息
            } finally {
                saveButton.disabled = false;
                saveButton.textContent = '儲存記錄';
            }
        };

        // 4. 編輯釣點 (取得資料並打開 Modal)
        window.editSpot = async (spotId) => {
            if (!currentUserId || !db) return;
            try {
                const docRef = doc(db, privateCollectionPath(currentUserId), spotId);
                const docSnap = await getDoc(docRef);

                if (docSnap.exists()) {
                    const spotData = { id: docSnap.id, ...docSnap.data() };
                    openModal('add-edit-modal', spotData);
                } else {
                    console.warn("No such document to edit!");
                }
            } catch (error) {
                console.error("Error fetching document for edit:", error);
            }
        };


        // 5. 確認刪除
        window.confirmDelete = (spotId) => {
            openModal('confirm-delete-modal', { id: spotId });
        };

        // 6. 執行刪除
        const deleteSpot = async (spotId) => {
            if (!currentUserId || !db) return;
            
            const deleteButton = document.getElementById('confirm-delete-button');
            deleteButton.disabled = true;
            deleteButton.textContent = '刪除中...';

            try {
                await deleteDoc(doc(db, privateCollectionPath(currentUserId), spotId));
                console.log("Document successfully deleted!");
                closeModal('confirm-delete-modal');
            } catch (error) {
                console.error("Error removing document: ", error);
            } finally {
                deleteButton.disabled = false;
                deleteButton.textContent = '確認刪除';
            }
        };


        // --- 應用程式啟動點 ---
        window.onload = () => {
            initializeFirebase();
            renderHotspots(); // 載入模擬熱門釣點
            switchTab('private'); // 預設顯示我的記錄頁面
        };

        // 確保 Lucide icons 在動態內容載入後也能正確顯示
        lucide.createIcons();

    </script>
</body>
</html>
