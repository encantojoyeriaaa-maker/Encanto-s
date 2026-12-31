<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Encanto's | Joyería en Línea · Honduras</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,500;0,600;0,700;1,500&family=Montserrat:wght@300;400;500;600&display=swap" rel="stylesheet">
  <style>
    :root {
      --burgundy: #3e0f20;
      --burgundy-dark: #2c0a16;
      --cream: #fdf9f0;
      --gold: #c9a96e;
      --gold-light: #e6d5b8;
      --text-dark: #2a181e;
      --text-muted: #6b535a;
      --white: #ffffff;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: 'Montserrat', sans-serif;
      background-color: var(--cream);
      color: var(--text-dark);
      line-height: 1.5;
    }

    /* Header */
    header {
      background-color: var(--burgundy);
      color: var(--gold-light);
      text-align: center;
      padding: 3rem 1rem 2.5rem;
    }

    .logo-wrap {
      display: inline-block;
      margin-bottom: 0.75rem;
    }

    header h1 {
      font-family: 'Cormorant Garamond', serif;
      font-size: clamp(2.4rem, 5vw, 3.6rem);
      letter-spacing: 0.28em;
      font-weight: 500;
      color: var(--cream);
      margin-bottom: 0.35rem;
    }

    .subtitle {
      font-size: 0.75rem;
      letter-spacing: 0.25em;
      text-transform: uppercase;
      color: var(--gold);
      font-weight: 400;
    }

    /* Filters */
    .filters {
      display: flex;
      justify-content: center;
      flex-wrap: wrap;
      gap: 0.75rem;
      padding: 2.2rem 1rem 1.8rem;
      max-width: 1100px;
      margin: 0 auto;
    }

    .filter-btn {
      font-family: 'Montserrat', sans-serif;
      font-size: 0.85rem;
      font-weight: 500;
      padding: 0.55rem 1.4rem;
      border-radius: 999px;
      border: 1.5px solid var(--burgundy);
      background-color: transparent;
      color: var(--burgundy);
      cursor: pointer;
      transition: all 0.25s ease;
    }

    .filter-btn:hover {
      background-color: rgba(62, 15, 32, 0.08);
    }

    .filter-btn.active {
      background-color: var(--burgundy);
      color: var(--cream);
    }

    /* Product Grid */
    .catalog {
      max-width: 1150px;
      margin: 0 auto;
      padding: 0 1.25rem 3.5rem;
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(240px, 1fr));
      gap: 1.5rem;
    }

    .card {
      background-color: var(--white);
      border: 1px solid rgba(201, 169, 110, 0.35);
      border-radius: 12px;
      overflow: hidden;
      display: flex;
      flex-direction: column;
      transition: transform 0.25s ease, box-shadow 0.25s ease;
    }

    .card:hover {
      transform: translateY(-4px);
      box-shadow: 0 10px 24px rgba(62, 15, 32, 0.08);
    }

    .card-img {
      aspect-ratio: 1 / 1;
      background: linear-gradient(145deg, #f5ead4, #ebd9b5);
      display: flex;
      align-items: center;
      justify-content: center;
      color: var(--burgundy);
      font-size: 0.85rem;
      position: relative;
      overflow: hidden;
    }

    .card-img img {
      width: 100%;
      height: 100%;
      object-fit: cover;
    }

    .card-body {
      padding: 1.15rem;
      text-align: center;
      display: flex;
      flex-direction: column;
      flex-grow: 1;
    }

    .card-category {
      font-size: 0.68rem;
      text-transform: uppercase;
      letter-spacing: 0.15em;
      color: var(--gold);
      margin-bottom: 0.25rem;
      font-weight: 600;
    }

    .card-title {
      font-family: 'Cormorant Garamond', serif;
      font-size: 1.35rem;
      font-weight: 600;
      color: var(--burgundy);
      margin-bottom: 0.25rem;
    }

    .card-desc {
      font-size: 0.8rem;
      color: var(--text-muted);
      margin-bottom: 0.75rem;
      flex-grow: 1;
    }

    .card-price {
      font-size: 1rem;
      font-weight: 600;
      color: var(--text-dark);
      margin-bottom: 0.9rem;
    }

    .wa-btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 0.45rem;
      background-color: var(--burgundy);
      color: var(--cream);
      text-decoration: none;
      font-size: 0.8rem;
      font-weight: 500;
      padding: 0.6rem 1rem;
      border-radius: 999px;
      transition: background-color 0.25s ease;
    }

    .wa-btn:hover {
      background-color: var(--burgundy-dark);
    }

    /* Trust Banner */
    .trust-banner {
      background-color: #f6efe0;
      border-top: 1px solid rgba(201, 169, 110, 0.3);
      border-bottom: 1px solid rgba(201, 169, 110, 0.3);
      padding: 2rem 1rem;
    }

    .trust-grid {
      max-width: 1000px;
      margin: 0 auto;
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 1.5rem;
      text-align: center;
    }

    .trust-item h3 {
      font-family: 'Cormorant Garamond', serif;
      font-size: 1.2rem;
      color: var(--burgundy);
      margin-bottom: 0.2rem;
    }

    .trust-item p {
      font-size: 0.8rem;
      color: var(--text-muted);
    }

    /* Footer */
    footer {
      background-color: var(--burgundy);
      color: var(--cream);
      text-align: center;
      padding: 3rem 1rem 2rem;
    }

    footer h2 {
      font-family: 'Cormorant Garamond', serif;
      font-size: 2rem;
      font-weight: 500;
      margin-bottom: 0.6rem;
    }

    .footer-wa {
      display: inline-block;
      color: var(--gold-light);
      text-decoration: none;
      font-size: 1rem;
      font-weight: 500;
      border-bottom: 1px solid var(--gold);
      padding-bottom: 2px;
      margin-bottom: 1.5rem;
      transition: color 0.2s ease;
    }

    .footer-wa:hover {
      color: var(--white);
    }

    .copyright {
      font-size: 0.72rem;
      color: rgba(253, 249, 240, 0.6);
      letter-spacing: 0.08em;
    }

    @media (max-width: 600px) {
      .catalog {
        grid-template-columns: repeat(2, 1fr);
        gap: 0.9rem;
        padding: 0 0.85rem 2.5rem;
      }
      .card-body {
        padding: 0.85rem;
      }
      .card-title {
        font-size: 1.15rem;
      }
      .card-desc {
        display: none;
      }
      .wa-btn {
        font-size: 0.72rem;
        padding: 0.5rem 0.6rem;
      }
    }
  </style>
</head>
<body>

  <header>
    <div class="logo-wrap" aria-label="Logo BM">
      <svg width="88" height="88" viewBox="0 0 100 100" fill="none" xmlns="http://www.w3.org/2000/svg">
        <circle cx="50" cy="50" r="24" stroke="#e6d5b8" stroke-width="1.2"/>
        <g stroke="#e6d5b8" stroke-width="1.2">
          <path d="M50 6 L54 22 L50 26 L46 22 Z"/>
          <path d="M50 94 L54 78 L50 74 L46 78 Z"/>
          <path d="M6 50 L22 46 L26 50 L22 54 Z"/>
          <path d="M94 50 L78 46 L74 50 L78 54 Z"/>
          <path d="M19 19 L33 27 L31 33 L25 31 Z"/>
          <path d="M81 81 L67 73 L69 67 L75 69 Z"/>
          <path d="M81 19 L73 33 L67 31 L69 25 Z"/>
          <path d="M19 81 L27 67 L33 69 L31 75 Z"/>
        </g>
        <text x="50" y="57" text-anchor="middle" fill="#e6d5b8" font-family="Cormorant Garamond, serif" font-size="22" font-weight="600" letter-spacing="1">BM</text>
      </svg>
    </div>
    <h1>ENCANTO'S</h1>
    <p class="subtitle">Joyería en línea · Honduras</p>
  </header>

  <main>
    <nav class="filters" aria-label="Categorías de productos">
      <button class="filter-btn active" data-filter="todos">Todo</button>
      <button class="filter-btn" data-filter="aretes">Aretes</button>
      <button class="filter-btn" data-filter="collares">Collares</button>
      <button class="filter-btn" data-filter="pulseras">Pulseras</button>
    </nav>

    <section class="catalog" id="catalog">
      <!-- Productos cargados por JavaScript -->
    </section>
  </main>

  <section class="trust-banner">
    <div class="trust-grid">
      <div class="trust-item">
        <h3>Envíos a todo Honduras</h3>
        <p>Entregas rápidas y seguras en tu ciudad</p>
      </div>
      <div class="trust-item">
        <h3>Pago flexible</h3>
        <p>Transferencia bancaria o pago contra entrega</p>
      </div>
      <div class="trust-item">
        <h3>Empaque para regalo</h3>
        <p>Listo para sorprender en cualquier ocasión</p>
      </div>
    </div>
  </section>

  <footer>
    <h2>¿Le gustó alguna pieza?</h2>
    <a class="footer-wa" href="https://wa.me/50487394376?text=Hola,%20me%20gustar%C3%ADa%20informaci%C3%B3n%20sobre%20sus%20piezas%20de%20Encanto's" target="_blank" rel="noopener">
      Pedir por WhatsApp: +504 8739-4376
    </a>
    <p class="copyright">© 2026 Encanto's · Todos los derechos reservados</p>
  </footer>

  <script>
    const WHATSAPP_NUMBER = "50487394376";

    // Aquí puedes editar tus productos reales y agregar la URL de cada foto en 'imagen'
    const productos = [
      {
        nombre: "Pulsera Esencia Dorada",
        categoria: "pulseras",
        precio: "L 450",
        descripcion: "Acabado en baño de oro de 18k con broche ajustable.",
        imagen: ""
      },
      {
        nombre: "Aretes Perla Luna",
        categoria: "aretes",
        precio: "L 380",
        descripcion: "Diseño delicado con perla cultivada y poste hipoalergénico.",
        imagen: ""
      },
      {
        nombre: "Collar Solsticio",
        categoria: "collares",
        precio: "L 650",
        descripcion: "Cadena fina de acero inoxidable con dije minimalista.",
        imagen: ""
      },
      {
        nombre: "Pulsera Destello",
        categoria: "pulseras",
        precio: "L 490",
        descripcion: "Pequeñas circonias brillantes ideales para uso diario.",
        imagen: ""
      },
      {
        nombre: "Aretes Argolla Classic",
        categoria: "aretes",
        precio: "L 320",
        descripcion: "Argollas medianas ligeras con brillo duradero.",
        imagen: ""
      },
      {
        nombre: "Collar Corazón Borgoña",
        categoria: "collares",
        precio: "L 720",
        descripcion: "Piedra en tono vino profundo engarzada en dorado.",
        imagen: ""
      }
    ];

    const catalogEl = document.getElementById("catalog");
    const filterBtns = document.querySelectorAll(".filter-btn");

    function renderProductos(filtro = "todos") {
      catalogEl.innerHTML = "";
      const lista = filtro === "todos"
        ? productos
        : productos.filter(p => p.categoria === filtro);

      lista.forEach(p => {
        const mensaje = encodeURIComponent(`Hola, me interesa la pieza: ${p.nombre} (${p.precio})`);
        const waUrl = `https://wa.me/${WHATSAPP_NUMBER}?text=${mensaje}`;

        const imgContent = p.imagen
          ? `<img src="${p.imagen}" alt="${p.nombre}">`
          : `<span>Foto pronto</span>`;

        const card = document.createElement("article");
        card.className = "card";
        card.innerHTML = `
          <div class="card-img">${imgContent}</div>
          <div class="card-body">
            <span class="card-category">${p.categoria}</span>
            <h3 class="card-title">${p.nombre}</h3>
            <p class="card-desc">${p.descripcion}</p>
            <div class="card-price">${p.precio}</div>
            <a class="wa-btn" href="${waUrl}" target="_blank" rel="noopener">Pedir por WhatsApp</a>
          </div>
        `;
        catalogEl.appendChild(card);
      });
    }

    filterBtns.forEach(btn => {
      btn.addEventListener("click", () => {
        filterBtns.forEach(b => b.classList.remove("active"));
        btn.classList.add("active");
        renderProductos(btn.dataset.filter);
      });
    });

    renderProductos("todos");
  </script>
</body>
</html>
