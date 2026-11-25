<!DOCTYPE html>
<html lang="de">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Meine schlichte Website</title>
  <style>
    body {
      font-family: system-ui, -apple-system, sans-serif;
      line-height: 1.6;
      color: #222;
      background-color: #fafafa;
      max-width: 680px;
      margin: 4rem auto;
      padding: 0 1.5rem;
    }

    header {
      margin-bottom: 3rem;
      border-bottom: 1px solid #e0e0e0;
      padding-bottom: 1rem;
    }

    h1 {
      font-size: 1.8rem;
      margin: 0 0 0.5rem 0;
    }

    nav a {
      margin-right: 1rem;
      color: #0066cc;
      text-decoration: none;
    }

    nav a:hover {
      text-decoration: underline;
    }

    section {
      margin-bottom: 2.5rem;
    }

    img {
      max-width: 100%;
      height: auto;
      border-radius: 6px;
      display: block;
      margin: 1.5rem 0;
    }

    footer {
      margin-top: 4rem;
      font-size: 0.85rem;
      color: #666;
      border-top: 1px solid #e0e0e0;
      padding-top: 1rem;
    }
  </style>
</head>
<body>

  <header>
    <h1>Willkommen auf meiner Website</h1>
    <nav>
      <a href="#ueber">Über mich</a>
      <a href="#projekte">Projekte</a>
      <a href="#kontakt">Kontakt</a>
    </nav>
  </header>

  <main>
    <section id="ueber">
      <h2>Über mich</h2>
      <img src="bsp.jpg" alt="Beschreibung des Bildes">
      <p>Das ist eine minimale, schnelle Website ohne unnötigen Ballast. Sie funktioniert sofort in jedem Browser und passt sich automatisch an Smartphones und Desktop-Bildschirme an.</p>
    </section>

    <section id="projekte">
      <h2>Projekte</h2>
      <ul>
        <li><strong>Projekt 1:</strong> Kurze Beschreibung des ersten Projekts.</li>
        <li><strong>Projekt 2:</strong> Kurze Beschreibung des zweiten Projekts.</li>
      </ul>
    </section>

    <section id="kontakt">
      <h2>Kontakt</h2>
      <p>Du erreichst mich per E-Mail unter <a href="mailto:hallo@beispiel.ch">hallo@beispiel.ch</a>.</p>
    </section>
  </main>

  <footer>
    <p>&copy; 2026 Dein Name</p>
  </footer>

</body>
</html>
