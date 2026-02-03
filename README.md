<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Para el amor de mi vida</title>
    <style>
        body {
            font-family: 'Segoe UI', sans-serif;
            background-color: #ffdae9;
            color: #b03060;
            margin: 0;
            display: flex;
            flex-direction: column;
            align-items: center;
            min-height: 100vh;
            text-align: center;
            /* Aquí puedes poner una URL de una foto tuya en internet si quieres que sea el fondo fijo */
            background-image: url('https://www.transparenttextures.com/patterns/hearts.png'); 
        }

        nav {
            background-color: #ffb6c1;
            width: 100%;
            padding: 15px 0;
            position: sticky;
            top: 0;
            box-shadow: 0 4px 10px rgba(0,0,0,0.1);
            z-index: 1000;
        }

        .nav-buttons {
            display: flex;
            justify-content: center;
            gap: 10px;
            flex-wrap: wrap;
        }

        button {
            background-color: #ff69b4;
            color: white;
            border: none;
            padding: 10px 20px;
            border-radius: 20px;
            cursor: pointer;
            font-weight: bold;
            transition: 0.3s;
        }

        button:hover {
            background-color: #ff1493;
            transform: scale(1.1);
        }

        .content-container {
            margin: 50px 20px;
            padding: 30px;
            background: rgba(255, 255, 255, 0.8);
            border-radius: 30px;
            max-width: 500px;
            border: 3px dashed #ff69b4;
            backdrop-filter: blur(5px);
        }

        h1 { color: #ff1493; font-size: 2rem; }
        p { font-size: 1.3rem; line-height: 1.6; font-style: italic; }

        .heart {
            font-size: 50px;
            color: #ff1493;
            animation: beat 1s infinite;
        }

        @keyframes beat {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.2); }
        }

        .hidden { display: none; }

        /* Botón de descarga para ti */
        .download-btn {
            margin-top: 20px;
            font-size: 0.8rem;
            text-decoration: none;
            color: #ff69b4;
            border: 1px solid #ff69b4;
            padding: 5px 10px;
            border-radius: 10px;
        }
    </style>
</head>
<body>

    <nav>
        <div class="nav-buttons">
            <button onclick="showSection('inicio')">Eres todo para mí</button>
            <button onclick="showSection('cuanto')">Cuánto te amo</button>
            <button onclick="showSection('siempre')">Felices por siempre</button>
        </div>
    </nav>

    <div class="content-container">
        <div class="heart">❤</div>
        <h1>Para el amor de mi vida</h1>
        
        <div id="inicio" class="section">
            <p>"Nunca me dejas solo y se que siempre vas a estar conmigo y nunca te dejare solita a ti te amooooo amor"</p>
        </div>

        <div id="cuanto" class="section hidden">
            <p>"te amooooo infinitamente no hay un número o cantidad imaginable para decirte cuánto te amooooo te amooooooooo mi amor"</p>
        </div>

        <div id="siempre" class="section hidden">
            <p>"se que nosotros vamos a estar juntos por siempre y tendremos nuestra hermosa casita y amo saber que la carita tuya es la que voy a ver siempre que despierte"</p>
        </div>
        
        <p style="font-size: 1.1rem; margin-top: 20px; font-weight: bold;">Valentina, eres mi universo entero ❤️</p>
        
        <a href="#" id="downloadLink" class="download-btn">Descargar esta página</a>
    </div>

    <script>
        function showSection(sectionId) {
            const sections = document.querySelectorAll('.section');
            sections.forEach(sec => sec.classList.add('hidden'));
            const activeSection = document.getElementById(sectionId);
            activeSection.classList.remove('hidden');
        }

        // Script para que puedas descargar el archivo desde la propia web
        document.getElementById('downloadLink').onclick = function() {
            const htmlContent = document.documentElement.outerHTML;
            const blob = new Blob([htmlContent], { type: 'text/html' });
            const url = window.URL.createObjectURL(blob);
            this.href = url;
            this.download = 'Para_Valentina.html';
        };
    </script>

</body>
</html>
