# -
動画からランダムなタイミングでの切抜き画像を複数生成します

<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>動画ランダムコマ切り出しツール (拡張版)</title>
    <style>
        :root {
            --bg-color: #f8f9fa;
            --card-bg: #ffffff;
            --text-color: #212529;
            --primary-color: #0d6efd;
            --border-color: #dee2e6;
        }

        body {
            font-family: 'Helvetica Neue', Arial, sans-serif;
            background-color: var(--bg-color);
            color: var(--text-color);
            margin: 0;
            padding: 20px;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
        }

        header {
            text-align: center;
            margin-bottom: 30px;
        }

        .upload-area {
            background-color: var(--card-bg);
            border: 2px dashed var(--border-color);
            border-radius: 8px;
            padding: 40px;
            text-align: center;
            cursor: pointer;
            transition: border-color 0.2s;
            margin-bottom: 20px;
        }

        .upload-area:hover {
            border-color: var(--primary-color);
        }

        #fileInput {
            display: none;
        }

        .info-panel {
            background-color: var(--card-bg);
            border: 1px solid var(--border-color);
            border-radius: 8px;
            padding: 15px 20px;
            margin-bottom: 25px;
            display: none;
        }

        .grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            gap: 20px;
        }

        .card {
            background-color: var(--card-bg);
            border: 1px solid var(--border-color);
            border-radius: 8px;
            overflow: hidden;
            box-shadow: 0 2px 4px rgba(0,0,0,0.05);
            display: flex;
            flex-direction: column;
        }

        .card img {
            width: 100%;
            height: auto;
            aspect-ratio: 16 / 9;
            object-fit: cover;
            background-color: #000;
            cursor: zoom-in; /* 拡大できることを示すカーソル */
            transition: opacity 0.2s;
        }

        .card img:hover {
            opacity: 0.9;
        }

        .card-body {
            padding: 12px;
            display: flex;
            flex-direction: column;
            gap: 8px;
            margin-top: auto;
        }

        .time-label {
            font-size: 0.85rem;
            color: #6c757d;
        }

        .btn {
            background-color: var(--primary-color);
            color: white;
            border: none;
            padding: 8px 12px;
            border-radius: 4px;
            cursor: pointer;
            font-size: 0.9rem;
            text-decoration: none;
            text-align: center;
            transition: background-color 0.2s;
        }

        .btn:hover {
            background-color: #0b5ed7;
        }

        /* --- 拡大表示用モーダル（LightBox風）のスタイル --- */
        .modal {
            display: none; /* 初期状態は非表示 */
            position: fixed;
            z-index: 1000;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(0, 0, 0, 0.85); /* 背景を暗く */
            justify-content: center;
            align-items: center;
            cursor: zoom-out; /* クリックで閉じられることを示すカーソル */
        }

        .modal-content {
            max-width: 90%;
            max-height: 90%;
            object-fit: contain;
            border-radius: 4px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.5);
            animation: fadeIn 0.2s ease-out;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: scale(0.95); }
            to { opacity: 1; transform: scale(1); }
        }

        /* 隠し要素（動画処理用） */
        #videoSnapshot {
            display: none;
        }
    </style>
</head>
<body>

<div class="container">
    <header>
        <h1>動画ランダムコマ切り出しツール</h1>
        <p>動画をアップロードすると、動画の長さに応じた枚数の画像をランダムに抽出します（画像クリックで拡大表示）。</p>
    </header>

    <!-- アップロードエリア -->
    <div class="upload-area" id="dropZone" onclick="document.getElementById('fileInput').click()">
        <p>ここに動画ファイルをドラッグ＆ドロップ、またはクリックして選択</p>
        <input type="file" id="fileInput" accept="video/*">
    </div>

    <!-- ステータス情報 -->
    <div class="info-panel" id="infoPanel">
        <strong>動画解析結果:</strong> 
        <span id="videoDuration">--</span>秒 | 
        抽出枚数 (3 × ln(秒)): <strong id="imageCount">--</strong>枚
        <p id="loadingStatus" style="margin: 5px 0 0 0; color: var(--primary-color); display: none;">画像を生成中...</p>
    </div>

    <!-- 画像プレビューグリッド -->
    <div class="grid" id="previewGrid"></div>
</div>

<!-- 拡大表示用モーダル -->
<div id="imageModal" class="modal" onclick="closeModal()">
    <img id="modalImage" class="modal-content" alt="拡大画像">
</div>

<!-- キャプチャ処理用の隠しビデオ/キャンバス -->
<video id="videoSnapshot" preload="metadata" muted playsinline></video>
<canvas id="canvasSnapshot" style="display: none;"></canvas>

<script>
    const fileInput = document.getElementById('fileInput');
    const dropZone = document.getElementById('dropZone');
    const video = document.getElementById('videoSnapshot');
    const canvas = document.getElementById('canvasSnapshot');
    const ctx = canvas.getContext('2d');
    
    const infoPanel = document.getElementById('infoPanel');
    const videoDurationEl = document.getElementById('videoDuration');
    const imageCountEl = document.getElementById('imageCount');
    const loadingStatus = document.getElementById('loadingStatus');
    const previewGrid = document.getElementById('previewGrid');

    // モーダル用要素
    const imageModal = document.getElementById('imageModal');
    const modalImage = document.getElementById('modalImage');

    // ドラッグ&ドロップの処理
    dropZone.addEventListener('dragover', (e) => { e.preventDefault(); });
    dropZone.addEventListener('drop', (e) => {
        e.preventDefault();
        if (e.dataTransfer.files.length > 0) {
            handleVideoSelect(e.dataTransfer.files[0]);
        }
    });

    fileInput.addEventListener('change', (e) => {
        if (e.target.files.length > 0) {
            handleVideoSelect(e.target.files[0]);
        }
    });

    function handleVideoSelect(file) {
        if (!file.type.startsWith('video/')) {
            alert('動画ファイルを選択してください。');
            return;
        }
        const fileURL = URL.createObjectURL(file);
        video.src = fileURL;
        previewGrid.innerHTML = '';
        infoPanel.style.display = 'block';
        loadingStatus.style.display = 'block';
    }

    // 動画のメタデータが読み込まれたら処理開始
    video.addEventListener('loadedmetadata', async () => {
        const duration = video.duration;
        videoDurationEl.textContent = duration.toFixed(2);

        // 対数関数による枚数決定: 3 * ln(duration) 最低1枚、最大100枚に拡張
        let count = Math.floor(3 * Math.log(duration));
        count = Math.max(1, Math.min(count, 100)); 
        imageCountEl.textContent = count;

        // ランダムな再生時間を生成（昇順ソート）
        const randomTimes = [];
        for (let i = 0; i < count; i++) {
            const randTime = Math.random() * (duration - 2) + 1;
            randomTimes.push(randTime);
        }
        randomTimes.sort((a, b) => a - b);

        // 各時間の画像を順番にキャプチャ
        for (let i = 0; i < randomTimes.length; i++) {
            const time = randomTimes[i];
            const dataUrl = await captureFrame(time);
            createPreviewCard(dataUrl, time, i + 1);
        }

        loadingStatus.style.display = 'none';
    });

    // 指定された時間のフレームをキャプチャするプロミス関数
    function captureFrame(time) {
        return new Promise((resolve) => {
            video.currentTime = time;
            
            const onSeeked = () => {
                video.removeEventListener('seeked', onSeeked);
                
                canvas.width = video.videoWidth;
                canvas.height = video.videoHeight;
                
                ctx.drawImage(video, 0, 0, canvas.width, canvas.height);
                resolve(canvas.toDataURL('image/jpeg', 0.85));
            };
            
            video.addEventListener('seeked', onSeeked);
        });
    }

    function formatTime(seconds) {
        const min = Math.floor(seconds / 60);
        const sec = Math.floor(seconds % 60).toString().padStart(2, '0');
        return `${min}:${sec}`;
    }

    // プレビューカードを画面に生成
    function createPreviewCard(dataUrl, time, index) {
        const card = document.createElement('div');
        card.className = 'card';

        const img = document.createElement('img');
        img.src = dataUrl;
        img.alt = `切り抜き ${index}`;
        // 🌟 クリックイベントを追加：拡大表示用関数を呼び出す
        img.addEventListener('click', () => openModal(dataUrl));

        const cardBody = document.createElement('div');
        cardBody.className = 'card-body';

        const timeLabel = document.createElement('span');
        timeLabel.className = 'time-label';
        timeLabel.textContent = `再生時間: ${formatTime(time)} (${time.toFixed(1)}秒)`;

        const downloadBtn = document.createElement('a');
        downloadBtn.className = 'btn';
        downloadBtn.textContent = 'この画像を保存';
        downloadBtn.href = dataUrl;
        downloadBtn.download = `snapshot_${formatTime(time).replace(':', '-')}.jpg`;

        cardBody.appendChild(timeLabel);
        cardBody.appendChild(downloadBtn);
        card.appendChild(img);
        card.appendChild(cardBody);
        
        previewGrid.appendChild(card);
    }

    // 🌟 拡大モーダルを開く関数
    function openModal(src) {
        modalImage.src = src;
        imageModal.style.display = 'flex';
        document.body.style.overflow = 'hidden'; // 背後のスクロールを禁止にする
    }

    // 🌟 拡大モーダルを閉じる関数
    function closeModal() {
        imageModal.style.display = 'none';
        modalImage.src = '';
        document.body.style.overflow = ''; // スクロール禁止を解除
    }
</script>

</body>
</html>
