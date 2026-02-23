Devloper website : bruhzansh.netlify.app
Source Code :
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Bruhz Vault — Premium Personal Vault</title>

  <!-- Google Fonts -->
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">

  <!-- Icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">

  <style>
    :root {
      --bg-gradient: linear-gradient(135deg, #0f0c29, #302b63, #24243e);
      --glass: rgba(255, 255, 255, 0.06);
      --glass-border: rgba(255, 255, 255, 0.12);
      --accent: #7c3aed;
      --accent-2: #06b6d4;
      --text: #f8fafc;
      --muted: #94a3b8;
      --card-radius: 16px;
      --transition: all 0.3s cubic-bezier(.2,.8,.2,1);
      --shadow: 0 10px 30px rgba(0,0,0,0.3), 0 1px 8px rgba(0,0,0,0.2);
      --success: #10b981;
    }

    * { box-sizing: border-box; }
    html { scroll-behavior: smooth; }
    body {
      margin: 0;
      font-family: 'Inter', sans-serif;
      background: var(--bg-gradient);
      color: var(--text);
      overflow-x: hidden;
      min-height: 100vh;
      position: relative;
    }

    /* Animated background particles */
    #bg-canvas {
      position: fixed;
      inset: 0;
      z-index: -1;
      pointer-events: none;
    }

    /* Nav */
    nav {
      position: sticky;
      top: 0;
      backdrop-filter: blur(12px);
      background: rgba(15, 12, 41, 0.6);
      border-bottom: 1px solid var(--glass-border);
      z-index: 100;
    }
    .nav-container {
      max-width: 1200px;
      margin: 0 auto;
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 14px 20px;
    }
    .logo {
      font-weight: 700;
      letter-spacing: 0.5px;
      font-size: 1.1rem;
      display: flex;
      align-items: center;
      gap: 10px;
    }
    .logo i { color: var(--accent-2); }
    .nav-links a {
      color: var(--text);
      text-decoration: none;
      margin-left: 24px;
      font-weight: 500;
      opacity: 0.9;
      transition: var(--transition);
      position: relative;
    }
    .nav-links a:hover, .nav-links a.active {
      opacity: 1;
      color: var(--accent-2);
    }
    .nav-links a::after {
      content: '';
      position: absolute;
      left: 0; right: 0;
      bottom: -6px;
      height: 2px;
      background: var(--accent-2);
      transform: scaleX(0);
      transition: var(--transition);
    }
    .nav-links a:hover::after, .nav-links a.active::after {
      transform: scaleX(1);
    }

    /* Sections */
    section {
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 60px 20px;
    }
    .container {
      max-width: 1200px;
      width: 100%;
    }

    /* Home */
    .hero {
      text-align: center;
    }
    .profile {
      width: 120px; height: 120px;
      border-radius: 50%;
      border: 3px solid var(--accent-2);
      margin: 0 auto 20px;
      background: linear-gradient(45deg, #222, #444);
      display: grid; place-items: center;
      overflow: hidden;
      box-shadow: var(--shadow);
    }
    .profile img { width: 100%; height: 100%; object-fit: cover; }
    .hero h1 {
      font-size: clamp(2rem, 5vw, 3rem);
      margin: 0 0 10px;
      background: linear-gradient(to right, #fff, #a5b4fc);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }
    .hero p {
      color: var(--muted);
      max-width: 600px;
      margin: 0 auto 30px;
      line-height: 1.6;
    }
    .cta-group { display: flex; gap: 12px; justify-content: center; flex-wrap: wrap; }
    .btn {
      padding: 12px 24px;
      border-radius: 12px;
      border: none;
      font-weight: 600;
      cursor: pointer;
      transition: var(--transition);
      text-decoration: none;
      display: inline-flex;
      align-items: center;
      gap: 8px;
    }
    .btn-primary {
      background: linear-gradient(135deg, var(--accent), var(--accent-2));
      color: white;
      box-shadow: 0 8px 20px rgba(124, 58, 237, 0.4);
    }
    .btn-primary:hover { transform: translateY(-2px); box-shadow: 0 12px 30px rgba(124, 58, 237, 0.5); }
    .btn-secondary {
      background: transparent;
      color: var(--text);
      border: 1px solid var(--glass-border);
    }
    .btn-secondary:hover { background: var(--glass); }

    /* Vault */
    .vault-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 20px;
      flex-wrap: wrap;
      gap: 12px;
    }
    .search {
      flex: 1;
      min-width: 240px;
      position: relative;
    }
    .search input {
      width: 100%;
      padding: 12px 16px 12px 40px;
      border-radius: 12px;
      border: 1px solid var(--glass-border);
      background: var(--glass);
      color: var(--text);
      outline: none;
      transition: var(--transition);
    }
    .search input:focus { border-color: var(--accent-2); box-shadow: 0 0 0 3px rgba(6,182,212,0.2); }
    .search i {
      position: absolute; left: 14px; top: 50%; transform: translateY(-50%);
      color: var(--muted);
    }
    .filters { display: flex; gap: 8px; flex-wrap: wrap; }
    .chip {
      padding: 8px 12px;
      border-radius: 999px;
      background: var(--glass);
      border: 1px solid var(--glass-border);
      color: var(--muted);
      cursor: pointer;
      transition: var(--transition);
      font-size: 0.9rem;
    }
    .chip.active { background: rgba(6,182,212,0.15); color: var(--accent-2); border-color: var(--accent-2); }
    .add-btn {
      background: linear-gradient(135deg, var(--accent), var(--accent-2));
      color: white;
      border: none;
      padding: 10px 16px;
      border-radius: 12px;
      cursor: pointer;
      font-weight: 600;
      display: flex; align-items: center; gap: 8px;
      box-shadow: 0 8px 20px rgba(124, 58, 237, 0.4);
    }
    .add-btn:hover { transform: translateY(-2px); }

    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
      gap: 16px;
    }
    .card {
      background: var(--glass);
      border: 1px solid var(--glass-border);
      border-radius: var(--card-radius);
      padding: 14px;
      transition: var(--transition);
      cursor: pointer;
      position: relative;
      overflow: hidden;
    }
    .card:hover { transform: translateY(-4px); box-shadow: var(--shadow); border-color: rgba(255,255,255,0.2); }
    .type-badge {
      position: absolute; top: 10px; right: 10px;
      font-size: 0.75rem; padding: 4px 8px;
      border-radius: 999px; background: rgba(0,0,0,0.3); color: var(--muted);
    }
    .card .thumb {
      width: 100%; height: 140px; border-radius: 12px;
      background: linear-gradient(45deg, #1e293b, #334155);
      display: grid; place-items: center; color: var(--muted);
      margin-bottom: 10px; overflow: hidden;
    }
    .card .thumb img, .card .thumb video { width: 100%; height: 100%; object-fit: cover; }
    .card h3 { font-size: 1rem; margin: 0 0 6px; }
    .tags { display: flex; gap: 6px; flex-wrap: wrap; }
    .tag { font-size: 0.75rem; color: var(--muted); background: rgba(255,255,255,0.06); padding: 2px 6px; border-radius: 6px; }
    .actions { display: flex; gap: 8px; margin-top: 10px; }
    .icon-btn {
      background: transparent; border: 1px solid var(--glass-border);
      color: var(--muted); padding: 6px; border-radius: 8px; cursor: pointer;
      transition: var(--transition);
    }
    .icon-btn:hover { background: var(--glass); color: var(--text); }

    /* Modal */
    .modal {
      position: fixed; inset: 0; background: rgba(0,0,0,0.6);
      display: none; align-items: center; justify-content: center; z-index: 200;
      backdrop-filter: blur(6px);
    }
    .modal.open { display: flex; }
    .modal .content {
      width: min(640px, 92vw);
      background: linear-gradient(180deg, rgba(255,255,255,0.06), rgba(255,255,255,0.03));
      border: 1px solid var(--glass-border);
      border-radius: 16px;
      padding: 20px;
      box-shadow: var(--shadow);
      animation: pop 0.25s ease-out;
    }
    @keyframes pop { from { transform: scale(0.95); opacity: 0; } to { transform: scale(1); opacity: 1; } }
    .modal h2 { margin: 0 0 12px; }
    .form-row { display: grid; grid-template-columns: 1fr; gap: 10px; margin-bottom: 12px; }
    .form-row.half { grid-template-columns: 1fr 1fr; }
    label { font-size: 0.9rem; color: var(--muted); }
    input, select, textarea {
      width: 100%; padding: 10px 12px;
      border-radius: 10px; border: 1px solid var(--glass-border);
      background: var(--glass); color: var(--text);
      outline: none; transition: var(--transition);
    }
    textarea { min-height: 80px; resize: vertical; }
    input:focus, select:focus, textarea:focus { border-color: var(--accent-2); box-shadow: 0 0 0 3px rgba(6,182,212,0.2); }
    .modal-actions { display: flex; justify-content: flex-end; gap: 10px; margin-top: 10px; }
    .toast {
      position: fixed; bottom: 20px; left: 50%; transform: translateX(-50%);
      background: rgba(0,0,0,0.7); color: white; padding: 10px 16px; border-radius: 10px;
      border: 1px solid var(--glass-border); backdrop-filter: blur(6px);
      display: none; z-index: 300;
    }
    .toast.show { display: block; animation: fadeIn 0.3s ease; }
    @keyframes fadeIn { from { opacity: 0; transform: translate(-50%, 10px); } to { opacity: 1; transform: translate(-50%, 0); } }

    /* About */
    .about-card {
      max-width: 700px;
      margin: 0 auto;
      background: linear-gradient(180deg, rgba(255,255,255,0.06), rgba(255,255,255,0.03));
      border: 1px solid var(--glass-border);
      border-radius: 16px;
      padding: 24px;
      position: relative;
      overflow: hidden;
      transition: var(--transition);
    }
    .about-card:hover { transform: translateY(-6px); box-shadow: var(--shadow); }
    .about-card::before {
      content: '';
      position: absolute; inset: 0;
      background: radial-gradient(circle at 20% 20%, rgba(124,58,237,0.15), transparent 40%),
                  radial-gradient(circle at 80% 80%, rgba(6,182,212,0.15), transparent 40%);
      pointer-events: none;
    }
    .about-card h2 { margin: 0 0 10px; }
    .about-card p { color: var(--muted); line-height: 1.6; }
    .contact-row { display: flex; gap: 12px; flex-wrap: wrap; margin-top: 16px; }
    .copy-btn {
      background: transparent; border: 1px solid var(--glass-border);
      color: var(--text); padding: 8px 12px; border-radius: 10px; cursor: pointer;
      transition: var(--transition);
    }
    .copy-btn:hover { background: var(--glass); }

    /* Owner gate */
    .owner-gate {
      position: fixed; inset: 0; background: rgba(0,0,0,0.7);
      display: none; align-items: center; justify-content: center; z-index: 500;
      backdrop-filter: blur(6px);
    }
    .owner-gate.open { display: flex; }
    .gate-box {
      background: var(--glass); border: 1px solid var(--glass-border);
      padding: 24px; border-radius: 12px; width: min(420px, 92vw);
    }
    .gate-actions { display: flex; gap: 10px; justify-content: flex-end; margin-top: 12px; }

    /* Loading skeletons */
    .skeleton {
      background: linear-gradient(90deg, rgba(255,255,255,0.06) 25%, rgba(255,255,255,0.1) 50%, rgba(255,255,255,0.06) 75%);
      background-size: 200% 100%;
      animation: shimmer 1.2s infinite;
      border-radius: 8px;
    }
    @keyframes shimmer { 0% { background-position: 200% 0; } 100% { background-position: -200% 0; } }
    .skel-card { height: 220px; }

    /* Responsive */
    @media (max-width: 720px) {
      .nav-links a { margin-left: 12px; font-size: 0.95rem; }
      .hero h1 { font-size: 2rem; }
      .grid { grid-template-columns: repeat(auto-fill, minmax(220px, 1fr)); }
      .form-row.half { grid-template-columns: 1fr; }
    }
  </style>
</head>
<body>
  <!-- Animated background canvas -->
  <canvas id="bg-canvas"></canvas>

  <!-- Navigation -->
  <nav>
    <div class="nav-container">
      <div class="logo"><i class="fa-solid fa-cube"></i> Bruhz Vault</div>
      <div class="nav-links">
        <a href="#home" class="active">Home</a>
        <a href="#vault">Vault</a>
        <a href="#about">About</a>
      </div>
    </div>
  </nav>

  <!-- Home -->
  <section id="home">
    <div class="container hero">
      <div class="profile">
        <!-- Placeholder image -->
        <img src="https://images.unsplash.com/photo-1535713875002-d1d0cf377fde?auto=format&fit=crop&w=200&q=80" alt="Profile">
      </div>
      <h1>I’m Bruhz Ansh and this is my Vault.</h1>
      <p>A premium, cloud-synced vault for tools, websites, prompts, media, and more—accessible anywhere, anytime.</p>
      <div class="cta-group">
        <a class="btn btn-primary" href="#vault"><i class="fa-solid fa-vault"></i> Open Vault</a>
        <a class="btn btn-secondary" href="#about"><i class="fa-solid fa-envelope"></i> Contact</a>
      </div>
    </div>
  </section>

  <!-- Vault -->
  <section id="vault">
    <div class="container">
      <div class="vault-header">
        <div class="search">
          <i class="fa-solid fa-search"></i>
          <input type="text" id="searchInput" placeholder="Search by title, tags, or type..." />
        </div>
        <div class="filters">
          <div class="chip active" data-filter="all">All</div>
          <div class="chip" data-filter="link">Links</div>
          <div class="chip" data-filter="prompt">Prompts</div>
          <div class="chip" data-filter="image">Images</div>
          <div class="chip" data-filter="video">Videos</div>
          <div class="chip" data-filter="audio">Audio</div>
        </div>
        <button class="add-btn" id="openAddModal"><i class="fa-solid fa-plus"></i> Add to Vault</button>
      </div>

      <div id="vaultGrid" class="grid">
        <!-- Cards rendered here -->
      </div>
    </div>
  </section>

  <!-- About -->
  <section id="about">
    <div class="container">
      <div class="about-card">
        <h2>Bruhz Ansh</h2>
        <p>Developer, designer, and curator of digital tools. This Vault is a living collection of resources I use and love—organized, backed up, and always accessible.</p>
        <div class="contact-row">
          <div style="display:flex; align-items:center; gap:8px; background:var(--glass); border:1px solid var(--glass-border); padding:8px 12px; border-radius:10px;">
            <i class="fa-solid fa-envelope" style="color:var(--accent-2)"></i>
            <span id="emailText">hamiraniansh420@gmail.com</span>
            <button class="copy-btn" id="copyEmail"><i class="fa-solid fa-copy"></i> Copy</button>
          </div>
          <a class="btn btn-secondary" href="https://bruhzansh.netlify.app" target="_blank"><i class="fa-solid fa-globe"></i> Portfolio</a>
        </div>
      </div>
    </div>
  </section>

  <!-- Add/Edit Modal -->
  <div class="modal" id="itemModal">
    <div class="content">
      <h2 id="modalTitle">Add to Vault</h2>
      <form id="itemForm">
        <input type="hidden" id="itemId" />
        <div class="form-row half">
          <div>
            <label>Title</label>
            <input type="text" id="title" required />
          </div>
          <div>
            <label>Type</label>
            <select id="type">
              <option value="link">Link / Tool</option>
              <option value="prompt">Prompt</option>
              <option value="image">Image</option>
              <option value="video">Video</option>
              <option value="audio">Audio</option>
            </select>
          </div>
        </div>
        <div class="form-row">
          <label>Tags (comma separated)</label>
          <input type="text" id="tags" placeholder="e.g. design, ai, productivity" />
        </div>
        <div class="form-row">
          <label>Description / Notes</label>
          <textarea id="description" placeholder="Optional notes..."></textarea>
        </div>
        <div class="form-row" id="urlRow">
          <label>URL</label>
          <input type="url" id="url" placeholder="https://example.com" />
        </div>
        <div class="form-row" id="promptRow" style="display:none;">
          <label>Prompt Text</label>
          <textarea id="promptText" placeholder="Paste your prompt here..."></textarea>
        </div>
        <div class="form-row">
          <label>Upload File (optional)</label>
          <input type="file" id="file" accept="image/*,video/*,audio/*" />
        </div>
        <div class="form-row">
          <label>Reference Image URL (optional)</label>
          <input type="url" id="refImage" placeholder="https://example.com/image.jpg" />
        </div>
        <div class="modal-actions">
          <button type="button" class="btn btn-secondary" id="closeModal">Cancel</button>
          <button type="submit" class="btn btn-primary" id="saveBtn">Save Item</button>
        </div>
      </form>
    </div>
  </div>

  <!-- Detail Modal -->
  <div class="modal" id="detailModal">
    <div class="content">
      <h2 id="detailTitle"></h2>
      <div id="detailBody"></div>
      <div class="modal-actions" style="justify-content:flex-start; gap:10px; margin-top:12px;">
        <button class="btn btn-secondary" id="closeDetail">Close</button>
        <button class="btn btn-primary" id="copyPromptBtn" style="display:none;"><i class="fa-solid fa-copy"></i> Copy Prompt</button>
        <button class="btn btn-primary" id="copyUrlBtn" style="display:none;"><i class="fa-solid fa-link"></i> Copy URL</button>
        <button class="btn" id="deleteBtn" style="background:transparent; color:#ff6b6b; border-color:#ff6b6b; display:none;">Delete</button>
      </div>
    </div>
  </div>

  <!-- Owner Gate -->
  <div class="owner-gate" id="ownerGate">
    <div class="gate-box">
      <h2>Owner Access</h2>
      <p>Enter the owner passphrase to add or edit items.</p>
      <input type="password" id="ownerPass" placeholder="Passphrase" />
      <div class="gate-actions">
        <button class="btn btn-secondary" id="cancelOwner">Cancel</button>
        <button class="btn btn-primary" id="confirmOwner">Unlock</button>
      </div>
    </div>
  </div>

  <!-- Toast -->
  <div class="toast" id="toast"></div>

  <!-- Firebase SDK (use ESM) -->
  <script type="module">
    // -----------------------------
    // CONFIGURATION (Replace with your own)
    // -----------------------------
    // Firebase config - get from Firebase Console > Project settings > General > Your apps > SDK setup and configuration
    const firebaseConfig = {
      apiKey: "YOUR_API_KEY",
      authDomain: "YOUR_AUTH_DOMAIN",
      projectId: "YOUR_PROJECT_ID",
      storageBucket: "YOUR_STORAGE_BUCKET",
      messagingSenderId: "YOUR_SENDER_ID",
      appId: "YOUR_APP_ID"
    };

    // Initialize Firebase
    import { initializeApp } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-app.js";
    import { getFirestore, collection, addDoc, getDocs, query, orderBy, deleteDoc, doc } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-firestore.js";
    import { getStorage, ref as storageRef, uploadBytes, getDownloadURL, deleteObject } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-storage.js";

    const app = initializeApp(firebaseConfig);
    const db = getFirestore(app);
    const storage = getStorage(app);

    const ITEMS_COLLECTION = "vaultItems";

    // Simple owner passphrase (change to your own or implement email auth)
    const OWNER_PASSPHRASE = "BruhzVault2025!"; // Replace with your own secret

    // -----------------------------
    // UI Helpers
    // -----------------------------
    const $ = (sel) => document.querySelector(sel);
    const showToast = (msg) => {
      const t = $("#toast");
      t.textContent = msg;
      t.classList.add("show");
      setTimeout(()=> t.classList.remove("show"), 2000);
    };

    // Background canvas animation
    const canvas = $("#bg-canvas");
    const ctx = canvas.getContext("2d");
    let particles = [];
    function resizeCanvas(){ canvas.width = innerWidth; canvas.height = innerHeight; }
    window.addEventListener("resize", resizeCanvas);
    resizeCanvas();

    class Particle {
      constructor(){
        this.x = Math.random()*canvas.width;
        this.y = Math.random()*canvas.height;
        this.vx = (Math.random()-0.5)*0.6;
        this.vy = (Math.random()-0.5)*0.6;
        this.r = Math.random()*2 + 1;
        this.alpha = Math.random()*0.5 + 0.1;
      }
      update(){
        this.x += this.vx; this.y += this.vy;
        if(this.x<0||this.x>canvas.width) this.vx*=-1;
        if(this.y<0||this.y>canvas.height) this.vy*=-1;
      }
      draw(){
        ctx.beginPath();
        ctx.arc(this.x, this.y, this.r, 0, Math.PI*2);
        ctx.fillStyle = `rgba(124,58,237,${this.alpha})`;
        ctx.fill();
      }
    }
    for(let i=0;i<60;i++) particles.push(new Particle());
    function animateBg(){
      ctx.clearRect(0,0,canvas.width,canvas.height);
      particles.forEach(p=>{ p.update(); p.draw(); });
      requestAnimationFrame(animateBg);
    }
    animateBg();

    // Smooth scroll for nav links
    document.querySelectorAll('a[href^="#"]').forEach(a=>{
      a.addEventListener("click", (e)=>{
        e.preventDefault();
        const target = document.querySelector(a.getAttribute("href"));
        if(target) target.scrollIntoView({ behavior:"smooth" });
        // update active nav
        document.querySelectorAll('.nav-links a').forEach(x=>x.classList.remove('active'));
        a.classList.add('active');
      });
    });

    // Update active nav on scroll
    const sections = document.querySelectorAll("section");
    window.addEventListener("scroll", ()=>{
      let idx = sections.length-1;
      while(idx>=0 && window.scrollY+60 < sections[idx].offsetTop) idx--;
      const id = sections[idx]?.id;
      document.querySelectorAll('.nav-links a').forEach(a=>a.classList.remove('active'));
      if(id) document.querySelector(`.nav-links a[href="#${id}"]`)?.classList.add('active');
    });

    // -----------------------------
    // Vault Logic
    // -----------------------------
    let vaultItems = [];
    let currentFilter = "all";
    let currentSearch = "";
    let isOwner = false;

    const vaultGrid = $("#vaultGrid");
    const searchInput = $("#searchInput");
    const openAddModalBtn = $("#openAddModal");

    // Owner gate
    const ownerGate = $("#ownerGate");
    const ownerPass = $("#ownerPass");
    const confirmOwner = $("#confirmOwner");
    const cancelOwner = $("#cancelOwner");

    confirmOwner.addEventListener("click", ()=>{
      if(ownerPass.value === OWNER_PASSPHRASE){
        isOwner = true;
        ownerGate.classList.remove("open");
        showToast("Owner access granted");
        renderVault();
      } else {
        showToast("Incorrect passphrase");
      }
    });
    cancelOwner.addEventListener("click", ()=> ownerGate.classList.remove("open"));

    // If trying to add without being owner, show gate
    openAddModalBtn.addEventListener("click", ()=>{
      if(!isOwner){
        ownerGate.classList.add("open");
        ownerPass.focus();
      } else {
        openItemModal();
      }
    });

    // Search & filters
    searchInput.addEventListener("input", (e)=>{
      currentSearch = e.target.value.toLowerCase();
      renderVault();
    });
    document.querySelectorAll(".chip").forEach(c=>{
      c.addEventListener("click", ()=>{
        document.querySelectorAll(".chip").forEach(x=>x.classList.remove("active"));
        c.classList.add("active");
        currentFilter = c.dataset.filter;
        renderVault();
      });
    });

    // Modal handling
    const itemModal = $("#itemModal");
    const itemForm = $("#itemForm");
    const closeModal = $("#closeModal");
    const typeSelect = $("#type");
    const urlRow = $("#urlRow");
    const promptRow = $("#promptRow");

    typeSelect.addEventListener("change", toggleFormFields);
    closeModal.addEventListener("click", ()=> itemModal.classList.remove("open"));
    window.addEventListener("click", (e)=>{ if(e.target===itemModal) itemModal.classList.remove("open"); });

    function toggleFormFields(){
      const t = typeSelect.value;
      urlRow.style.display = (t==="link") ? "grid" : "none";
      promptRow.style.display = (t==="prompt") ? "grid" : "none";
    }
    toggleFormFields();

    // Open modal for adding
    function openItemModal(item=null){
      itemForm.reset();
      $("#itemId").value = "";
      $("#modalTitle").textContent = item ? "Edit Item" : "Add to Vault";
      toggleFormFields();
      if(item){
        $("#itemId").value = item.id;
        $("#title").value = item.title;
        $("#type").value = item.type;
        $("#tags").value = (item.tags||[]).join(", ");
        $("#description").value = item.description || "";
        $("#url").value = item.url || "";
        $("#promptText").value = item.prompt || "";
        $("#refImage").value = item.refImage || "";
        toggleFormFields();
      }
      itemModal.classList.add("open");
      $("#title").focus();
    }

    // Save item
    itemForm.addEventListener("submit", async (e)=>{
      e.preventDefault();
      const id = $("#itemId").value;
      const title = $("#title").value.trim();
      const type = $("#type").value;
      const tags = $("#tags").value.split(",").map(s=>s.trim()).filter(Boolean);
      const description = $("#description").value.trim();
      const url = $("#url").value.trim();
      const promptText = $("#promptText").value.trim();
      const refImage = $("#refImage").value.trim();
      const file = $("#file").files[0];

      try{
        let fileUrl = null;
        if(file){
          showToast("Uploading file...");
          const fileRef = storageRef(storage, `vault/${Date.now()}_${file.name}`);
          await uploadBytes(fileRef, file);
          fileUrl = await getDownloadURL(fileRef);
        }

        const payload = {
          title, type, tags, description,
          ...(type==="link" && { url }),
          ...(type==="prompt" && { prompt: promptText }),
          ...(fileUrl && { fileUrl, fileName: file?.name }),
          ...(refImage && { refImage }),
          createdAt: new Date().toISOString()
        };

        if(id){
          // For simplicity, we don't implement update in DB in this single-file demo, but you can extend
          showToast("Edit not implemented in DB (demo). Consider re-adding.");
        } else {
          await addDoc(collection(db, ITEMS_COLLECTION), payload);
          showToast("Item saved to Vault!");
        }
        itemModal.classList.remove("open");
        loadVaultItems();
      }catch(err){
        console.error(err);
        showToast("Error saving item");
      }
    });

    // Load items from Firestore
    async function loadVaultItems(){
      // Show skeletons
      renderSkeletons();
      try{
        const q = query(collection(db, ITEMS_COLLECTION), orderBy("createdAt", "desc"));
        const snap = await getDocs(q);
        vaultItems = snap.docs.map(d => ({ id: d.id, ...d.data() }));
        renderVault();
      }catch(err){
        console.error(err);
        showToast("Failed to load vault");
        vaultItems = [];
        renderVault();
      }
    }

    // Render skeletons
    function renderSkeletons(){
      vaultGrid.innerHTML = Array.from({length:6}).map(()=>`
        <div class="card skel-card skeleton"></div>
      `).join("");
    }

    // Render vault grid
    function renderVault(){
      const filtered = vaultItems.filter(item=>{
        const matchesType = currentFilter==="all" || item.type===currentFilter;
        const q = currentSearch;
        const matchesSearch = !q || [item.title, item.description, item.tags?.join(" "), item.url, item.prompt].some(x=> (x||"").toLowerCase().includes(q));
        return matchesType && matchesSearch;
      });

      if(filtered.length===0){
        vaultGrid.innerHTML = `<div style="grid-column:1/-1; text-align:center; color:var(--muted);">No items found. ${isOwner?'Add one to get started.':'Check back later.'}</div>`;
        return;
      }

      vaultGrid.innerHTML = filtered.map(item=>{
        const typeLabel = item.type.charAt(0).toUpperCase()+item.type.slice(1);
        let thumbHTML = `<div class="thumb"><i class="fa-solid fa-${iconForType(item.type)} fa-2x"></i></div>`;
        if(item.fileUrl){
          if(item.type==="image") thumbHTML = `<div class="thumb"><img src="${item.fileUrl}" alt="${item.title}"></div>`;
          else if(item.type==="video") thumbHTML = `<div class="thumb"><video src="${item.fileUrl}" muted loop></video></div>`;
          else if(item.type==="audio") thumbHTML = `<div class="thumb"><i class="fa-solid fa-music fa-3x"></i></div>`;
        } else if(item.refImage) {
          thumbHTML = `<div class="thumb"><img src="${item.refImage}" alt="ref"></div>`;
        } else if(item.type==="link"){
          thumbHTML = `<div class="thumb"><i class="fa-solid fa-link fa-2x"></i></div>`;
        } else if(item.type==="prompt"){
          thumbHTML = `<div class="thumb"><i class="fa-solid fa-file-alt fa-2x"></i></div>`;
        }

        return `
          <div class="card" data-id="${item.id}">
            <div class="type-badge">${typeLabel}</div>
            ${thumbHTML}
            <h3>${escapeHtml(item.title)}</h3>
            <div class="tags">${(item.tags||[]).map(t=>`<span class="tag">${escapeHtml(t)}</span>`).join("")}</div>
            <div class="actions">
              <button class="icon-btn viewBtn" title="View"><i class="fa-solid fa-eye"></i></button>
              ${isOwner? `<button class="icon-btn delBtn" title="Delete"><i class="fa-solid fa-trash"></i></button>`:''}
            </div>
          </div>
        `;
      }).join("");

      // Attach events
      vaultGrid.querySelectorAll(".viewBtn").forEach(btn=>{
        btn.addEventListener("click", (e)=>{
          e.stopPropagation();
          const card = btn.closest(".card");
          const id = card.dataset.id;
          openDetailModal(id);
        });
      });
      vaultGrid.querySelectorAll(".delBtn").forEach(btn=>{
        btn.addEventListener("click", async (e)=>{
          e.stopPropagation();
          const card = btn.closest(".card");
          const id = card.dataset.id;
          if(confirm("Delete this item?")){
            try{
              // Delete file if exists
              const item = vaultItems.find(i=>i.id===id);
              if(item?.fileUrl){
                // We don't have the exact path; in practice store filePath in DB
                // For demo, skip actual file deletion
              }
              await deleteDoc(doc(db, ITEMS_COLLECTION, id));
              showToast("Item deleted");
              loadVaultItems();
            }catch(err){
              console.error(err);
              showToast("Delete failed");
            }
          }
        });
      });
      vaultGrid.querySelectorAll(".card").forEach(card=>{
        card.addEventListener("click", ()=>{
          const id = card.dataset.id;
          openDetailModal(id);
        });
      });
    }

    function iconForType(type){
      switch(type){
        case "link": return "link";
        case "prompt": return "file-alt";
        case "image": return "image";
        case "video": return "film";
        case "audio": return "music";
        default: return "cube";
      }
    }

    function escapeHtml(str){
      if(!str) return "";
      return String(str).replace(/[&<>"']/g, s=>({ '&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;' }[s]));
    }

    // Detail modal
    const detailModal = $("#detailModal");
    const detailTitle = $("#detailTitle");
    const detailBody = $("#detailBody");
    const closeDetail = $("#closeDetail");
    const copyPromptBtn = $("#copyPromptBtn");
    const copyUrlBtn = $("#copyUrlBtn");
    const deleteBtn = $("#deleteBtn");

    closeDetail.addEventListener("click", ()=> detailModal.classList.remove("open"));
    window.addEventListener("click", (e)=>{ if(e.target===detailModal) detailModal.classList.remove("open"); });

    async function openDetailModal(id){
      const item = vaultItems.find(i=>i.id===id);
      if(!item) return;
      detailTitle.textContent = item.title;
      let html = `<p style="color:var(--muted);">${escapeHtml(item.description||"")}</p>`;
      if(item.type==="link"){
        html += `<p><strong>URL:</strong> <a href="${item.url}" target="_blank" rel="noopener">${item.url}</a></p>`;
      }
      if(item.type==="prompt"){
        html += `<pre style="background:rgba(0,0,0,0.2); padding:10px; border-radius:8px; white-space:pre-wrap;">${escapeHtml(item.prompt||"")}</pre>`;
      }
      if(item.fileUrl){
        if(item.type==="image") html += `<img src="${item.fileUrl}" alt="${item.title}" style="width:100%; border-radius:10px; margin-top:10px;">`;
        else if(item.type==="video") html += `<video src="${item.fileUrl}" controls style="width:100%; margin-top:10px; border-radius:10px;"></video>`;
        else if(item.type==="audio") html += `<audio src="${item.fileUrl}" controls style="width:100%; margin-top:10px;"></audio>`;
      }
      if(item.refImage){
        html += `<img src="${item.refImage}" alt="Reference" style="width:100%; border-radius:10px; margin-top:10px;">`;
      }
      if(item.tags?.length){
        html += `<div style="margin-top:10px;">${item.tags.map(t=>`<span class="tag">${escapeHtml(t)}</span>`).join("")}</div>`;
      }
      detailBody.innerHTML = html;

      // Show/hide action buttons
      copyPromptBtn.style.display = item.type==="prompt" ? "inline-flex" : "none";
      copyUrlBtn.style.display = item.type==="link" ? "inline-flex" : "none";
      deleteBtn.style.display = isOwner ? "inline-block" : "none";

      copyPromptBtn.onclick = async ()=>{
        if(item.prompt){
          await navigator.clipboard.writeText(item.prompt);
          showToast("Prompt copied");
        }
      };
      copyUrlBtn.onclick = async ()=>{
        if(item.url){
          await navigator.clipboard.writeText(item.url);
          showToast("URL copied");
        }
      };
      deleteBtn.onclick = async ()=>{
        if(confirm("Delete this item?")){
          try{
            await deleteDoc(doc(db, ITEMS_COLLECTION, id));
            showToast("Deleted");
            detailModal.classList.remove("open");
            loadVaultItems();
          }catch(err){
            console.error(err);
            showToast("Delete failed");
          }
        }
      };

      detailModal.classList.add("open");
    }

    // Initial load
    loadVaultItems();
  </script>
</body>
</html>
```
