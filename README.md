<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8" />
  <title>Махмудов Акмал — БЖЖ спортсмен и тренер</title>
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      color: #111;
      background: #f5f5f5;
      line-height: 1.5;
    }
    a { text-decoration: none; color: inherit; }

    header {
      background: #111;
      color: #fff;
      padding: 14px 20px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      position: sticky;
      top: 0;
      z-index: 10;
    }
    .logo {
      font-weight: 700;
      letter-spacing: 0.08em;
      text-transform: uppercase;
      font-size: 14px;
    }
    nav a {
      margin-left: 16px;
      font-size: 13px;
      opacity: 0.9;
    }
    nav a:hover { opacity: 1; }

    .hero {
      min-height: 70vh;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      padding: 32px 20px 40px;
      max-width: 1100px;
      margin: 0 auto;
      gap: 28px;
    }
    .hero-text { flex: 1 1 320px; }
    .hero-text h1 {
      font-size: 30px;
      margin-bottom: 12px;
    }
    .hero-subtitle {
      font-size: 16px;
      font-weight: 500;
      margin-bottom: 12px;
    }
    .hero-text p {
      font-size: 15px;
      margin-bottom: 20px;
      max-width: 520px;
    }
    .badge {
      display: inline-block;
      padding: 4px 10px;
      border-radius: 999px;
      border: 1px solid #ddd;
      font-size: 11px;
      text-transform: uppercase;
      letter-spacing: 0.08em;
      margin-bottom: 10px;
      background: #fff;
    }

    .hero-buttons {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      margin-bottom: 8px;
    }

    .btn-primary {
      background: #111;
      color: #fff;
      padding: 11px 22px;
      border-radius: 999px;
      font-size: 14px;
      border: none;
      cursor: pointer;
      transition: transform 0.1s ease, box-shadow 0.1s ease, opacity 0.1s ease;
    }
    .btn-primary:hover {
      transform: translateY(-1px);
      box-shadow: 0 8px 18px rgba(0,0,0,0.25);
      opacity: 0.95;
    }

    .btn-ghost {
      background: transparent;
      border-radius: 999px;
      padding: 11px 22px;
      border: 1px solid #ccc;
      font-size: 14px;
      cursor: pointer;
      transition: background 0.1s ease, border-color 0.1s ease;
    }
    .btn-ghost:hover {
      background: #eee;
      border-color: #aaa;
    }

    .hero-note {
      font-size: 13px;
      opacity: 0.85;
      margin-top: 4px;
    }

    .hero-image {
      flex: 1 1 260px;
      background: #ddd;
      border-radius: 16px;
      min-height: 220px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 14px;
      text-align: center;
      padding: 16px;
    }

    section {
      padding: 32px 20px;
      max-width: 1100px;
      margin: 0 auto;
    }
    section h2 {
      font-size: 22px;
      margin-bottom: 18px;
    }

    .section-subtitle {
      font-size: 14px;
      opacity: 0.9;
      margin-bottom: 16px;
      max-width: 650px;
    }

    .cards {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 18px;
    }
    .card {
      background: #fff;
      border-radius: 16px;
      padding: 18px 18px 20px;
      box-shadow: 0 8px 16px rgba(0,0,0,0.04);
      font-size: 14px;
    }
    .card h3 {
      font-size: 16px;
      margin-bottom: 6px;
    }
    .card p {
      font-size: 14px;
      opacity: 0.95;
    }

    .highlight {
      font-weight: 600;
    }

    /* Блок с цифрами */
    .stats {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(160px, 1fr));
      gap: 16px;
      margin-top: 10px;
    }
    .stat {
      background: #fff;
      border-radius: 14px;
      padding: 14px 16px;
      box-shadow: 0 6px 14px rgba(0,0,0,0.03);
      font-size: 13px;
    }
    .stat-value {
      font-size: 20px;
      font-weight: 700;
      margin-bottom: 4px;
    }
    .stat-label {
      opacity: 0.8;
    }

    /* Форматы работы / услуги */
    .service-list {
      list-style: none;
      font-size: 14px;
    }
    .service-list li {
      margin-bottom: 8px;
    }

    /* Блок "С кем работаю" */
    .tags {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
      margin-top: 6px;
    }
    .tag {
      display: inline-block;
      padding: 4px 10px;
      border-radius: 999px;
      font-size: 11px;
      background: #f0f0f0;
      white-space: nowrap;
    }

    /* Блок сотрудничества */
    .collab-box {
      background: #111;
      color: #fff;
      border-radius: 16px;
      padding: 20px;
      margin-top: 10px;
      font-size: 14px;
    }

    /* Контакты / форма */
    .contact-grid {
      display: grid;
      grid-template-columns: 1.3fr 1fr;
      gap: 20px;
    }
    .contact-card {
      background: #fff;
      border-radius: 16px;
      padding: 18px 18px 20px;
      box-shadow: 0 8px 16px rgba(0,0,0,0.04);
      font-size: 14px;
    }
    form label {
      display: block;
      font-size: 13px;
      margin-bottom: 4px;
    }
    form input, form textarea {
      width: 100%;
      border-radius: 12px;
      border: 1px solid #ccc;
      padding: 9px 10px;
      font-size: 14px;
      margin-bottom: 10px;
      outline: none;
    }
    form input:focus, form textarea:focus {
      border-color: #111;
    }
    form textarea {
      resize: vertical;
      min-height: 80px;
    }

    footer {
      padding: 20px;
      text-align: center;
      font-size: 12px;
      opacity: 0.8;
    }

    @media (max-width: 768px) {
      header { flex-wrap: wrap; gap: 8px; }
      nav { width: 100%; display: flex; justify-content: flex-end; flex-wrap: wrap; }
      .hero { padding-top: 22px; }
      .hero-text h1 { font-size: 24px; }
      .hero-subtitle { font-size: 15px; }
      .contact-grid { grid-template-columns: 1fr; }
    }
  </style>
</head>
<body>

<header>
  <div class="logo">MAKHMUDOV AKMAL</div>
  <nav>
    <a href="#about">Обо мне</a>
    <a href="#work">Как я работаю</a>
    <a href="#collab">Сотрудничество</a>
    <a href="#contact">Контакты</a>
  </nav>
</header>

<section class="hero">
  <div class="hero-text">
    <div class="badge">Узбекистан · Brazilian Jiu-Jitsu</div>
    <h1>Махмудов Акмал — спортсмен и тренер по бразильскому джиу-джитсу</h1>
    <div class="hero-subtitle">
      Синий пояс по БЖЖ. Действующий спортсмен и тренер Kaizen Jiu-Jitsu Academy.
    </div>
    <p>
      Я выступаю на соревнованиях и помогаю другим прогрессировать в джиу-джитсу —
      от первых шагов на ковре до подготовки к турнирам. Работаю с детьми и взрослыми,
      веду тренировки и делюсь опытом в Instagram.
    </p>
    <div class="hero-buttons">
      <a href="#contact"><button class="btn-primary">Записаться на тренировки</button></a>
      <a href="#collab"><button class="btn-ghost">Реклама / сотрудничество</button></a>
    </div>
    <div class="hero-note">
      Основано на дисциплине, уважении и постоянном прогрессе — Kaizen.
    </div>
  </div>
  <div class="hero-image">
    Здесь можно поставить твоё фото в кимоно / с медалью или коллаж с соревнований.
    <br><br>
    Заменить этот блок на картинку можно через &lt;img src="photo.jpg" alt="Akmal"&gt;.
  </div>
</section>

<section id="about">
  <h2>Обо мне</h2>
  <p class="section-subtitle">
    Меня зовут <span class="highlight">Махмудов Акмал</span>. Я из Узбекистана, синий пояс по бразильскому джиу-джитсу,
    действующий спортсмен и тренер Kaizen Jiu-Jitsu Academy. Я выступаю на соревнованиях и
    параллельно помогаю ученикам расти в спорте и в жизни через джиу-джитсу.
  </p>

  <div class="stats">
    <div class="stat">
      <div class="stat-value">20+</div>
      <div class="stat-label">лет — мой возраст, спортивный путь с детства</div>
    </div>
    <div class="stat">
      <div class="stat-value">4400+</div>
      <div class="stat-label">подписчиков в Instagram</div>
    </div>
    <div class="stat">
      <div class="stat-value">1.6M+</div>
      <div class="stat-label">охват аккаунта за месяц</div>
    </div>
  </div>

  <div class="cards" style="margin-top: 22px;">
    <div class="card">
      <h3>Спортсмен</h3>
      <p>
        Участвую в турнирах по бразильскому джиу-джитсу, постоянно тренируюсь и укрепляю
        технику, физику и психологическую готовность к соревнованиям.
      </p>
    </div>
    <div class="card">
      <h3>Тренер</h3>
      <p>
        В Kaizen Jiu-Jitsu Academy я работаю с детьми и взрослыми. Помогаю новичкам встать
        на ковёр уверенно, а опытным спортсменам — выйти на новый уровень.
      </p>
    </div>
    <div class="card">
      <h3>Онлайн-присутствие</h3>
      <p>
        Активно веду Instagram: делюсь тренировками, отрывками спаррингов, мыслями о спорте
        и жизни, показываю путь спортсмена изнутри.
      </p>
    </div>
  </div>
</section>

<section id="work">
  <h2>Как я работаю</h2>
  <p class="section-subtitle">
    Я верю в простой принцип: ежедневный маленький прогресс даёт большой результат. Работаю
    без «волшебных таблеток» — только честная тренировка, дисциплина и уважение к партнёрам.
  </p>

  <div class="cards">
    <div class="card">
      <h3>Форматы тренинга</h3>
      <ul class="service-list">
        <li>• Групповые тренировки в Kaizen Jiu-Jitsu Academy</li>
        <li>• Индивидуальные занятия 1-на-1</li>
        <li>• Подготовка к соревнованиям (план + отработка)</li>
        <li>• Разбор поединков и ошибок</li>
      </ul>
    </div>
    <div class="card">
      <h3>С кем я работаю</h3>
      <p>Я открыт к работе со спортсменами и брендами, которым близки честный спорт и развитие.</p>
      <div class="tags">
        <span class="tag">Дети</span>
        <span class="tag">Подростки</span>
        <span class="tag">Взрослые</span>
        <span class="tag">Новички</span>
        <span class="tag">Турнирные бойцы</span>
      </div>
    </div>
    <div class="card">
      <h3>Что получают мои ученики</h3>
      <ul class="service-list">
        <li>• Основа техники БЖЖ и понимание позиции</li>
        <li>• Улучшение физической формы и уверенности</li>
        <li>• Настоящая дисциплина и уважение к сопернику</li>
        <li>• Понимание, как переносить принципы джиу-джитсу в жизнь</li>
      </ul>
    </div>
  </div>
</section>

<section id="collab">
  <h2>Сотрудничество и реклама</h2>
  <p class="section-subtitle">
    Я открыт к сотрудничеству с брендами одежды, экипировки, спортивного питания и
    сервисами, которые связаны со спортом и образом жизни спортсмена.
  </p>

  <div class="collab-box">
    <p style="margin-bottom: 10px;">
      📣 Форматы сотрудничества:
    </p>
    <ul class="service-list">
      <li>• Обзоры и честные отзывы о спортивной одежде и экипировке</li>
      <li>• Интеграции в контент: тренировки, сторис, рилс</li>
      <li>• Совместные розыгрыши и промо-акции</li>
      <li>• Долгосрочное амбассадорство бренда</li>
    </ul>
    <p style="margin-top: 12px; font-size: 13px; opacity: 0.9;">
      Если вы представляете бренд и хотите выйти на аудиторию, связанную со спортом, БЖЖ,
      саморазвитием и дисциплиной — напишите мне, обсудим формат.
    </p>
  </div>
</section>

<section id="contact">
  <h2>Контакты</h2>
  <p class="section-subtitle">
    Если вы хотите тренироваться, пригласить меня на семинар или обсудить сотрудничество —
    заполните форму или напишите напрямую в мессенджеры и соцсети.
  </p>

  <div class="contact-grid">
    <div class="contact-card">
      <form>
        <label for="name">Имя</label>
        <input id="name" type="text" placeholder="Ваше имя" />

        <label for="type">Цель обращения</label>
        <input id="type" type="text" placeholder="Тренировки / Реклама / Семинар" />

        <label for="contact">Контакт (Telegram / WhatsApp / Instagram)</label>
        <input id="contact" type="text" placeholder="@username или номер телефона" />

        <label for="message">Сообщение</label>
        <textarea id="message" placeholder="Кратко опишите, что вас интересует"></textarea>

        <button type="submit" class="btn-primary">Отправить</button>
      </form>
    </div>
    <div class="contact-card">
      <h3>Как меня найти</h3>
      <p>📍 Ташкент, Узбекистан</p>
      <p>Тренируюсь и провожу занятия в Kaizen Jiu-Jitsu Academy.</p>
      <br />
      <p>📱 Телефон: +998 ** *** ** **</p>
      <p>📲 Telegram / WhatsApp: +998 ** *** ** **</p>
      <p>📸 Instagram: <span class="highlight">@your_instagram</span></p>
      <br />
      <p style="font-size: 13px; opacity: 0.9;">
        Для быстрых вопросов лучше писать в Telegram или Instagram Direct.
      </p>
    </div>
  </div>
</section>

<footer>
  © 2025 Махмудов Акмал. Личный бренд. Все права защищены.
</footer>

</body>
</html>
