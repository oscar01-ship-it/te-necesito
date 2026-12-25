<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Para Ti 💙</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Great+Vibes&family=Lora:ital,wght@0,400;0,500;0,600;1,400&family=Quicksand:wght@400;500;600&display=swap" rel="stylesheet" />
  <style>
    :root {
      --blue-deep: #1e3a5f;
      --blue-sapphire: #2563eb;
      --blue-mid: #3b82f6;
      --blue-sky: #93c5fd;
      --blue-ice: #eff6ff;
      --white: #ffffff;
      --shadow-soft: 0 20px 50px rgba(30, 58, 95, 0.14);
      --shadow-card: 0 10px 25px rgba(30, 58, 95, 0.12);
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      min-height: 100vh;
      font-family: 'Lora', Georgia, serif;
      color: var(--blue-deep);
      background:
        radial-gradient(circle at 15% 20%, #dbeafe 0%, transparent 45%),
        radial-gradient(circle at 85% 15%, #bfdbfe 0%, transparent 40%),
        linear-gradient(160deg, #f0f9ff 0%, #e0f2fe 45%, #dbeafe 100%);
      padding: 36px 16px 60px;
      overflow-x: hidden;
    }

    .page-wrapper {
      max-width: 980px;
      margin: 0 auto;
    }

    .letter-card {
      position: relative;
      background: rgba(255, 255, 255, 0.92);
      border-radius: 28px;
      padding: 72px 44px 56px;
      box-shadow: var(--shadow-soft);
      border: 2px solid rgba(147, 197, 253, 0.75);
      margin-bottom: 44px;
    }

    .tulip-corner {
      position: absolute;
      width: 135px;
      height: 135px;
      pointer-events: none;
    }
    .tulip-tl { top: -24px; left: -20px; }
    .tulip-tr { top: -24px; right: -20px; transform: scaleX(-1); }
    .tulip-bl { bottom: -24px; left: -20px; transform: scaleY(-1); }
    .tulip-br { bottom: -24px; right: -20px; transform: scale(-1, -1); }

    h1.title {
      font-family: 'Great Vibes', cursive;
      font-size: clamp(2.5rem, 6vw, 3.8rem);
      text-align: center;
      font-weight: 400;
      margin-bottom: 18px;
    }

    .message-text {
      max-width: 720px;
      margin: 0 auto;
      font-size: clamp(1.05rem, 2.1vw, 1.22rem);
      line-height: 1.9;
      text-align: center;
      font-style: italic;
    }

    .message-signature {
      margin-top: 24px;
      text-align: center;
      font-family: 'Great Vibes', cursive;
      font-size: 2rem;
      color: var(--blue-sapphire);
    }

    .gallery-section { text-align: center; }

    .gallery-title {
      font-family: 'Great Vibes', cursive;
      font-size: clamp(2.2rem, 5vw, 3.1rem);
      margin-bottom: 8px;
    }

    .toolbar {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      justify-content: center;
      margin-bottom: 24px;
      font-family: 'Quicksand', sans-serif;
    }

    .btn {
      background: var(--blue-sapphire);
      color: #fff;
      border: none;
      padding: 10px 18px;
      border-radius: 999px;
      font-weight: 600;
      font-size: 0.9rem;
      cursor: pointer;
    }

    .btn.secondary {
      background: #fff;
      color: var(--blue-deep);
      border: 1px solid var(--blue-sky);
    }

    .polaroid-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(210px, 1fr));
      gap: 24px;
    }

    .polaroid {
      background: var(--white);
      padding: 12px 12px 30px;
      border-radius: 6px;
      box-shadow: var(--shadow-card);
      border: 1px solid rgba(147, 197, 253, 0.5);
      cursor: pointer;
    }

    .polaroid-img-wrap {
      width: 100%;
      aspect-ratio: 4 / 5;
      background: var(--blue-ice);
      border-radius: 4px;
      overflow: hidden;
      position: relative;
    }

    .polaroid img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: block;
    }

    .missing-note {
      display: none;
      position: absolute;
      inset: 0;
      padding: 12px;
      font-family: 'Quicksand', sans-serif;
      font-size: 0.8rem;
      color: var(--blue-deep);
      background: #dbeafe;
      align-items: center;
      justify-content: center;
      flex-direction: column;
      gap: 6px;
    }

    .polaroid.missing .missing-note { display: flex; }
    .polaroid.missing img { display: none; }

    .polaroid-caption {
      font-family: 'Quicksand', sans-serif;
      font-size: 0.85rem;
      font-weight: 600;
      margin-top: 10px;
    }

    .lightbox {
      position: fixed;
      inset: 0;
      background: rgba(15, 33, 58, 0.88);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 20px;
      z-index: 100;
    }
    .lightbox.active { display: flex; }
    .lightbox img {
      max-width: 92vw;
      max-height: 85vh;
      border-radius: 12px;
      border: 4px solid #fff;
    }
  </style>
</head>
<body>
  <main class="page-wrapper">
    <section class="letter-card">
      <svg class="tulip-corner tulip-tl" viewBox="0 0 180 180" fill="none" aria-hidden="true">
        <path d="M22 150 C35 110, 58 80, 95 55" stroke="#2f6f4e" stroke-width="5" stroke-linecap="round"/>
        <path d="M35 130 C18 118, 12 95, 22 80 C38 88, 46 110, 35 130 Z" fill="#4f9b73"/>
        <g transform="translate(88,42) rotate(-32)">
          <path d="M0 0 C-22 -14, -26 -46, -12 -58 C-4 -48, -2 -34, 0 -26 C2 -34, 4 -48, 12 -58 C26 -46, 22 -14, 0 0 Z" fill="#2563eb"/>
          <path d="M0 -4 C-14 -18, -14 -44, 0 -62 C14 -44, 14 -18, 0 -4 Z" fill="#60a5fa"/>
        </g>
      </svg>
      <svg class="tulip-corner tulip-tr" viewBox="0 0 180 180" fill="none" aria-hidden="true">
        <path d="M22 150 C35 110, 58 80, 95 55" stroke="#2f6f4e" stroke-width="5" stroke-linecap="round"/>
        <g transform="translate(88,42) rotate(-32)">
          <path d="M0 0 C-22 -14, -26 -46, -12 -58 C-4 -48, -2 -34, 0 -26 C2 -34, 4 -48, 12 -58 C26 -46, 22 -14, 0 0 Z" fill="#2563eb"/>
          <path d="M0 -4 C-14 -18, -14 -44, 0 -62 C14 -44, 14 -18, 0 -4 Z" fill="#60a5fa"/>
        </g>
      </svg>
      <svg class="tulip-corner tulip-bl" viewBox="0 0 180 180" fill="none" aria-hidden="true">
        <path d="M22 150 C35 110, 58 80, 95 55" stroke="#2f6f4e" stroke-width="5" stroke-linecap="round"/>
        <g transform="translate(88,42) rotate(-32)">
          <path d="M0 0 C-22 -14, -26 -46, -12 -58 C-4 -48, -2 -34, 0 -26 C2 -34, 4 -48, 12 -58 C26 -46, 22 -14, 0 0 Z" fill="#2563eb"/>
          <path d="M0 -4 C-14 -18, -14 -44, 0 -62 C14 -44, 14 -18, 0 -4 Z" fill="#60a5fa"/>
        </g>
      </svg>
      <svg class="tulip-corner tulip-br" viewBox="0 0 180 180" fill="none" aria-hidden="true">
        <path d="M22 150 C35 110, 58 80, 95 55" stroke="#2f6f4e" stroke-width="5" stroke-linecap="round"/>
        <g transform="translate(88,42) rotate(-32)">
          <path d="M0 0 C-22 -14, -26 -46, -12 -58 C-4 -48, -2 -34, 0 -26 C2 -34, 4 -48, 12 -58 C26 -46, 22 -14, 0 0 Z" fill="#2563eb"/>
          <path d="M0 -4 C-14 -18, -14 -44, 0 -62 C14 -44, 14 -18, 0 -4 Z" fill="#60a5fa"/>
        </g>
      </svg>

      <h1 class="title">Para Ti, Mi Amor</h1>
      <p class="message-text">
        “Si crees que fue un error volver no lo fue, se que estos últimos días he tenidos varias actitudes que no van conmigo, pero no fue un error y pueda ser que parezca tonto lo que digo, pero no lo es, solo fue que tuvimos nuestros momentos y yo en mi caso no supe valorar, lo que habias hecho para levantarme los ánimos y aprecio eso, solo que no supe valorar eso y te pido excusas y te digo que quiero seguir luchando y voy a cambiar esas actitudes que viste mal en mi para mejorar y ser feliz que es lo que más queremos”
      </p>
      <div class="message-signature">Con todo mi amor 💙</div>
    </section>

    <section class="gallery-section">
      <h2 class="gallery-title">Nuestros Momentos</h2>
      <div class="toolbar">
        <label class="btn">
          Seleccionar fotos desde mi equipo
          <input type="file" id="filePicker" accept="image/*" multiple hidden />
        </label>
        <button class="btn secondary" type="button" id="clearTemp">Restaurar nombres de GitHub</button>
      </div>
      <div class="polaroid-grid" id="gallery"></div>
    </section>
  </main>

  <div class="lightbox" id="lightbox">
    <img id="lightboxImg" src="" alt="Foto ampliada" />
  </div>

  <script>
    const PHOTOS = [
      { file: '1000187574.webp', caption: 'Juntos siempre 💙' },
      { file: '1000194790.webp', caption: 'Mi lugar favorito ✨' },
      { file: '1000145978.jpg', caption: 'Risas contigo 💙' },
      { file: '1000145977.jpg', caption: 'Tú y yo 🤍' },
      { file: '1000145976.jpg', caption: 'Cada instante cuenta' },
      { file: '1000145826.jpg', caption: 'Salidas inolvidables' },
      { file: '1000145608.jpg', caption: 'Mi persona especial 💙' },
      { file: '1000093776.jpg', caption: 'Por muchos más juntos' }
    ];

    const gallery = document.getElementById('gallery');
    const picker = document.getElementById('filePicker');
    const clearBtn = document.getElementById('clearTemp');
    const lightbox = document.getElementById('lightbox');
    const lightboxImg = document.getElementById('lightboxImg');

    let customUrls = [];

    function renderGallery() {
      gallery.innerHTML = '';
      PHOTOS.forEach((item, idx) => {
        const card = document.createElement('div');
        card.className = 'polaroid';

        const wrap = document.createElement('div');
        wrap.className = 'polaroid-img-wrap';

        const img = document.createElement('img');
        img.src = customUrls[idx] || item.file;
        img.alt = item.caption;

        const note = document.createElement('div');
        note.className = 'missing-note';
        note.innerHTML = `<strong>No se encontró:</strong><span>${item.file}</span><small>Súbelo a la raíz del repo</small>`;

        img.addEventListener('error', () => card.classList.add('missing'));
        img.addEventListener('load', () => card.classList.remove('missing'));

        card.addEventListener('click', () => {
          if (card.classList.contains('missing')) return;
          lightboxImg.src = img.src;
          lightbox.classList.add('active');
        });

        const caption = document.createElement('p');
        caption.className = 'polaroid-caption';
        caption.textContent = item.caption;

        wrap.append(img, note);
        card.append(wrap, caption);
        gallery.appendChild(card);
      });
    }

    picker.addEventListener('change', (e) => {
      const files = Array.from(e.target.files || []);
      customUrls.forEach(u => URL.revokeObjectURL(u));
      customUrls = files.map(f => URL.createObjectURL(f));
      renderGallery();
    });

    clearBtn.addEventListener('click', () => {
      customUrls.forEach(u => URL.revokeObjectURL(u));
      customUrls = [];
      picker.value = '';
      renderGallery();
    });

    lightbox.addEventListener('click', () => lightbox.classList.remove('active'));
    renderGallery();
  </script>
</body>
</html>
