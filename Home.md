<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Noticias y Sobre Nosotros</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 0;
            background-color: #F0F0F0;
        }
        header {
            background-color: #333;
            color: white;
            padding: 20px;
            text-align: center;
        }
        nav {
            display: flex;
            justify-content: center;
            background-color: #444;
            padding: 15px;
        }
        nav a {
            color: white;
            margin: 0 15px;
            text-decoration: none;
        }
        .hero {
            background-color: #5E5EAA;
            color: white;
            text-align: center;
            padding: 50px 20px;
        }
        .hero h1 {
            margin: 0 0 20px;
        }
        .btn {
            background-color: #FFCC00;
            padding: 10px 20px;
            border: none;
            cursor: pointer;
        }
        .content {
            display: flex;
            margin: 20px;
        }
        .about {
            flex: 1;
            background-color: white;
            padding: 20px;
            margin-right: 10px;
        }
        .news {
            flex: 1;
            background-color: white;
            padding: 20px;
            margin-left: 10px;
        }
        .news h2 {
            margin-top: 0;
        }
        .news-item {
            border-bottom: 1px solid #ccc;
            padding: 10px 0;
        }
        footer {
            background-color: #333;
            color: white;
            text-align: center;
            padding: 10px;
            position: relative;
            bottom: 0;
            width: 100%;
        }
    </style>
</head>
<body>

<header>
    <h1>Noticias y Tecnología</h1>
</header>

<nav>
    <a href="#">Inicio</a>
    <a href="#">Nacional</a>
    <a href="#">Ciencia y Tecnología</a>
    <a href="#">Contactos</a>
</nav>

<section class="hero">
    <h1>"El mundo cambia, nosotros te lo contamos"</h1>
    <button class="btn">Suscribirse</button>
    <button class="btn">Contáctenos</button>
</section>

<div class="content">
    <div class="about">
        <h2>Sobre nosotros</h2>
        <p>Informamos sobre la actualidad y situaciones que nos afectan, ofreciendo un análisis cercano y veraz sobre eventos mundiales y nacionales.</p>
        <button class="btn">Leer más</button>
    </div>

    <div class="news">
        <h2>Noticias Destacadas</h2>
        <div class="news-item">
            <strong>06/05/2023 - 21:24</strong> <br>
            La licencia de conducir tiene nuevo diseño y entran en vigencia las provisionalidades para adolescentes.
        </div>
        <div class="news-item">
            <strong>06/05/2023 - 20:11</strong> <br>
            El empadronamiento electoral masivo termina este miércoles 7 de mayo.
        </div>
    </div>
</div>

<footer>
    <p>&copy; 2025 Noticreo. Todos los derechos reservados.</p>
</footer>

</body>
</html>

