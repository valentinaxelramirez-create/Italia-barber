# Italia-barber<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="Italia Barber Oficial en Ciudad Evita. Cortes y perfilado de barba. Pedí tu turno por WhatsApp.">
  <title>Italia Barber Oficial | Ciudad Evita</title>

  <style>
    :root {
      --fondo: #08111f;
      --superficie: #121f32;
      --azul: #4da3ff;
      --azul-claro: #c9e2ff;
      --texto: #f4f8ff;
      --secundario: #b4c2d6;
      --borde: rgba(201, 226, 255, 0.16);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      background: var(--fondo);
      color: var(--texto);
      font-family: Arial, Helvetica, sans-serif;
      line-height: 1.6;
    }

    a {
      color: inherit;
      text-decoration: none;
    }

    .contenedor {
      width: min(1100px, 90%);
      margin: 0 auto;
    }

    header {
      position: sticky;
      top: 0;
      z-index: 10;
      padding: 20px 0;
      border-bottom: 1px solid var(--borde);
      background: rgba(8, 17, 31, 0.92);
      backdrop-filter: blur(10px);
    }

    .navegacion {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 20px;
    }

    .logo {
      color: var(--azul-claro);
      font-size: 1.15rem;
      font-weight: 800;
      letter-spacing: 1px;
    }

    .nav-links {
      display: flex;
      gap: 25px;
      color: var(--secundario);
      font-size: 0.95rem;
    }

    .nav-links a:hover {
      color: var(--azul);
    }

    .hero {
      min-height: 580px;
      display: flex;
      align-items: center;
      padding: 80px 0;
      background:
        radial-gradient(ellipse at 75% 45%, rgba(45, 115, 220, 0.28), transparent 40%),
        linear-gradient(135deg, #08111f 40%, #132844);
    }

    .hero-contenido {
      max-width: 700px;
    }

    .etiqueta {
      display: inline-block;
      margin-bottom: 18px;
      padding: 7px 13px;
      border: 1px solid var(--borde);
      border-radius: 30px;
      color: var(--azul-claro);
      font-size: 0.85rem;
      letter-spacing: 1px;
      text-transform: uppercase;
    }

    h1 {
      margin-bottom: 18px;
      font-size: clamp(3rem, 8vw, 6rem);
      line-height: 0.98;
      letter-spacing: -3px;
    }

    h1 span {
      color: var(--azul);
    }

    .hero p {
      max-width: 540px;
      margin-bottom: 30px;
      color: var(--secundario);
      font-size: 1.1rem;
    }

    .boton {
      display: inline-block;
      padding: 13px 22px;
      border: 0;
      border-radius: 8px;
      background: var(--azul);
      color: #06111f;
      font-weight: 700;
      transition: transform 0.2s, background 0.2s;
    }

    .boton:hover {
      transform: translateY(-2px);
      background: var(--azul-claro);
    }

    section {
      padding: 78px 0;
    }

    .titulo-seccion {
      margin-bottom: 10px;
      color: var(--azul);
      font-size: 0.85rem;
      font-weight: 700;
      letter-spacing: 2px;
      text-transform: uppercase;
    }

    h2 {
      margin-bottom: 30px;
      font-size: clamp(2rem, 5vw, 3rem);
      line-height: 1.1;
    }

    .servicios {
      background: #0e1725;
    }

    .tarjetas {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 18px;
    }

    .tarjeta {
      min-height: 220px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      padding: 25px;
      border: 1px solid var(--borde);
      border-radius: 12px;
      background: var(--superficie);
      transition: transform 0.2s, border-color 0.2s;
    }

    .tarjeta:hover {
      transform: translateY(-5px);
      border-color: var(--azul);
    }

    .emoji {
      margin-bottom: 15px;
      font-size: 2.5rem;
    }

    .tarjeta h3 {
      margin-bottom: 16px;
      font-size: 1.15rem;
    }

    .precio {
      color: var(--azul-claro);
      font-size: 1.8rem;
      font-weight: 800;
    }

    .sobre {
      display: grid;
      grid-template-columns: 1.1fr 0.9fr;
      align-items: center;
      gap: 50px;
    }

    .sobre p,
    .datos p {
      color: var(--secundario);
    }

    .caja-datos {
      padding: 28px;
      border: 1px solid var(--borde);
      border-radius: 12px;
      background: var(--superficie);
    }

    .dato {
      padding: 13px 0;
      border-bottom: 1px solid var(--borde);
    }

    .dato:last-child {
      border-bottom: 0;
    }

    .dato strong {
      display: block;
      margin-bottom: 3px;
      color: var(--azul-claro);
    }

    .instagram {
      color: var(--azul-claro);
    }

    .cta {
      padding: 55px 25px;
      border: 1px solid var(--borde);
      border-radius: 16px;
      background: linear-gradient(135deg, #172c48, #111b2b);
      text-align: center;
    }

    .cta h2 {
      margin-bottom: 14px;
    }

    .cta p {
      margin-bottom: 24px;
      color: var(--secundario);
    }

    footer {
      padding: 25px 0;
      border-top: 1px solid var(--borde);
      color: var(--secundario);
      font-size: 0.9rem;
      text-align: center;
    }

    @media (max-width: 700px) {
      .nav-links {
        gap: 12px;
        font-size: 0.85rem;
      }

      .tarjetas,
      .sobre {
        grid-template-columns: 1fr;
      }

      .hero {
        min-height: 500px;
      }

      section {
        padding: 58px 0;
      }
    }

    @media (max-width: 430px) {
      .navegacion {
        align-items: flex-start;
        flex-direction: column;
      }

      .nav-links {
        width: 100%;
        justify-content: space-between;
      }

      .logo {
        font-size: 1rem;
      }
    }
  </style>
</head>

<body>
  <header>
    <div class="contenedor navegacion">
      <a class="logo" href="#inicio">ITALIA BARBER OFICIAL</a>

      <nav class="nav-links" aria-label="Navegación principal">
        <a href="#servicios">Servicios</a>
        <a href="#barberia"> barbería</a>
        <a href="#contacto">Contacto</a>
      </nav>
    </div>
  </header>

  <main>
    <section class="hero" id="inicio">
      <div class="contenedor hero-contenido">
        <span class="etiqueta">Barbería en Ciudad Evita</span>
        <h1>Tu estilo y cambio buscado,<br><span>en un solo lugar.</span></h1>
        <p>Cortes y perfilados con atención al detalle. Elegí tu servicio y consultá por tu próximo turno.</p>

        <a class="boton"
           href="https://wa.me."
           target="_blank"
           rel="noopener noreferrer">
          Pedir turno por WhatsApp
        </a>
      </div>
    </section>

    <section class="servicios" id="servicios">
      <div class="contenedor">
        <p class="titulo-seccion">Servicios</p>
        <h2>Elegí tu estilo</h2>

        <div class="tarjetas">
          <article class="tarjeta">
            <div>
              <div class="emoji" aria-hidden="true">✂️</div>
              <h3>Corte básico</h3>
            </div>
            <p class="precio">$10.000</p>
          </article>

          <article class="tarjeta">
            <div>
              <div class="emoji" aria-hidden="true">💈</div>
              <h3>Corte + perfilado</h3>
            </div>
            <p class="precio">$12.000</p>
          </article>

          <article class="tarjeta">
            <div>
              <div class="emoji" aria-hidden="true">🧔</div>
              <h3>Corte + perfilado de barba</h3>
            </div>
            <p class="precio">$13.000</p>
          </article>
        </div>
      </div>
    </section>

    <section id="barberia">
      <div class="contenedor sobre">
        <div>
          <p class="titulo-seccion">Italia Barber Oficial</p>
          <h2>Un buen corte cambia todo.</h2>
          <p>Un espacio para renovar tu estilo y disfrutar de una atención dedicada. Escribinos para consultar disponibilidad y reservar tu turno.</p>
        </div>

        <div class="caja-datos datos">
          <div class="dato">
            <strong>Dirección</strong>
            <p>las lilas 500, barrio 22 de Enero, Ciudad Evita</p>
          </div>

          <div class="dato">
            <strong>Días y horarios</strong>
            <p>Lunes a sábados, de 10:00 a 22:00</p>
          </div>

          <div class="dato">
            <strong>Instagram</strong>
            <a class="instagram"
               href="https://instagram.com"
               target="_blank"
               rel="noopener noreferrer">
              @italiabarberofc
            </a>
          </div>
        </div>
      </div>
    </section>

    <section id="contacto">
      <div class="contenedor">
        <div class="cta">
          <p class="titulo-seccion">Reservas</p>
          <h2>¿Listo para tu próximo corte?</h2>
          <p>Mandanos un mensaje y consultá por tu turno.</p>

          <a class="boton"
             href="https://wa.me."
             target="_blank"
             rel="noopener noreferrer">
            WhatsApp
          </a>
        </div>
      </div>
    </section>
  </main>

  <footer>
    <div class="contenedor">
      <p>© 2026 Italia Barber Oficial - Ciudad Evita</p>
    </div>
  </footer>
</body>
</html>
