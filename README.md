<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Currículo — Gabriel Bürger Roza</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg-page: #e2e8f0;
      --paper: #ffffff;
      --sidebar-bg: #0f172a;
      --sidebar-text: #f8fafc;
      --sidebar-muted: #94a3b8;
      --primary: #0284c7;
      --primary-glow: rgba(2, 132, 199, 0.15);
      --accent: #f59e0b;
      --ink: #1e293b;
      --muted: #475569;
      --border: #e2e8f0;
      --card-bg: #f8fafc;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    /* Oculta qualquer cabeçalho automático caso hospedado no GitHub Pages como README */
    .markdown-body > h1:first-of-type,
    header.page-header,
    h1 a[href*="github.io"] {
      display: none !important;
    }

    body {
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
      background: var(--bg-page);
      color: var(--ink);
      line-height: 1.6;
      padding: 32px 16px;
      -webkit-font-smoothing: antialiased;
    }

    /* Barra de ferramentas superior */
    .toolbar {
      max-width: 920px;
      margin: 0 auto 16px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
    }

    .badge-status {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      background: #ffffff;
      color: var(--ink);
      padding: 6px 14px;
      border-radius: 999px;
      font-size: 12.5px;
      font-weight: 600;
      box-shadow: 0 2px 8px rgba(15, 23, 42, 0.06);
    }

    .dot {
      width: 8px;
      height: 8px;
      background: #10b981;
      border-radius: 50%;
      box-shadow: 0 0 0 3px rgba(16, 185, 129, 0.2);
    }

    .btn-print {
      background: var(--sidebar-bg);
      color: #ffffff;
      border: none;
      padding: 10px 18px;
      border-radius: 8px;
      font-family: inherit;
      font-size: 13.5px;
      font-weight: 600;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 8px;
      box-shadow: 0 4px 12px rgba(15, 23, 42, 0.15);
      transition: transform 0.15s ease, background 0.2s ease;
    }

    .btn-print:hover {
      background: var(--primary);
      transform: translateY(-1px);
    }

    /* Estrutura Principal em 2 Colunas */
    .resume {
      max-width: 920px;
      margin: 0 auto;
      background: var(--paper);
      border-radius: 14px;
      overflow: hidden;
      display: grid;
      grid-template-columns: 300px 1fr;
      box-shadow: 0 20px 40px rgba(15, 23, 42, 0.12);
    }

    /* Coluna Esquerda (Sidebar Escura) */
    .sidebar {
      background: var(--sidebar-bg);
      color: var(--sidebar-text);
      padding: 40px 28px;
      display: flex;
      flex-direction: column;
      gap: 32px;
      position: relative;
    }

    .sidebar::before {
      content: "";
      position: absolute;
      top: 0;
      left: 0;
      right: 0;
      height: 5px;
      background: linear-gradient(90deg, var(--primary), var(--accent));
    }

    .monogram {
      width: 68px;
      height: 68px;
      border-radius: 16px;
      background: linear-gradient(135deg, var(--primary), #0369a1);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 24px;
      font-weight: 800;
      letter-spacing: 1px;
      color: #fff;
      margin-bottom: 16px;
      box-shadow: 0 8px 20px rgba(2, 132, 199, 0.35);
    }

    .sidebar h1 {
      font-size: 24px;
      font-weight: 800;
      line-height: 1.2;
      margin-bottom: 8px;
      letter-spacing: -0.4px;
    }

    .role-tag {
      display: inline-block;
      font-size: 12.5px;
      font-weight: 600;
      color: #38bdf8;
      background: rgba(56, 189, 248, 0.12);
      border: 1px solid rgba(56, 189, 248, 0.25);
      padding: 4px 10px;
      border-radius: 6px;
      line-height: 1.4;
    }

    .side-section h3 {
      font-size: 11.5px;
      text-transform: uppercase;
      letter-spacing: 1.5px;
      color: var(--sidebar-muted);
      margin-bottom: 14px;
      padding-bottom: 6px;
      border-bottom: 1px solid rgba(255, 255, 255, 0.1);
    }

    .contact-list {
      list-style: none;
      display: flex;
      flex-direction: column;
      gap: 12px;
      font-size: 13px;
    }

    .contact-list li {
      display: flex;
      align-items: flex-start;
      gap: 10px;
      color: #e2e8f0;
    }

    .contact-list a {
      color: #e2e8f0;
      text-decoration: none;
      word-break: break-word;
    }

    .contact-list a:hover {
      color: #38bdf8;
      text-decoration: underline;
    }

    .contact-list svg {
      width: 16px;
      height: 16px;
      fill: #38bdf8;
      flex-shrink: 0;
      margin-top: 3px;
    }

    .skill-pills {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
    }

    .pill {
      background: rgba(255, 255, 255, 0.07);
      border: 1px solid rgba(255, 255, 255, 0.12);
      color: #f1f5f9;
      font-size: 12px;
      font-weight: 500;
      padding: 5px 10px;
      border-radius: 6px;
    }

    .highlight-box {
      background: rgba(245, 158, 11, 0.1);
      border-left: 3px solid var(--accent);
      padding: 12px 14px;
      border-radius: 0 8px 8px 0;
      font-size: 12.5px;
      color: #fde68a;
    }

    /* Coluna Direita (Conteúdo Principal) */
    .main-content {
      padding: 40px 44px;
      display: flex;
      flex-direction: column;
      gap: 28px;
    }

    .section-title {
      display: flex;
      align-items: center;
      gap: 10px;
      font-size: 15px;
      font-weight: 800;
      text-transform: uppercase;
      letter-spacing: 1px;
      color: var(--sidebar-bg);
      margin-bottom: 14px;
      padding-bottom: 8px;
      border-bottom: 2px solid var(--border);
    }

    .section-title svg {
      width: 18px;
      height: 18px;
      fill: var(--primary);
    }

    .profile-text {
      font-size: 14.
