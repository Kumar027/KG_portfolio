<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>KG_Portfolio</title>
  <style>
    body {
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      margin: 0;
      padding: 0;
      background: #f9fafc;
      color: #333;
    }
    header {
      background: linear-gradient(90deg, #2c3e50, #34495e);
      color: #fff;
      padding: 40px 20px;
      text-align: center;
    }
    header h1 {
      margin: 0;
      font-size: 2.5em;
    }
    header p {
      font-size: 1.2em;
      margin-top: 10px;
    }
    nav {
      margin-top: 20px;
    }
    nav a {
      color: #fff;
      margin: 0 15px;
      text-decoration: none;
      font-weight: 500;
      transition: color 0.3s;
    }
    nav a:hover {
      color: #f39c12;
    }
    .container {
      display: grid;
      grid-template-columns: 1fr 3fr;
      gap: 30px;
      max-width: 1200px;
      margin: 30px auto;
      padding: 0 20px;
    }
    aside {
      background: #fff;
      padding: 20px;
      border-radius: 10px;
      box-shadow: 0 2px 8px rgba(0,0,0,0.1);
      position: sticky;
      top: 20px;
      height: fit-content;
    }
    aside h2 {
      color: #2c3e50;
      border-bottom: 2px solid #eee;
      padding-bottom: 10px;
      margin-bottom: 15px;
    }
    .skills-list {
      list-style: none;
      padding: 0;
    }
    .skills-list li {
      background: #f4f6f9;
      margin: 8px 0;
      padding: 10px;
      border-radius: 6px;
      font-size: 0.95em;
    }
    main section {
      margin-bottom: 40px;
    }
    main h2 {
      border-left: 5px solid #2c3e50;
      padding-left: 10px;
      color: #2c3e50;
      margin-bottom: 15px;
    }
    .project {
      background: #fff;
      padding: 20px;
      margin-bottom: 20px;
      border-radius: 10px;
      box-shadow: 0 2px 6px rgba(0,0,0,0.1);
      transition: transform 0.2s;
    }
    .project:hover {
      transform: translateY(-5px);
    }
    .project h3 {
      margin-top: 0;
      color: #34495e;
    }
    .project a {
      text-decoration: none;
      color: #2980b9;
      font-weight: bold;
    }
    .project a:hover {
      color: #f39c12;
    }
    footer {
      background: #2c3e50;
      color: #fff;
      text-align: center;
      padding: 20px 10px;
      margin-top: 40px;
    }
  </style>
</head>
<body>
  <header>
    <h1>KG_Portfolio</h1>
    <p>Turning data mysteries into business insights</p>
    <nav>
      <a href="#about">About</a>
      <a href="#skills">Skills</a>
      <a href="#projects">Projects</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <div class="container">
    <aside>
      <h2>Skills</h2>
      <ul class="skills-list">
        <li>📌 Advanced Excel</li>
        <li>📌 SQL</li>
        <li>📌 PostgreSQL</li>
        <li>📌 Python</li>
        <li>📌 Power BI</li>
      </ul>
    </aside>

    <main>
      <section id="about">
        <h2>About Me</h2>
        <p>In another life, I might have been solving real-world crimes. But in this one, I solve data crimes. Whether it’s hunting down the root cause of a business problem (causative analysis) or decoding the suspense hidden in categorical datasets, I love turning complex data puzzles into clear solutions.</p>
        <p>Some people chase mysteries in dark alleys — I chase them in spreadsheets and dashboards. Call me a Data Detective, because I spend my days solving the “who, what, where, and why” of your data puzzles, curious by nature, analytical by skill. I don’t just crunch numbers; I investigate patterns, uncover hidden insights, and turn data puzzles into clear business solutions.</p>
        <p>Sometimes I’m like Sherlock Holmes with SQL. Other times, a suspense-thriller writer turns rows and columns into plot twists and happy endings.</p>
        <h3>🔑 What I do best:</h3>
        <ul>
          <li>✔️ Investigate data anomalies like a crime scene - leaving no clue behind.</li>
          <li>✔️ Perform causative analysis to catch the culprit behind falling KPIs.</li>
          <li>✔️ Decode categorical chaos and uncover the story behind the stats.</li>
          <li>✔️ Translate data into decisions through dashboards, visualisations & insights.</li>
        </ul>
        <p>My toolkit? Python, SQL, Power BI, Excel — and a good cup of coffee ☕ to keep the detective work going.</p>
      </section>

      <section id="projects">
        <h2>Projects</h2>

        <div class="project">
          <h3>📊 Power BI – Call Centre Trends</h3>
          <p>Analyzed customer call center performance to identify peak call hours, resolution rates, and agent efficiency.</p>
          <p><a href="projects/call-centre/index.html">View Project</a></p>
        </div>

        <div class="project">
          <h3>📈 SQL – Customer Retention Analysis</h3>
          <p>Built SQL queries to study customer churn and retention patterns. Created dashboards to monitor KPIs.</p>
          <p><a href="projects/customer-retention/index.html">View Project</a></p>
        </div>

        <div class="project">
          <h3>📉 Excel – Financial Growth Strategy</h3>
          <p>Worked with Choice International Ltd. on financial literacy and business growth strategy using Excel.</p>
          <p><a href="projects/finance-strategy/index.html">View Project</a></p>
        </div>

      </section>

      <section id="contact">
        <h2>Contact</h2>
        <p>Email: <a href="mailto:your-email@example.com">your-email@example.com</a></p>
        <p>LinkedIn: <a href="https://linkedin.com/in/yourprofile" target="_blank">linkedin.com/in/yourprofile</a></p>
        <p>GitHub: <a href="https://github.com/yourusername" target="_blank">github.com/yourusername</a></p>
      </section>
    </main>
  </div>

  <footer>
    <p>© 2025 KG_Portfolio. All rights reserved.</p>
  </footer>
</body>
</html>
