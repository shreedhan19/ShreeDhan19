
<html lang="hi">
<head>
<meta charset="UTF-8"></meta>
<meta content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" name="viewport"></meta>
<meta content="#6C5CE7" name="theme-color"></meta>
<title>PixelShrink Pro — फ़ोटो कंप्रेसर (1–12 KB)</title>
<style>
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; -webkit-tap-highlight-color: transparent; }
:root {
  --primary: #6C5CE7;
  --primary-dark: #5A4BD1;
  --primary-light: #A29BFE;
  --accent: #00B894;
  --accent-dark: #009B7A;
  --danger: #E17055;
  --warning: #FDCB6E;
  --text-dark: #2D3436;
  --text-mid: #636E72;
  --text-light: #B2BEC3;
  --border-light: #DFE6E9;
  --shadow-sm: 0 2px 8px rgba(0,0,0,0.08);
  --shadow-md: 0 8px 24px rgba(0,0,0,0.12);
  --shadow-lg: 0 20px 48px rgba(0,0,0,0.18);
  --radius-sm: 8px;
  --radius-md: 12px;
  --radius-lg: 16px;
  --radius-xl: 22px;
}
html, body { height: 100%; overflow-x: hidden; }
body {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  background-attachment: fixed;
  min-height: 100vh;
  display: flex;
  align-items: flex-start;
  justify-content: center;
  padding: 16px;
  color: var(--text-dark);
  line-height: 1.5;
  -webkit-font-smoothing: antialiased;
}
body::before {
  content: '';
  position: fixed;
  inset: 0;
  background: radial-gradient(circle at 30% 20%, rgba(255,255,255,0.12) 0%, transparent 40%),
              radial-gradient(circle at 70% 80%, rgba(255,255,255,0.08) 0%, transparent 40%);
  pointer-events: none;
  z-index: 0;
}
.container {
  position: relative;
  z-index: 1;
  background: #fff;
  border-radius: var(--radius-xl);
  box-shadow: var(--shadow-lg);
  padding: 24px 20px 28px;
  width: 100%;
  max-width: 460px;
  margin: auto;
  animation: containerIn 0.5s cubic-bezier(0.16, 1, 0.3, 1);
}
@keyframes containerIn { from { opacity: 0; transform: translateY(20px) scale(0.97); } to { opacity: 1; transform: translateY(0) scale(1); } }
.header { text-align: center; margin-bottom: 20px; }
.brand-row { display: flex; align-items: center; justify-content: center; gap: 8px; margin-bottom: 4px; }
.brand-icon {
  width: 36px; height: 36px;
  background: linear-gradient(135deg, var(--primary), var(--primary-light));
  border-radius: 10px;
  display: flex; align-items: center; justify-content: center;
  font-size: 20px;
  box-shadow: 0 4px 12px rgba(108, 92, 231, 0.35);
}
.brand-title {
  font-size: 21px; font-weight: 800; letter-spacing: -0.3px;
  background: linear-gradient(135deg, var(--primary), var(--primary-light));
  -webkit-background-clip: text; -webkit-text-fill-color: transparent; background-clip: text;
}
.brand-sub { font-size: 12.5px; color: var(--text-mid); font-weight: 500; margin-top: 2px; }
.drop-area {
  border: 2px dashed var(--primary-light);
  border-radius: var(--radius-lg);
  padding: 26px 14px;
  text-align: center;
  color: var(--text-mid);
  cursor: pointer;
  background: linear-gradient(180deg, #FAF8FF 0%, #F4F0FF 100%);
  transition: all 0.25s cubic-bezier(0.16, 1, 0.3, 1);
  position: relative; overflow: hidden;
}
.drop-area::before {
  content: ''; position: absolute; inset: 0;
  background: radial-gradient(circle at center, rgba(108, 92, 231, 0.08) 0%, transparent 70%);
  opacity: 0; transition: opacity 0.25s;
}
.drop-area:hover { border-color: var(--primary); background: linear-gradient(180deg, #F5F0FF 0%, #EEE6FF 100%); }
.drop-area:hover::before { opacity: 1; }
.drop-area:active { transform: scale(0.985); }
.drop-area.dragover { border-color: var(--primary); background: linear-gradient(180deg, #EDE5FF 0%, #E2D6FF 100%); transform: scale(1.01); }
.drop-icon { font-size: 40px; display: block; margin-bottom: 8px; transition: transform 0.25s; }
.drop-area:hover .drop-icon { transform: translateY(-3px) scale(1.05); }
.drop-title { font-size: 14.5px; font-weight: 700; color: var(--text-dark); margin-bottom: 3px; }
.drop-hint { font-size: 11.5px; color: var(--text-light); font-weight: 500; }
input[type="file"] { display: none; }
.preview-card {
  margin-top: 14px; border-radius: var(--radius-md);
  background: #F8F9FA; border: 1px solid var(--border-light);
  overflow: hidden; display: none;
  animation: fadeSlideIn 0.35s ease;
}
.preview-card.show { display: block; }
@keyframes fadeSlideIn { from { opacity: 0; transform: translateY(8px); } to { opacity: 1; transform: translateY(0); } }
.preview-inner { display: flex; gap: 12px; padding: 12px; align-items: center; }
.preview-thumb {
  width: 72px; height: 72px; border-radius: var(--radius-sm);
  object-fit: cover; background: #fff;
  border: 2px solid #fff; box-shadow: var(--shadow-sm); flex-shrink: 0;
}
.preview-meta { flex: 1; min-width: 0; }
.preview-name {
  font-size: 13px; font-weight: 700; color: var(--text-dark);
  white-space: nowrap; overflow: hidden; text-overflow: ellipsis; margin-bottom: 3px;
}
.preview-details { font-size: 11.5px; color: var(--text-mid); font-weight: 500; display: flex; flex-wrap: wrap; gap: 8px; }
.detail-chip {
  display: inline-flex; align-items: center; gap: 3px;
  background: #fff; padding: 2px 7px; border-radius: 6px; border: 1px solid var(--border-light);
}
.section-label {
  display: flex; align-items: center; justify-content: space-between;
  margin: 18px 0 10px; font-size: 13px; font-weight: 700; color: var(--text-dark);
}
.section-label .hint {
  font-size: 11px; font-weight: 600; color: var(--primary);
  background: #F0EAFF; padding: 2px 8px; border-radius: 10px;
}
.size-grid { display: grid; grid-template-columns: repeat(6, 1fr); gap: 6px; }
.size-btn {
  padding: 11px 2px;
  border: 2px solid #E8E4F5; background: #fff;
  border-radius: var(--radius-sm); cursor: pointer;
  font-size: 13px; font-weight: 700; color: var(--text-mid);
  transition: all 0.18s cubic-bezier(0.16, 1, 0.3, 1);
  font-family: inherit;
}
.size-btn:hover { border-color: var(--primary-light); color: var(--primary); transform: translateY(-1px); }
.size-btn:active { transform: scale(0.94); }
.size-btn.active {
  background: linear-gradient(135deg, var(--primary), var(--primary-light));
  color: #fff; border-color: var(--primary);
  box-shadow: 0 4px 12px rgba(108, 92, 231, 0.35);
  transform: translateY(-1px);
}
.size-btn .kb-unit { font-size: 9px; font-weight: 600; opacity: 0.7; margin-left: 1px; }
.size-btn.active .kb-unit { opacity: 0.9; }
.custom-row { display: flex; gap: 8px; align-items: center; margin-top: 10px; }
.custom-input-wrap { flex: 1; position: relative; display: flex; align-items: center; }
.custom-input-wrap .input-icon { position: absolute; left: 12px; font-size: 14px; color: var(--text-light); pointer-events: none; }
.custom-input {
  width: 100%; padding: 12px 44px 12px 36px;
  border: 2px solid #E8E4F5; border-radius: var(--radius-md);
  font-size: 14px; font-weight: 600; outline: none;
  transition: all 0.2s; font-family: inherit; color: var(--text-dark); background: #fff;
}
.custom-input:focus { border-color: var(--primary); box-shadow: 0 0 0 4px rgba(108, 92, 231, 0.1); }
.custom-input::placeholder { color: var(--text-light); font-weight: 500; }
.custom-suffix {
  position: absolute; right: 12px;
  font-size: 12px; font-weight: 700; color: var(--text-mid);
  pointer-events: none; background: #F0EAFF; padding: 2px 8px; border-radius: 6px;
}
.quality-info {
  margin-top: 14px; display: flex; align-items: center; justify-content: space-between;
  padding: 10px 12px; background: #F8F9FA; border-radius: var(--radius-md);
  border: 1px solid var(--border-light); font-size: 12px;
}
.quality-label { font-weight: 700; color: var(--text-mid); }
.quality-badge { font-weight: 800; padding: 3px 10px; border-radius: 12px; font-size: 11px; }
.quality-badge.low    { background: #FFE5E0; color: #D63031; }
.quality-badge.medium { background: #FFF4D6; color: #E17055; }
.quality-badge.good   { background: #E0F7F0; color: var(--accent-dark); }
.quality-badge.high   { background: #E0F0FF; color: #0984E3; }
.download-btn {
  width: 100%; margin-top: 18px; padding: 16px;
  background: linear-gradient(135deg, var(--accent) 0%, var(--accent-dark) 100%);
  color: #fff; border: none; border-radius: var(--radius-md);
  font-size: 16px; font-weight: 800; cursor: pointer;
  transition: all 0.2s cubic-bezier(0.16, 1, 0.3, 1);
  letter-spacing: 0.3px; position: relative; overflow: hidden;
  font-family: inherit; box-shadow: 0 4px 16px rgba(0, 184, 148, 0.35);
  display: flex; align-items: center; justify-content: center; gap: 8px;
}
.download-btn::after {
  content: ''; position: absolute; inset: 0;
  background: linear-gradient(135deg, rgba(255,255,255,0.15), transparent);
  opacity: 0; transition: opacity 0.2s;
}
.download-btn:hover::after { opacity: 1; }
.download-btn:hover { transform: translateY(-1px); box-shadow: 0 6px 20px rgba(0, 184, 148, 0.45); }
.download-btn:active { transform: scale(0.97); }
.download-btn:disabled { background: #D9D9D9; color: #999; cursor: not-allowed; transform: none; box-shadow: none; }
.btn-icon { font-size: 18px; }
.progress-wrap { margin-top: 12px; display: none; }
.progress-wrap.show { display: block; }
.progress-track { height: 6px; background: #E8E4F5; border-radius: 3px; overflow: hidden; position: relative; }
.progress-fill {
  height: 100%; width: 0%;
  background: linear-gradient(90deg, var(--primary), var(--primary-light));
  border-radius: 3px; transition: width 0.3s ease;
  position: relative; overflow: hidden;
}
.progress-fill::after {
  content: ''; position: absolute; inset: 0;
  background: linear-gradient(90deg, transparent, rgba(255,255,255,0.4), transparent);
  animation: shimmer 1.2s infinite;
}
@keyframes shimmer { from { transform: translateX(-100%); } to { transform: translateX(100%); } }
.progress-text { font-size: 11.5px; color: var(--text-mid); text-align: center; margin-top: 6px; font-weight: 600; }
.status {
  margin-top: 12px; font-size: 13px; text-align: center;
  min-height: 18px; color: var(--accent-dark); font-weight: 700;
  opacity: 0; transition: opacity 0.25s;
}
.status.show { opacity: 1; }
.status.error { color: var(--danger); }
.note {
  margin-top: 14px; padding: 10px 12px;
  background: #FFF9E6; border-left: 3px solid var(--warning);
  border-radius: 6px; font-size: 11.5px; color: #8B6914; line-height: 1.55; font-weight: 500;
}
.note strong { color: #6B5200; }
.popup-overlay {
  position: fixed; inset: 0;
  background: rgba(20, 20, 40, 0.55);
  backdrop-filter: blur(4px); -webkit-backdrop-filter: blur(4px);
  display: flex; align-items: center; justify-content: center;
  padding: 20px; z-index: 9999;
  opacity: 0; pointer-events: none; transition: opacity 0.3s ease;
}
.popup-overlay.show { opacity: 1; pointer-events: auto; }
.popup-card {
  background: #fff; border-radius: var(--radius-xl);
  padding: 30px 24px 24px; max-width: 340px; width: 100%;
  text-align: center; box-shadow: 0 24px 60px rgba(0,0,0,0.3);
  transform: scale(0.85) translateY(20px);
  transition: transform 0.4s cubic-bezier(0.16, 1, 0.3, 1);
  position: relative;
}
.popup-overlay.show .popup-card { transform: scale(1) translateY(0); }
.popup-check {
  width: 72px; height: 72px; margin: 0 auto 16px;
  background: linear-gradient(135deg, var(--accent), var(--accent-dark));
  border-radius: 50%; display: flex; align-items: center; justify-content: center;
  font-size: 38px; color: #fff;
  box-shadow: 0 8px 24px rgba(0, 184, 148, 0.4);
  animation: checkPop 0.5s cubic-bezier(0.34, 1.56, 0.64, 1) 0.1s both;
}
@keyframes checkPop { 0% { transform: scale(0); } 60% { transform: scale(1.15); } 100% { transform: scale(1); } }
.popup-title { font-size: 18px; font-weight: 800; color: var(--text-dark); margin-bottom: 6px; }
.popup-sub { font-size: 13px; color: var(--text-mid); line-height: 1.55; margin-bottom: 14px; font-weight: 500; }
.popup-sub strong { color: var(--accent-dark); font-weight: 800; }
.popup-detail { background: #F8F9FA; border-radius: var(--radius-md); padding: 12px 14px; margin-bottom: 18px; text-align: left; }
.popup-detail-row { display: flex; justify-content: space-between; align-items: center; font-size: 12.5px; padding: 4px 0; }
.popup-detail-row + .popup-detail-row { border-top: 1px dashed #E8E4F5; padding-top: 8px; margin-top: 4px; }
.popup-detail-label { color: var(--text-mid); font-weight: 600; }
.popup-detail-value { color: var(--text-dark); font-weight: 800; font-size: 12.5px; }
.popup-detail-value.green { color: var(--accent-dark); }
.popup-btn {
  width: 100%; padding: 13px;
  background: linear-gradient(135deg, var(--primary), var(--primary-light));
  color: #fff; border: none; border-radius: var(--radius-md);
  font-size: 15px; font-weight: 800; cursor: pointer;
  font-family: inherit; transition: all 0.2s;
}
.popup-btn:hover { transform: translateY(-1px); box-shadow: 0 6px 20px rgba(108, 92, 231, 0.4); }
.popup-btn:active { transform: scale(0.97); }
.popup-tip { margin-top: 12px; font-size: 11px; color: var(--text-light); font-weight: 500; line-height: 1.5; }
.confetti { position: absolute; top: 0; left: 0; width: 100%; height: 100%; pointer-events: none; overflow: hidden; border-radius: var(--radius-xl); }
.confetti-piece { position: absolute; width: 8px; height: 8px; border-radius: 2px; animation: confettiFall 1.6s ease-out forwards; }
@keyframes confettiFall {
  0% { transform: translateY(-20px) rotate(0deg); opacity: 1; }
  100% { transform: translateY(200px) rotate(360deg); opacity: 0; }
}
@media (max-width: 380px) { .size-grid { grid-template-columns: repeat(4, 1fr); } .container { padding: 20px 16px 24px; } .brand-title { font-size: 19px; } }
@media (min-width: 500px) { .container { padding: 30px 26px 34px; } }
</style>
</head>
<body>

<div class="container">
  <div class="header">
    <div class="brand-row">
      <div class="brand-icon">⚡</div>
      <div class="brand-title">PixelShrink Pro</div>
    </div>
    <div class="brand-sub">फ़ोटो को 1–12 KB में कंप्रेस करें • तुरंत डाउनलोड</div>
  </div>

  <div class="drop-area" id="dropArea">
    <span class="drop-icon">📷</span>
    <div class="drop-title">फ़ोटो चुनें</div>
    <div class="drop-hint">क्लिक करें या ड्रैग करें • JPG, PNG, WEBP</div>
  </div>
  <input accept="image/*" id="fileInput" type="file" />

  <div class="preview-card" id="previewCard">
    <div class="preview-inner">
      <img alt="preview" class="preview-thumb" id="previewThumb" />
      <div class="preview-meta">
        <div class="preview-name" id="previewName">—</div>
        <div class="preview-details">
          <span class="detail-chip" id="chipSize">— KB</span>
          <span class="detail-chip" id="chipDim">—</span>
        </div>
      </div>
    </div>
  </div>

  <div class="section-label">
    <span>डाउनलोड साइज़ चुनें</span>
    <span class="hint" id="selectedHint">कोई नहीं</span>
  </div>

  <div class="size-grid" id="sizeGrid">
    <button class="size-btn" data-kb="1">1<span class="kb-unit">KB</span></button>
    <button class="size-btn" data-kb="2">2<span class="kb-unit">KB</span></button>
    <button class="size-btn" data-kb="3">3<span class="kb-unit">KB</span></button>
    <button class="size-btn" data-kb="4">4<span class="kb-unit">KB</span></button>
    <button class="size-btn" data-kb="5">5<span class="kb-unit">KB</span></button>
    <button class="size-btn" data-kb="6">6<span class="kb-unit">KB</span></button>
    <button class="size-btn" data-kb="7">7<span class="kb-unit">KB</span></button>
    <button class="size-btn" data-kb="8">8<span class="kb-unit">KB</span></button>
    <button class="size-btn" data-kb="9">9<span class="kb-unit">KB</span></button>
    <button class="size-btn" data-kb="10">10<span class="kb-unit">KB</span></button>
    <button class="size-btn" data-kb="11">11<span class="kb-unit">KB</span></button>
    <button class="size-btn" data-kb="12">12<span class="kb-unit">KB</span></button>
  </div>

  <div class="custom-row">
    <div class="custom-input-wrap">
      <span class="input-icon">✏️</span>
      <input class="custom-input" id="customKb" max="500" min="1" placeholder="कस्टम साइज़ भी डाल सकते हैं" step="1" type="number" />
      <span class="custom-suffix">KB</span>
    </div>
  </div>

  <div class="quality-info">
    <span class="quality-label">अनुमानित क्वालिटी</span>
    <span class="quality-badge high" id="qualityBadge">— चुनें</span>
  </div>

  <button class="download-btn" disabled="" id="downloadBtn">
    <span class="btn-icon">⚡</span>
    <span id="downloadBtnText">Quality घटाकर डाउनलोड करें</span>
  </button>

  <div class="progress-wrap" id="progressWrap">
    <div class="progress-track"><div class="progress-fill" id="progressFill"></div></div>
    <div class="progress-text" id="progressText">तैयार हो रहा है...</div>
  </div>

  <p class="status" id="status"></p>

  <div class="note">
    <strong>ध्यान दें:</strong> फ़ोटो दिखती रहेगी, बस quality कम होगी। 1–4 KB में बहुत धुंधली, 8–12 KB में पहचानने योग्य होगी।
  </div>
</div>

<div class="popup-overlay" id="popupOverlay">
  <div class="popup-card">
    <div class="confetti" id="confetti"></div>
    <div class="popup-check">✓</div>
    <div class="popup-title">Download सफल! 🎉</div>
    <div class="popup-sub">आपकी फ़ोटो <strong>Gallery / Downloads</strong> में सफलतापूर्वक सेव हो गई है।</div>
    <div class="popup-detail">
      <div class="popup-detail-row"><span class="popup-detail-label">फ़ाइल का नाम</span><span class="popup-detail-value" id="popupName">—</span></div>
      <div class="popup-detail-row"><span class="popup-detail-label">साइज़</span><span class="popup-detail-value green" id="popupSize">—</span></div>
      <div class="popup-detail-row"><span class="popup-detail-label">स्थान</span><span class="popup-detail-value green">Gallery / Downloads</span></div>
    </div>
    <button class="popup-btn" id="popupClose">बहुत बढ़िया! ✓</button>
    <div class="popup-tip">यदि Gallery में न दिखे तो <b>Files → Downloads</b> खोलें</div>
  </div>
</div>

<script>
'use strict';

/* ============ DOM ============ */
var dropArea      = document.getElementById('dropArea');
var fileInput     = document.getElementById('fileInput');
var previewCard   = document.getElementById('previewCard');
var previewThumb  = document.getElementById('previewThumb');
var previewName   = document.getElementById('previewName');
var chipSize      = document.getElementById('chipSize');
var chipDim       = document.getElementById('chipDim');
var sizeBtns      = document.querySelectorAll('.size-btn');
var customKb      = document.getElementById('customKb');
var selectedHint  = document.getElementById('selectedHint');
var qualityBadge  = document.getElementById('qualityBadge');
var downloadBtn   = document.getElementById('downloadBtn');
var downloadBtnText = document.getElementById('downloadBtnText');
var progressWrap  = document.getElementById('progressWrap');
var progressFill  = document.getElementById('progressFill');
var progressText  = document.getElementById('progressText');
var statusEl      = document.getElementById('status');
var popupOverlay  = document.getElementById('popupOverlay');
var popupName     = document.getElementById('popupName');
var popupSize     = document.getElementById('popupSize');
var popupClose    = document.getElementById('popupClose');
var confettiBox   = document.getElementById('confetti');

/* ============ STATE ============ */
var selectedImage = null;
var originalFileName = 'photo';
var selectedKB = null;
var isProcessing = false;

/* ============ UTIL ============ */
function setStatus(msg, isError) {
  statusEl.textContent = msg || '';
  statusEl.classList.toggle('show', !!msg);
  statusEl.classList.toggle('error', !!isError);
}

function sleep(ms) {
  return new Promise(function(r){ setTimeout(r, ms); });
}

function updateQualityBadge(kb) {
  qualityBadge.classList.remove('low', 'medium', 'good', 'high');
  if (!kb) { qualityBadge.textContent = '— चुनें'; qualityBadge.classList.add('high'); return; }
  if (kb <= 2) { qualityBadge.textContent = 'बहुत धुंधली'; qualityBadge.classList.add('low'); }
  else if (kb <= 5) { qualityBadge.textContent = 'कम'; qualityBadge.classList.add('medium'); }
  else if (kb <= 9) { qualityBadge.textContent = 'ठीक'; qualityBadge.classList.add('good'); }
  else { qualityBadge.textContent = 'अच्छी'; qualityBadge.classList.add('high'); }
}

function updateDownloadButton() {
  downloadBtn.disabled = !(selectedImage && selectedKB && selectedKB > 0 && !isProcessing);
}

function updateSelectedHint() {
  selectedHint.textContent = selectedKB ? selectedKB + ' KB' : 'कोई नहीं';
}

/* ============ FILE SELECT ============ */
dropArea.addEventListener('click', function(){ fileInput.click(); });
dropArea.addEventListener('dragover', function(e){ e.preventDefault(); dropArea.classList.add('dragover'); });
dropArea.addEventListener('dragleave', function(){ dropArea.classList.remove('dragover'); });
dropArea.addEventListener('drop', function(e){
  e.preventDefault();
  dropArea.classList.remove('dragover');
  if (e.dataTransfer.files && e.dataTransfer.files.length) handleFile(e.dataTransfer.files[0]);
});
fileInput.addEventListener('change', function(e){
  if (e.target.files && e.target.files.length) handleFile(e.target.files[0]);
});

function handleFile(file) {
  if (!file.type.startsWith('image/')) {
    setStatus('❌ कृपया केवल image फ़ाइल चुनें', true);
    return;
  }
  originalFileName = (file.name || 'photo').replace(/\.[^.]+$/, '') || 'photo';
  var url = URL.createObjectURL(file);
  var img = new Image();
  img.onload = function(){
    selectedImage = img;
    previewThumb.src = url;
    previewName.textContent = file.name;
    chipSize.textContent = (file.size/1024).toFixed(1) + ' KB';
    chipDim.textContent = img.naturalWidth + '×' + img.naturalHeight;
    previewCard.classList.add('show');
    setStatus('');
    updateDownloadButton();
  };
  img.onerror = function(){ setStatus('❌ फ़ोटो पढ़ी नहीं जा सकी', true); };
  img.src = url;
}

/* ============ SIZE SELECT ============ */
for (var i = 0; i < sizeBtns.length; i++) {
  (function(btn){
    btn.addEventListener('click', function(){
      for (var j = 0; j < sizeBtns.length; j++) sizeBtns[j].classList.remove('active');
      btn.classList.add('active');
      selectedKB = parseInt(btn.dataset.kb, 10);
      customKb.value = '';
      updateSelectedHint();
      updateQualityBadge(selectedKB);
      updateDownloadButton();
      setStatus('');
    });
  })(sizeBtns[i]);
}

customKb.addEventListener('input', function(){
  var val = parseInt(customKb.value, 10);
  if (val > 0 && val <= 500) {
    for (var j = 0; j < sizeBtns.length; j++) sizeBtns[j].classList.remove('active');
    selectedKB = val;
    updateSelectedHint();
    updateQualityBadge(selectedKB);
    updateDownloadButton();
    setStatus('');
  } else if (customKb.value === '') {
    selectedKB = null;
    updateSelectedHint();
    updateQualityBadge(null);
    updateDownloadButton();
  }
});

/* ============================================================
   COMPRESSION — synchronous-friendly, minimal toBlob calls
   ============================================================ */

/* लक्ष्य KB के हिसाब से शुरुआती dimension */
function initialDim(kb) {
  if (kb <= 1)  return 160;
  if (kb <= 2)  return 220;
  if (kb <= 3)  return 260;
  if (kb <= 4)  return 300;
  if (kb <= 6)  return 360;
  if (kb <= 8)  return 420;
  if (kb <= 12) return 500;
  if (kb <= 20) return 640;
  if (kb <= 50) return 900;
  return 1200;
}

/* एक बार में canvas बनाकर JPEG dataURL निकालें */
function makeJpegDataURL(img, w, h, quality) {
  var canvas = document.createElement('canvas');
  canvas.width = w;
  canvas.height = h;
  var ctx = canvas.getContext('2d');
  ctx.fillStyle = '#ffffff';
  ctx.fillRect(0, 0, w, h);
  ctx.drawImage(img, 0, 0, w, h);
  return canvas.toDataURL('image/jpeg', quality);
}

/* dataURL → Blob (synchronous) */
function dataURLtoBlob(dataURL) {
  var parts = dataURL.split(',');
  var mime = parts[0].match(/:(.*?);/)[1];
  var bstr = atob(parts[1]);
  var n = bstr.length;
  var u8 = new Uint8Array(n);
  for (var i = 0; i < n; i++) u8[i] = bstr.charCodeAt(i);
  return new Blob([u8], { type: mime });
}

/* मुख्य कंप्रेसर — हर step पर await sleep() ताकि browser को सांस मिले */
async function compressToTargetKB(img, targetKB, onProgress) {
  var targetBytes = targetKB * 1024;
  var startDim = initialDim(targetKB);
  var scale = Math.min(1, startDim / Math.max(img.width, img.height));
  var w = Math.max(16, Math.round(img.width * scale));
  var h = Math.max(16, Math.round(img.height * scale));

  var qualities = [0.85, 0.7, 0.55, 0.4, 0.25, 0.12];
  var bestBlob = null;
  var bestDataURL = null;

  /* पहला प्रयास: इस dimension पर quality घटाते जाएँ */
  for (var qi = 0; qi < qualities.length; qi++) {
    if (onProgress) onProgress(10 + qi * 12);
    await sleep(15);
    var dataURL = makeJpegDataURL(img, w, h, qualities[qi]);
    var blob = dataURLtoBlob(dataURL);
    if (blob.size <= targetBytes) {
      bestBlob = blob;
      bestDataURL = dataURL;
      break;
    }
    /* अगर सबसे कम quality पर भी बड़ा है → dimension घटाएँ */
    if (qi === qualities.length - 1) {
      var tries = 0;
      while (w > 16 && h > 16 && tries < 6) {
        w = Math.max(16, Math.round(w * 0.75));
        h = Math.max(16, Math.round(h * 0.75));
        if (onProgress) onProgress(70 + tries * 4);
        await sleep(15);
        var d2 = makeJpegDataURL(img, w, h, 0.12);
        var b2 = dataURLtoBlob(d2);
        if (b2.size <= targetBytes) { bestBlob = b2; bestDataURL = d2; break; }
        tries++;
      }
    }
  }

  /* Fallback — बहुत छोटा */
  if (!bestBlob) {
    await sleep(15);
    var df = makeJpegDataURL(img, 32, 32, 0.1);
    bestBlob = dataURLtoBlob(df);
    bestDataURL = df;
  }

  if (onProgress) onProgress(100);
  return { blob: bestBlob, dataURL: bestDataURL };
}

/* ============ PROGRESS ============ */
function showProgress() {
  progressWrap.classList.add('show');
  progressFill.style.width = '0%';
  progressText.textContent = 'तैयार हो रहा है...';
}
function setProgress(pct, text) {
  progressFill.style.width = pct + '%';
  if (text) progressText.textContent = text;
}
function hideProgress() { setTimeout(function(){ progressWrap.classList.remove('show'); }, 800); }

/* ============ DOWNLOAD ============ */
downloadBtn.addEventListener('click', async function(){
  if (!selectedImage || !selectedKB || isProcessing) return;
  isProcessing = true;
  downloadBtn.disabled = true;
  downloadBtnText.textContent = 'कंप्रेस हो रहा है...';
  setStatus('');
  showProgress();

  try {
    setProgress(5, 'फ़ोटो पढ़ी जा रही है...');
    await sleep(20);

    var result = await compressToTargetKB(selectedImage, selectedKB, function(pct){
      setProgress(Math.min(95, pct), 'Quality घटाई जा रही है...');
    });

    setProgress(96, 'डाउनलोड शुरू हो रहा है...');
    await sleep(20);

    var fileName = originalFileName + '_' + selectedKB + 'KB.jpg';
    var url = URL.createObjectURL(result.blob);
    previewThumb.src = url;

    var a = document.createElement('a');
    a.href = url;
    a.download = fileName;
    a.rel = 'noopener';
    a.style.display = 'none';
    document.body.appendChild(a);
    a.click();

    setTimeout(function(){
      try { document.body.removeChild(a); } catch(_){}
      URL.revokeObjectURL(url);
    }, 4000);

    var actualKB = (result.blob.size / 1024).toFixed(2);
    setProgress(100, 'पूरा हुआ ✓');
    setStatus('✅ डाउनलोड सफल: ' + fileName + ' (' + actualKB + ' KB)');

    setTimeout(function(){ showSuccessPopup(fileName, actualKB); }, 500);
  } catch (err) {
    console.error(err);
    setStatus('❌ त्रुटि: ' + (err.message || 'कुछ गलत हो गया'), true);
  } finally {
    isProcessing = false;
    downloadBtn.disabled = false;
    downloadBtnText.textContent = 'फिर से डाउनलोड करें';
    hideProgress();
  }
});

/* ============ POPUP ============ */
function showSuccessPopup(fileName, actualKB) {
  popupName.textContent = fileName;
  popupSize.textContent = actualKB + ' KB';
  popupOverlay.classList.add('show');
  fireConfetti();
}
function hideSuccessPopup() {
  popupOverlay.classList.remove('show');
  confettiBox.innerHTML = '';
}
popupClose.addEventListener('click', hideSuccessPopup);
popupOverlay.addEventListener('click', function(e){
  if (e.target === popupOverlay) hideSuccessPopup();
});

function fireConfetti() {
  confettiBox.innerHTML = '';
  var colors = ['#6C5CE7','#A29BFE','#00B894','#FDCB6E','#E17055','#0984E3'];
  for (var i = 0; i < 24; i++) {
    var p = document.createElement('div');
    p.className = 'confetti-piece';
    p.style.left = (Math.random() * 100) + '%';
    p.style.background = colors[Math.floor(Math.random() * colors.length)];
    p.style.animationDelay = (Math.random() * 0.3) + 's';
    p.style.animationDuration = (1.2 + Math.random() * 0.8) + 's';
    p.style.width = (5 + Math.random() * 6) + 'px';
    p.style.height = (5 + Math.random() * 6) + 'px';
    confettiBox.appendChild(p);
  }
  setTimeout(function(){ confettiBox.innerHTML = ''; }, 2200);
}

document.addEventListener('keydown', function(e){
  if (e.key === 'Escape' && popupOverlay.classList.contains('show')) hideSuccessPopup();
});

/* ============ INIT ============ */
updateDownloadButton();
updateQualityBadge(null);
updateSelectedHint();

console.log('%cPixelShrink Pro', 'font-size:16px;font-weight:800;color:#6C5CE7;');
console.log('%c1–12 KB फ़ोटो कंप्रेसर तैयार है ✅', 'font-size:12px;color:#00B894;');
</script>

</body>
</html>
