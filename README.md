<!DOCTYPE html>
<html lang="pl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Wizytówka – Jan Kowalski</title>
    <style>
        /* Podstawowe style wizualne, aby wizytówka wyglądała estetycznie */
        body {
            font-family: Arial, sans-serif;
            background-color: #f4f4f9;
            color: #333;
            margin: 0;
            padding: 0;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
        }
        .business-card {
            background: #ffffff;
            width: 100%;
            max-width: 450px;
            padding: 30px;
            border-radius: 12px;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
            text-align: center;
            box-sizing: border-box;
        }
        header img {
            width: 120px;
            height: 120px;
            border-radius: 50%;
            object-fit: cover;
            margin-bottom: 15px;
            border: 3px solid #007bff;
        }
        h1 {
            margin: 10px 0 5px;
            font-size: 24px;
            color: #222;
        }
        .title {
            color: #666;
            font-size: 16px;
            margin-bottom: 20px;
        }
        section {
            margin-bottom: 20px;
            text-align: left;
        }
        section h2 {
            font-size: 16px;
            color: #007bff;
            border-bottom: 2px solid #eee;
            padding-bottom: 5px;
            margin-bottom: 10px;
        }
        p, ul {
            font-size: 14px;
            line-height: 1.5;
            color: #444;
            margin: 0;
        }
        ul {
            padding-left: 20px;
        }
        footer {
            margin-top: 25px;
            font-size: 13px;
        }
        footer a {
            color: #007bff;
            text-decoration: none;
            margin: 0 10px;
        }
        footer a:hover {
            text-decoration: underline;
        }
    </style>
</head>
<body>

    <!-- Główny kontener wizytówki -->
    <article class="business-card">
        
        <!-- Nagłówek wizytówki: zdjęcie i dane osobowe -->
        <header>
            <img src="https://via.placeholder.com/120" alt="Zdjęcie profilowe – Jan Kowalski">
            <h1>Jan Kowalski</h1>
            <p class="title">Web Developer & Designer</p>
        </header>

        <!-- Główna treść: informacje o sobie i umiejętności -->
        <main>
            <section>
                <h2>O mnie</h2>
                <p>Tworzę nowoczesne, responsywne strony internetowe i dbam o ich atrakcyjny wygląd oraz poprawną strukturę.</p>
            </section>

            <section>
                <h2>Umiejętności</h2>
                <ul>
                    <li>HTML5 & CSS3</li>
                    <li>JavaScript (Podstawy)</li>
                    <li>Responsywny Web Design (RWD)</li>
                </ul>
            </section>
        </main>

        <!-- Stopka: odnośniki społecznościowe / kontakt -->
        <footer>
            <a href="mailto:kontakt@example.com">E-mail</a>
            <a href="https://linkedin.com" target="_blank" rel="noopener">LinkedIn</a>
            <a href="https://github.com" target="_blank" rel="noopener">GitHub</a>
        </footer>

    </article>

</body>
</html>
