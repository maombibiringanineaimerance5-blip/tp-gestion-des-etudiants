!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<title>Accueil - Gestion des étudiants</title>

<style>
    body {
        margin: 0;
        font-family: Arial, sans-serif;
        background: linear-gradient(135deg, #4facfe, #e2e1e1db);
        color: rgba(236, 230, 231, 0.885);
    }

    header {
        background: rgba(0,0,0,0.2);
        padding: 15px;
        text-align: center;
        font-size: 24px;
        font-weight: bold;
    }

    .container {
        text-align: center;
        margin-top: 100px;
    }

    h1 {
        font-size: 40px;
    }

    p {
        font-size: 18px;
    }

    .buttons {
        margin-top: 40px;
    }

    a {
        display: inline-block;
        margin: 10px;
        padding: 15px 25px;
        text-decoration: none;
        color: white;
        background: #333;
        border-radius: 8px;
        font-size: 16px;
        transition: 0.3s;
    }

    a:hover {
        background: #555;
        transform: scale(1.05);
    }

    footer {
        position: fixed;
        bottom: 0;
        width: 100%;
        text-align: center;
        padding: 10px;
        background: rgba(0,0,0,0.2);
    }
</style>
</head>

<body>

<header>
    🎓 Gestion des Étudiants
</header>

<div class="container">
    <h1>Bienvenue</h1>
    <p>Application de gestion des étudiants simple et efficace</p>

    <div class="buttons">
        <a href="etudiants.html">📋 Gérer les étudiants</a>
        <a href="login.html">🔐 Se connecter</a>
        <a href="inscription.html">📝 S’inscrire</a>
    </div>
</div>

<footer>
    © 2026 - Projet étudiant
</footer>

</body>
</html>
