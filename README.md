<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="Семён Захаренко — создание современных сайтов для бизнеса и проектов в Красноярском крае.">
  <title>Семён Захаренко — создание сайтов</title>
  <style>
    :root {
      --bg: #0b1220;
      --panel: #121e30;
      --panel2: #17263a;
      --text: #f3f7fb;
      --muted: #a9b8c9;
      --accent: #31d6c3;
      --accent2: #8af0df;
      --line: rgba(255,255,255,.1);
    }
    * { box-sizing: border-box; }
    html { scroll-behavior: smooth; }
    body {
      margin: 0;
      background: radial-gradient(circle at 80% 0%, #17394a 0, transparent 30%), var(--bg);
      color: var(--text);
      font-family: Arial, Helvetica, sans-serif;
      line-height: 1.6;
    }
    a { color: inherit; text-decoration: none; }
    .wrap { width: min(1100px, calc(100% - 36px)); margin: 0 auto; }
    header {
      position: sticky; top: 0; z-index: 10;
      background: rgba(11,18,32,.88); backdrop-filter: blur(12px);
      border-bottom: 1px solid var(--line);
    }
    .nav { min-height: 72px; display: flex; align-items: center; justify-content: space-between; gap: 20px; }
    .brand { font-weight: 800; letter-spacing: .5px; font-size: 19px; }
    .brand span { color: var(--accent); }
    nav { display: flex; gap: 22px; color: var(--muted); font-size: 14px; }
    nav a:hover { color: var(--accent); }
    .hero { padding: 88px 0 76px; }
    .tag {
      display: inline-block; border: 1px solid rgba(49,214,195,.35);
      color: var(--accent2); background: rgba(49,214,195,.08);
      border-radius: 30px; padding: 7px 13px; font-size: 13px;
    }
    h1 { font-size: clamp(38px, 7vw, 68px); line-height: 1.06; margin: 22px 0; max-width: 800px; }
    h1 span { color: var(--accent); }
    .lead { max-width: 650px; color: var(--muted); font-size: 18px; }
    .actions { display: flex; flex-wrap: wrap; gap: 12px; margin-top: 30px; }
    .btn {
      display: inline-flex; align-items: center; justify-content: center;
      padding: 13px 20px; border-radius: 10px; font-weight: 700;
      background: var(--accent); color: #06201e; transition: .2s;
    }
    .btn:hover { transform: translateY(-2px); background: var(--accent2); }
    .btn.secondary { background: transparent; color: var(--text); border: 1px solid var(--line); }
    section { padding: 62px 0; }
    .eyebrow { color: var(--accent); text-transform: uppercase; letter-spacing: 2px; font-size: 12px; font-weight: 700; }
    h2 { font-size: clamp(28px, 4vw, 40px); margin: 8px 0 14px; line-height: 1.15; }
    .sub { color: var(--muted); max-width: 680px; margin: 0 0 28px; }
    .grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 16px; }
    .card {
      background: linear-gradient(145deg, var(--panel2), var(--panel));
      border: 1px solid var(--line); border-radius: 16px; padding: 23px;
    }
    .card h3 { margin: 8px 0; font-size: 20px; }
    .card p { color: var(--muted); margin: 0; }
    .symbol { font-size: 25px; }
    .price { color: var(--accent); font-size: 27px; font-weight: 800; margin: 12px 0; }
    .card ul { padding-left: 18px; color: var(--muted); }
    .card li { margin: 7px 0; }
    .steps { display: grid; grid-template-columns: repeat(4, 1fr); gap: 14px; counter-reset: step; }
    .step { border-top: 2px solid var(--accent); padding: 17px 5px 0; }
    .step strong { display: block; font-size: 18px; margin-bottom: 6px; }
    .step p { margin: 0; color: var(--muted); font-size: 14px; }
    .about { display: grid; grid-template-columns: 1.2fr .8fr; gap: 24px; align-items: center; }
    .note { background: rgba(49,214,195,.08); border: 1px solid rgba(49,214,195,.25); border-radius: 16px; padding: 25px; }
    .note strong { color: var(--accent2); font-size: 18px; }
    .contact { text-align: center; background: linear-gradient(135deg, #123b45, #14253a); border: 1px solid var(--line); border-radius: 22px; padding: 42px 24px; }
    .contact p { color: #c4d5df; }
    footer { border-top: 1px solid var(--line); padding: 24px 0; color: var(--muted); font-size: 13px; }
    .foot { display: flex; justify-content: space-between; gap: 12px; flex-wrap: wrap; }
    @media (max-width: 760px) {
      nav { display: none; }
      .hero { padding: 65px 0 50px; }
      .grid, .steps, .about { grid-template-columns: 1fr; }
      section { padding: 48px 0; }
    }
  </style>
</head>
<body>
  <header>
    <div class="wrap nav">
      <a class="brand" href="#top">SEMYON<span>WEB</span></a>
      <nav aria-label="Основная навигация">
        <a href="#services">Услуги</a>
        <a href="#prices">Цены</a>
        <a href="#about">Обо мне</a>
        <a href="#contacts">Контакты</a>
      </nav>
    </div>
  </header>

  <main id="top">
    <div class="wrap hero">
      <span class="tag">Разработка сайтов · Красноярский край</span>
      <h1>Сайт, который помогает вашему делу <span>расти.</span></h1>
      <p class="lead">Создаю современные и понятные сайты для небольших компаний, предпринимателей и личных проектов. Продуманный дизайн, удобная структура и корректное отображение на телефонах.</p>
      <div class="actions">
        <a class="btn" href="https://t.me/tverskoyy228" target="_blank" rel="noopener noreferrer">Обсудить проект в Telegram</a>
        <a class="btn secondary" href="#prices">Посмотреть цены</a>
      </div>
    </div>

    <section id="services">
      <div class="wrap">
        <div class="eyebrow">Что я предлагаю</div>
        <h2>Услуги</h2>
        <p class="sub">Подберём формат сайта под задачу — от простой страницы с контактами до многостраничного сайта компании.</p>
        <div class="grid">
          <article class="card">
            <div class="symbol">▣</div>
            <h3>Сайт-визитка</h3>
            <p>Кратко рассказывает о вас, вашей деятельности, услугах и способах связи.</p>
          </article>
          <article class="card">
            <div class="symbol">◇</div>
            <h3>Сайт для бизнеса</h3>
            <p>Структурированная презентация компании, услуг, преимуществ и портфолио.</p>
          </article>
          <article class="card">
            <div class="symbol">✦</div>
            <h3>Промо-страница</h3>
            <p>Яркая страница для отдельного товара, мероприятия, предложения или проекта.</p>
          </article>
        </div>
      </div>
    </section>

    <section id="prices">
      <div class="wrap">
        <div class="eyebrow">Понятная стоимость</div>
        <h2>Прайс-лист</h2>
        <p class="sub">Итоговая цена зависит от количества страниц, дизайна и необходимых функций. Точную стоимость согласуем до начала работы.</p>
        <div class="grid">
          <article class="card">
            <h3>Базовый</h3>
            <div class="price">3 000–7 000 ₽</div>
            <ul>
              <li>Одна страница</li>
              <li>Информация и контакты</li>
              <li>Адаптация под телефон</li>
              <li>Кнопки связи</li>
            </ul>
          </article>
          <article class="card">
            <h3>Стандарт</h3>
            <div class="price">7 000–15 000 ₽</div>
            <ul>
              <li>Несколько смысловых разделов</li>
              <li>Индивидуальное оформление</li>
              <li>Галерея или портфолио</li>
              <li>Форма или кнопка заявки</li>
            </ul>
          </article>
          <article class="card">
            <h3>Расширенный</h3>
            <div class="price">15 000–30 000 ₽</div>
            <ul>
              <li>Многостраничная структура</li>
              <li>Более сложный дизайн</li>
              <li>Дополнительные функции</li>
              <li>Подготовка к публикации</li>
            </ul>
          </article>
        </div>
        <p class="sub" style="font-size:13px;margin-top:18px">Домен, платный хостинг, обслуживание и дополнительные сервисы оплачиваются отдельно, если они понадобятся. Возможности и сроки обсуждаются заранее.</p>
      </div>
    </section>

    <section id="about">
      <div class="wrap about">
        <div>
          <div class="eyebrow">Знакомство</div>
          <h2>Меня зовут Семён Захаренко</h2>
          <p class="sub">Я занимаюсь созданием сайтов и помогаю превращать идеи в аккуратные веб-страницы. Для меня важно, чтобы сайт был не просто красивым, а понятным посетителю: человек должен быстро найти нужную информацию и связаться с вами.</p>
          <p class="sub">Работа начинается с обсуждения вашей задачи. Перед стартом согласуем структуру, внешний вид, стоимость и сроки — без неожиданных условий.</p>
        </div>
        <aside class="note">
          <strong>Мой подход к работе</strong>
          <p>✓ Внимание к деталям</p>
          <p>✓ Удобство на смартфонах</p>
          <p>✓ Понятная коммуникация</p>
          <p>✓ Согласование результата по этапам</p>
        </aside>
      </div>
    </section>

    <section>
      <div class="wrap">
        <div class="eyebrow">Простой процесс</div>
        <h2>Как проходит работа</h2>
        <div class="steps">
          <div class="step"><strong>1. Обсуждение</strong><p>Уточняем задачу, аудиторию и нужные разделы.</p></div>
          <div class="step"><strong>2. План и дизайн</strong><p>Согласуем структуру и внешний вид будущего сайта.</p></div>
          <div class="step"><strong>3. Разработка</strong><p>Собираю страницы и проверяю отображение на разных экранах.</p></div>
          <div class="step"><strong>4. Публикация</strong><p>Передаю готовый сайт и помогаю подготовить его к размещению.</p></div>
        </div>
      </div>
    </section>

    <section id="contacts">
      <div class="wrap">
        <div class="contact">
          <div class="eyebrow">Есть идея?</div>
          <h2>Давайте обсудим ваш сайт</h2>
          <p>Напишите мне в Telegram. Расскажите, чем занимаетесь и какой сайт вам нужен.</p>
          <a class="btn" href="https://t.me/tverskoyy228" target="_blank" rel="noopener noreferrer">Написать Семёну в Telegram</a>
          <p style="font-size:13px;margin-top:18px">Telegram: @tverskoyy228</p>
        </div>
      </div>
    </section>
  </main>

  <footer>
    <div class="wrap foot">
      <span>© <span id="year"></span> Семён Захаренко · Создание сайтов</span>
      <span>Красноярский край</span>
    </div>
  </footer>
  <script>
    document.getElementById('year').textContent = new Date().getFullYear();
  </script>
</body>
</html>
