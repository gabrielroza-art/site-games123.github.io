<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Currículo - Gabriel Bürger Roza</title>
  <style>
    :root {
      --ink: #1d2939;
      --muted: #526174;
      --accent: #174a72;
      --line: #d8e0e8;
      --paper: #ffffff;
      --background: #eef2f6;
    }

    * { box-sizing: border-box; }

    /* Esconde o título/link do repositório gerado pelo GitHub Pages */
    .markdown-body > h1:first-child,
    header.page-header,
    .container-lg > h1:first-child {
      display: none !important;
    }

    body {
      margin: 0;
      padding: 32px 16px;
      background: var(--background);
      color: var(--ink);
      font-family: Arial, Helvetica, sans-serif;
      line-height: 1.5;
    }
    .resume {
      width: min(850px, 100%);
      margin: 0 auto;
      padding: 48px 56px;
      background: var(--paper);
      box-shadow: 0 8px 30px rgba(20, 40, 60, .10);
    }
    header {
      padding-bottom: 22px;
      border-bottom: 3px solid var(--accent);
    }
    h1 {
      margin: 0 0 12px;
      color: var(--accent);
      font-size: 30px;
      letter-spacing: .3px;
    }
    .contact {
      display: flex;
      flex-wrap: wrap;
      gap: 6px 20px;
      color: var(--muted);
      font-size: 13px;
    }
    .contact span { overflow-wrap: anywhere; }
    section { margin-top: 25px; }
    h2 {
      margin: 0 0 12px;
      padding-bottom: 7px;
      border-bottom: 1px solid var(--line);
      color: var(--accent);
      font-size: 15px;
      text-transform: uppercase;
      letter-spacing: 1.1px;
    }
    p { margin: 0 0 9px; }
    .entry { margin-bottom: 13px; }
    .entry-title {
      margin-bottom: 3px;
      font-weight: 700;
    }
    .subtle { color: var(--muted); }
    ul {
      margin: 6px 0 0;
      padding-left: 19px;
    }
    li { margin: 0 0 6px; }
    .award-list { columns: 1; }
    @media (max-width: 600px) {
      body { padding: 0; background: white; }
      .resume { padding: 30px 22px; box-shadow: none; }
      h1 { font-size: 25px; }
    }
    @media print {
      body { padding: 0; background: white; }
      .resume {
        width: 100%;
        margin: 0;
        padding: 18mm 17mm;
        box-shadow: none;
      }
      @page { size: A4; margin: 0; }
    }
  </style>
</head>
<body>
  <main class="resume">
    <header>
      <h1>Gabriel Bürger Roza</h1>
      <div class="contact">
        <span>Rua Rio de Janeiro 57, Capitais</span>
        <span>burgergabriel83@gmail.com</span>
        <span>47 98724-1329</span>
      </div>
    </header>

    <section>
      <h2>Perfil</h2>
      <p>Atualmente curso o Ensino Médio no Colégio Salesiano São Paulo (Ascurra, SC) enquanto me especializo na área técnica como aprendiz de Instalações Elétricas Industriais pelo SENAI.</p>
    </section>

    <section>
      <h2>Formação</h2>
      <div class="entry">
        <p class="entry-title">Ensino médio — 2026 a 2028 (previsão)</p>
      </div>
      <div class="entry">
        <p>Atividades de plantas de projetos elétricos profissionais.</p>
      </div>
      <div class="entry">
        <p class="entry-title">Cursos</p>
        <ul>
          <li>Curso profissionalizante Iniciação Profissional nível III (Senai)</li>
          <li>IA na prática (SCTEC)</li>
          <li>Informática Básica (Senai)</li>
        </ul>
      </div>
    </section>

    <section>
      <h2>Experiências Profissionais</h2>
      <div class="entry">
        <p class="entry-title">Metisa (2026)</p>
        <p><strong>Descrição:</strong> Contratado para aprender ensino industrial pelo Senai</p>
        <p><strong>Cargo:</strong> Jovem Aprendiz</p>
      </div>
    </section>

    <section>
      <h2>Premiações</h2>
      <ul class="award-list">
        <li>3º Lugar JESTI de Handebol Masculino Sub 13 (2023)</li>
        <li>2º Lugar JESTI de Handebol Masculino Sub 13 (2024)</li>
        <li>3º Lugar JESTI de Basquete Masculino Sub 14 (2025)</li>
        <li>2º Lugar JESTI de Handebol Masculino Sub 14 (2025)</li>
        <li>3º Lugar JESC de Basquete Masculino Sub 17 (2026)</li>
        <li>3º Lugar JESC de Handebol Masculino Sub 17 (2026)</li>
      </ul>
    </section>
  </main>
</body>
</html>
