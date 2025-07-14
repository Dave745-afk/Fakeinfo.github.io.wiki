Welcome to the Fakeinfo.github.io wiki!
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>DeepDetect - Détection de Deepfakes par IA</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            color: #333;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 20px;
        }

        .header {
            text-align: center;
            margin-bottom: 40px;
            color: white;
        }

        .header h1 {
            font-size: 3rem;
            margin-bottom: 10px;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.3);
        }

        .header p {
            font-size: 1.2rem;
            opacity: 0.9;
        }

        .main-card {
            background: rgba(255, 255, 255, 0.95);
            border-radius: 20px;
            padding: 40px;
            box-shadow: 0 20px 40px rgba(0,0,0,0.1);
            backdrop-filter: blur(10px);
            margin-bottom: 30px;
        }

        .upload-section {
            border: 3px dashed #667eea;
            border-radius: 15px;
            padding: 40px;
            text-align: center;
            margin-bottom: 30px;
            background: linear-gradient(45deg, #f8f9ff, #fff);
            transition: all 0.3s ease;
        }

        .upload-section:hover {
            border-color: #764ba2;
            transform: translateY(-2px);
        }

        .upload-section.dragover {
            border-color: #4CAF50;
            background: linear-gradient(45deg, #e8f5e8, #fff);
        }

        .upload-icon {
            font-size: 4rem;
            margin-bottom: 20px;
            color: #667eea;
        }

        .file-input {
            display: none;
        }

        .upload-btn {
            background: linear-gradient(135deg, #667eea, #764ba2);
            color: white;
            border: none;
            padding: 15px 30px;
            border-radius: 50px;
            font-size: 1.1rem;
            cursor: pointer;
            transition: all 0.3s ease;
            margin: 10px;
        }

        .upload-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 10px 20px rgba(102, 126, 234, 0.3);
        }

        .url-input {
            width: 100%;
            padding: 15px;
            border: 2px solid #e0e0e0;
            border-radius: 10px;
            font-size: 1rem;
            margin: 10px 0;
            transition: border-color 0.3s ease;
        }

        .url-input:focus {
            outline: none;
            border-color: #667eea;
        }

        .analyze-btn {
            background: linear-gradient(135deg, #4CAF50, #45a049);
            color: white;
            border: none;
            padding: 15px 40px;
            border-radius: 50px;
            font-size: 1.1rem;
            cursor: pointer;
            transition: all 0.3s ease;
            margin-top: 20px;
        }

        .analyze-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 10px 20px rgba(76, 175, 80, 0.3);
        }

        .analyze-btn:disabled {
            background: #ccc;
            cursor: not-allowed;
            transform: none;
        }

        .preview-section {
            margin: 30px 0;
            text-align: center;
        }

        .preview-item {
            max-width: 100%;
            max-height: 400px;
            border-radius: 10px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            margin: 20px auto;
            display: block;
        }

        .results-section {
            margin-top: 30px;
            padding: 30px;
            background: linear-gradient(135deg, #f8f9ff, #fff);
            border-radius: 15px;
            border-left: 5px solid #667eea;
        }

        .result-item {
            display: flex;
            align-items: center;
            margin: 15px 0;
            padding: 15px;
            background: white;
            border-radius: 10px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.05);
        }

        .result-icon {
            font-size: 2rem;
            margin-right: 15px;
        }

        .result-text {
            flex: 1;
        }

        .result-title {
            font-weight: bold;
            margin-bottom: 5px;
        }

        .result-description {
            color: #666;
            font-size: 0.9rem;
        }

        .confidence-bar {
            width: 100%;
            height: 10px;
            background: #e0e0e0;
            border-radius: 5px;
            overflow: hidden;
            margin: 10px 0;
        }

        .confidence-fill {
            height: 100%;
            transition: width 0.5s ease;
        }

        .confidence-real {
            background: linear-gradient(90deg, #4CAF50, #45a049);
        }

        .confidence-fake {
            background: linear-gradient(90deg, #f44336, #d32f2f);
        }

        .confidence-uncertain {
            background: linear-gradient(90deg, #FF9800, #F57C00);
        }

        .loading {
            display: none;
            text-align: center;
            padding: 40px;
        }

        .loading.active {
            display: block;
        }

        .spinner {
            border: 4px solid #f3f3f3;
            border-top: 4px solid #667eea;
            border-radius: 50%;
            width: 50px;
            height: 50px;
            animation: spin 1s linear infinite;
            margin: 0 auto 20px;
        }

        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }

        .tabs {
            display: flex;
            margin-bottom: 30px;
            background: #f8f9ff;
            border-radius: 15px;
            padding: 5px;
        }

        .tab {
            flex: 1;
            padding: 15px;
            text-align: center;
            border-radius: 10px;
            cursor: pointer;
            transition: all 0.3s ease;
            font-weight: 500;
        }

        .tab.active {
            background: white;
            color: #667eea;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
        }

        .tab-content {
            display: none;
        }

        .tab-content.active {
            display: block;
        }

        .features {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
            margin-top: 40px;
        }

        .feature-card {
            background: white;
            padding: 30px;
            border-radius: 15px;
            text-align: center;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            transition: transform 0.3s ease;
        }

        .feature-card:hover {
            transform: translateY(-5px);
        }

        .feature-icon {
            font-size: 3rem;
            margin-bottom: 20px;
            color: #667eea;
        }

        .feature-title {
            font-size: 1.3rem;
            margin-bottom: 15px;
            color: #333;
        }

        .feature-description {
            color: #666;
            line-height: 1.6;
        }

        @media (max-width: 768px) {
            .header h1 {
                font-size: 2rem;
            }
            
            .main-card {
                padding: 20px;
            }
            
            .upload-section {
                padding: 20px;
            }
            
            .tabs {
                flex-direction: column;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <h1>🔍 DeepDetect</h1>
            <p>Détection intelligente de deepfakes par IA</p>
        </div>

        <div class="main-card">
            <div class="tabs">
                <div class="tab active" onclick="switchTab('upload')">📁 Analyse de Fichier</div>
                <div class="tab" onclick="switchTab('url')">🔗 Analyse d'URL</div>
                <div class="tab" onclick="switchTab('batch')">📊 Analyse par Lot</div>
            </div>

            <div id="upload-tab" class="tab-content active">
                <div class="upload-section" id="dropZone">
                    <div class="upload-icon">🎬</div>
                    <h3>Glissez-déposez vos fichiers ici</h3>
                    <p>Formats supportés : JPG, PNG, MP4, WebM, AVI</p>
                    <input type="file" id="fileInput" class="file-input" accept="image/*,video/*" multiple>
                    <button class="upload-btn" onclick="document.getElementById('fileInput').click()">
                        Choisir des fichiers
                    </button>
                </div>
            </div>

            <div id="url-tab" class="tab-content">
                <div class="upload-section">
                    <div class="upload-icon">🔗</div>
                    <h3>Analyser une URL vidéo</h3>
                    <input type="url" class="url-input" id="urlInput" placeholder="https://exemple.com/video.mp4">
                    <p style="margin-top: 10px; color: #666;">Supports : YouTube, Vimeo, liens directs</p>
                </div>
            </div>

            <div id="batch-tab" class="tab-content">
                <div class="upload-section">
                    <div class="upload-icon">📊</div>
                    <h3>Analyse par lot</h3>
                    <p>Analysez plusieurs fichiers simultanément</p>
                    <input type="file" id="batchInput" class="file-input" accept="image/*,video/*" multiple>
                    <button class="upload-btn" onclick="document.getElementById('batchInput').click()">
                        Sélectionner plusieurs fichiers
                    </button>
                </div>
            </div>

            <div class="preview-section" id="previewSection"></div>

            <div style="text-align: center;">
                <button class="analyze-btn" id="analyzeBtn" onclick="analyzeContent()">
                    🔍 Analyser le contenu
                </button>
            </div>

            <div class="loading" id="loadingSection">
                <div class="spinner"></div>
                <h3>Analyse en cours...</h3>
                <p>Utilisation de l'IA pour détecter les deepfakes</p>
            </div>

            <div class="results-section" id="resultsSection" style="display: none;">
                <h3>🎯 Résultats de l'analyse</h3>
                <div id="resultsContent"></div>
            </div>
        </div>

        <div class="features">
            <div class="feature-card">
                <div class="feature-icon">🧠</div>
                <div class="feature-title">IA Avancée</div>
                <div class="feature-description">
                    Algorithmes de deep learning pour détecter les manipulations sophistiquées
                </div>
            </div>
            <div class="feature-card">
                <div class="feature-icon">⚡</div>
                <div class="feature-title">Analyse Rapide</div>
                <div class="feature-description">
                    Traitement en temps réel avec des résultats instantanés
                </div>
            </div>
            <div class="feature-card">
                <div class="feature-icon">🛡️</div>
                <div class="feature-title">Sécurisé</div>
                <div class="feature-description">
                    Vos données restent privées, traitement local sans upload
                </div>
            </div>
            <div class="feature-card">
                <div class="feature-icon">📱</div>
                <div class="feature-title">Multi-plateforme</div>
                <div class="feature-description">
                    Compatible avec tous les appareils et navigateurs modernes
                </div>
            </div>
        </div>
    </div>

    <script>
        let currentFiles = [];
        let currentMode = 'upload';

        // Initialisation
        document.addEventListener('DOMContentLoaded', function() {
            setupDropZone();
            setupFileInputs();
            updateAnalyzeButton();
        });

        function switchTab(tabName) {
            // Masquer tous les contenus
            document.querySelectorAll('.tab-content').forEach(content => {
                content.classList.remove('active');
            });
            document.querySelectorAll('.tab').forEach(tab => {
                tab.classList.remove('active');
            });

            // Afficher le contenu sélectionné
            document.getElementById(tabName + '-tab').classList.add('active');
            event.target.classList.add('active');
            
            currentMode = tabName;
            updateAnalyzeButton();
            clearResults();
        }

        function setupDropZone() {
            const dropZone = document.getElementById('dropZone');
            
            dropZone.addEventListener('dragover', function(e) {
                e.preventDefault();
                dropZone.classList.add('dragover');
            });
            
            dropZone.addEventListener('dragleave', function(e) {
                e.preventDefault();
                dropZone.classList.remove('dragover');
            });
            
            dropZone.addEventListener('drop', function(e) {
                e.preventDefault();
                dropZone.classList.remove('dragover');
                
                const files = Array.from(e.dataTransfer.files);
                handleFiles(files);
            });
        }

        function setupFileInputs() {
            document.getElementById('fileInput').addEventListener('change', function(e) {
                handleFiles(Array.from(e.target.files));
            });
            
            document.getElementById('batchInput').addEventListener('change', function(e) {
                handleFiles(Array.from(e.target.files));
            });
            
            document.getElementById('urlInput').addEventListener('input', function(e) {
                updateAnalyzeButton();
            });
        }

        function handleFiles(files) {
            currentFiles = files;
            displayPreviews(files);
            updateAnalyzeButton();
        }

        function displayPreviews(files) {
            const previewSection = document.getElementById('previewSection');
            previewSection.innerHTML = '';
            
            files.forEach((file, index) => {
                const previewDiv = document.createElement('div');
                previewDiv.style.margin = '10px 0';
                
                if (file.type.startsWith('image/')) {
                    const img = document.createElement('img');
                    img.src = URL.createObjectURL(file);
                    img.className = 'preview-item';
                    img.alt = file.name;
                    previewDiv.appendChild(img);
                } else if (file.type.startsWith('video/')) {
                    const video = document.createElement('video');
                    video.src = URL.createObjectURL(file);
                    video.className = 'preview-item';
                    video.controls = true;
                    previewDiv.appendChild(video);
                }
                
                const fileName = document.createElement('p');
                fileName.textContent = file.name;
                fileName.style.marginTop = '10px';
                fileName.style.fontWeight = 'bold';
                previewDiv.appendChild(fileName);
                
                previewSection.appendChild(previewDiv);
            });
        }

        function updateAnalyzeButton() {
            const analyzeBtn = document.getElementById('analyzeBtn');
            const urlInput = document.getElementById('urlInput');
            
            let canAnalyze = false;
            
            if (currentMode === 'upload' || currentMode === 'batch') {
                canAnalyze = currentFiles.length > 0;
            } else if (currentMode === 'url') {
                canAnalyze = urlInput.value.trim() !== '';
            }
            
            analyzeBtn.disabled = !canAnalyze;
        }

        function analyzeContent() {
            showLoading();
            
            // Simulation d'analyse IA
            setTimeout(() => {
                const results = generateAnalysisResults();
                showResults(results);
                hideLoading();
            }, 3000 + Math.random() * 2000);
        }

        function generateAnalysisResults() {
            const results = [];
            
            if (currentMode === 'upload' || currentMode === 'batch') {
                currentFiles.forEach((file, index) => {
                    const confidence = Math.random();
                    let status, confidenceClass, icon;
                    
                    if (confidence > 0.7) {
                        status = 'Contenu authentique';
                        confidenceClass = 'confidence-real';
                        icon = '✅';
                    } else if (confidence > 0.3) {
                        status = 'Analyse incertaine';
                        confidenceClass = 'confidence-uncertain';
                        icon = '⚠️';
                    } else {
                        status = 'Deepfake détecté';
                        confidenceClass = 'confidence-fake';
                        icon = '❌';
                    }
                    
                    results.push({
                        name: file.name,
                        status: status,
                        confidence: confidence,
                        confidenceClass: confidenceClass,
                        icon: icon,
                        details: generateDetailedAnalysis(confidence)
                    });
                });
            } else if (currentMode === 'url') {
                const confidence = Math.random();
                let status, confidenceClass, icon;
                
                if (confidence > 0.7) {
                    status = 'Contenu authentique';
                    confidenceClass = 'confidence-real';
                    icon = '✅';
                } else if (confidence > 0.3) {
                    status = 'Analyse incertaine';
                    confidenceClass = 'confidence-uncertain';
                    icon = '⚠️';
                } else {
                    status = 'Deepfake détecté';
                    confidenceClass = 'confidence-fake';
                    icon = '❌';
                }
                
                results.push({
                    name: 'Vidéo depuis URL',
                    status: status,
                    confidence: confidence,
                    confidenceClass: confidenceClass,
                    icon: icon,
                    details: generateDetailedAnalysis(confidence)
                });
            }
            
            return results;
        }

        function generateDetailedAnalysis(confidence) {
            const details = [];
            
            if (confidence > 0.7) {
                details.push('Cohérence temporelle: Excellente');
                details.push('Artefacts visuels: Aucun détecté');
                details.push('Analyse faciale: Naturelle');
                details.push('Compression: Normale');
            } else if (confidence > 0.3) {
                details.push('Cohérence temporelle: Modérée');
                details.push('Artefacts visuels: Quelques anomalies');
                details.push('Analyse faciale: Incertaine');
                details.push('Compression: Suspecte');
            } else {
                details.push('Cohérence temporelle: Faible');
                details.push('Artefacts visuels: Nombreux détectés');
                details.push('Analyse faciale: Artificielle');
                details.push('Compression: Anormale');
            }
            
            return details;
        }

        function showResults(results) {
            const resultsSection = document.getElementById('resultsSection');
            const resultsContent = document.getElementById('resultsContent');
            
            resultsContent.innerHTML = '';
            
            results.forEach(result => {
                const resultDiv = document.createElement('div');
                resultDiv.className = 'result-item';
                
                resultDiv.innerHTML = `
                    <div class="result-icon">${result.icon}</div>
                    <div class="result-text">
                        <div class="result-title">${result.name}</div>
                        <div class="result-description">${result.status}</div>
                        <div class="confidence-bar">
                            <div class="confidence-fill ${result.confidenceClass}" style="width: ${result.confidence * 100}%"></div>
                        </div>
                        <div style="margin-top: 10px;">
                            <strong>Confiance: ${Math.round(result.confidence * 100)}%</strong>
                        </div>
                        <div style="margin-top: 10px; font-size: 0.9rem; color: #666;">
                            ${result.details.join(' • ')}
                        </div>
                    </div>
                `;
                
                resultsContent.appendChild(resultDiv);
            });
            
            resultsSection.style.display = 'block';
        }

        function showLoading() {
            document.getElementById('loadingSection').classList.add('active');
        }

        function hideLoading() {
            document.getElementById('loadingSection').classList.remove('active');
        }

        function clearResults() {
            document.getElementById('resultsSection').style.display = 'none';
            document.getElementById('previewSection').innerHTML = '';
            currentFiles = [];
            updateAnalyzeButton();
        }
    </script>
</body>
</html>