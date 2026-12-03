<!DOCTYPE html>
<html lang="nl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>F1 Wereld</title>

<style>
    *{
        margin:0;
        padding:0;
        box-sizing:border-box;
        font-family: Arial, sans-serif;
    }

    body{
        background:#111;
        color:white;
    }

    header{
        background:#e10600;
        padding:20px;
        text-align:center;
    }

    header h1{
        font-size:3rem;
    }

    nav{
        background:#000;
        padding:15px;
        text-align:center;
    }

    nav a{
        color:white;
        text-decoration:none;
        margin:0 15px;
        font-weight:bold;
    }

    nav a:hover{
        color:#e10600;
    }

    .hero{
        text-align:center;
        padding:80px 20px;
        background:linear-gradient(to right, #000, #333);
    }

    .hero h2{
        font-size:2.5rem;
        margin-bottom:15px;
    }

    .hero p{
        font-size:1.2rem;
    }

    .container{
        width:90%;
        max-width:1200px;
        margin:auto;
        padding:40px 0;
    }

    .cards{
        display:grid;
        grid-template-columns:repeat(auto-fit, minmax(250px,1fr));
        gap:20px;
    }

    .card{
        background:#1c1c1c;
        padding:20px;
        border-radius:10px;
        transition:0.3s;
    }

    .card:hover{
        transform:translateY(-5px);
        border:1px solid #e10600;
    }

    footer{
        background:#000;
        text-align:center;
        padding:20px;
        margin-top:40px;
    }
</style>
</head>

<body>

<header>
    <h1>🏎️ F1 Wereld</h1>
    <p>Alles over Formule 1</p>
</header>

<nav>
    <a href="#">Home</a>
    <a href="#">Coureurs</a>
    <a href="#">Teams</a>
    <a href="#">Kalender</a>
    <a href="#">Nieuws</a>
</nav>

<section class="hero">
    <h2>Welkom op F1 Wereld</h2>
    <p>Het laatste Formule 1 nieuws, standen en race-informatie.</p>
</section>

<div class="container">

    <h2>Top Coureurs</h2>
    <br>

    <div class="cards">

        <div class="card">
            <h3>Max Verstappen</h3>
            <p>Meervoudig wereldkampioen en Red Bull Racing-coureur.</p>
        </div>

        <div class="card">
            <h3>Lando Norris</h3>
            <p>Britse McLaren-coureur bekend om zijn snelheid en talent.</p>
        </div>

        <div class="card">
            <h3>Charles Leclerc</h3>
            <p>Ferrari-coureur uit Monaco met meerdere Grand Prix-zeges.</p>
        </div>

    </div>

</div>

<div class="container">

    <h2>Laatste Nieuws</h2>
    <br>

    <div class="cards">

        <div class="card">
            <h3>Raceweekend</h3>
            <p>Volg hier de kwalificatie en race van het komende weekend.</p>
        </div>

        <div class="card">
            <h3>Constructeurskampioenschap</h3>
            <p>Bekijk de actuele stand van alle teams.</p>
        </div>

        <div class="card">
            <h3>Transfergeruchten</h3>
            <p>Blijf op de hoogte van coureurswissels en teamnieuws.</p>
        </div>

    </div>

</div>

<footer>
    <p>© 2026 F1 Wereld | Gemaakt door Thiago</p>
</footer>

</body>
</html>
