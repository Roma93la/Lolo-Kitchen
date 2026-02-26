<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Lolo Kitchen | Gastronomie Ivoirienne</title>
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@700;900&family=Montserrat:wght@300;400;700&display=swap" rel="stylesheet">
    <style>
        :root {
            --gold: #D4AF37;
            --dark: #1a1a1a;
            --white: #ffffff;
        }

        * { margin: 0; padding: 0; box-sizing: border-box; }
        html { scroll-behavior: smooth; }
        body { font-family: 'Montserrat', sans-serif; background: var(--white); color: var(--dark); }

        /* HEADER */
        header {
            padding: 15px 5%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            position: fixed;
            width: 100%;
            z-index: 1000;
            background: white;
            border-bottom: 2px solid var(--gold);
        }
        .logo { font-family: 'Playfair Display', serif; font-size: 1.6rem; font-weight: 900; color: var(--dark); text-decoration: none; }
        .logo span { color: var(--gold); }

        /* HERO */
        .hero {
            height: 70vh;
            background: linear-gradient(rgba(255,255,255,0.7), rgba(255,255,255,0.7)), url('https://images.unsplash.com/photo-1514362545857-3bc16c4c7d1b?auto=format&fit=crop&w=1500&q=80');
            background-size: cover; background-position: center;
            display: flex; flex-direction: column; justify-content: center; align-items: center; text-align: center; padding-top: 80px;
        }
        .hero h1 { font-family: 'Playfair Display', serif; font-size: 3.5rem; margin-bottom: 10px; }
        .hero p { color: var(--gold); font-weight: 700; letter-spacing: 3px; text-transform: uppercase; }

        /* MENU */
        .section { padding: 60px 5%; }
        .section-title { text-align: center; font-family: 'Playfair Display', serif; font-size: 2.5rem; margin-bottom: 50px; }
        .section-title::after { content: ''; display: block; width: 60px; height: 3px; background: var(--gold); margin: 10px auto; }

        .menu-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 30px; }
        .card { background: white; border-radius: 10px; overflow: hidden; box-shadow: 0 5px 15px rgba(0,0,0,0.1); transition: 0.3s; border: 1px solid #eee; }
        .card:hover { transform: translateY(-5px); border-color: var(--gold); }
        .card img { width: 100%; height: 220px; object-fit: cover; }
        .card-content { padding: 20px; }
        .card-title { font-family: 'Playfair Display', serif; font-size: 1.4rem; margin-bottom: 5px; }
        .card-price { color: var(--gold); font-weight: 700; font-size: 1.2rem; display: block; margin-bottom: 10px; }
        .card-desc { font-size: 0.9rem; color: #666; }

        /* FOOTER */
        footer { background: var(--dark); color: white; padding: 50px 5%; text-align: center; }
        .footer-num { color: var(--gold); font-size: 1.5rem; font-weight: 700; text-decoration: none; display: block; margin: 20px 0; }

        /* WHATSAPP */
        .wa-float {
            position: fixed; bottom: 25px; right: 25px; background: #25D366; color: white;
            padding: 15px 25px; border-radius: 50px; text-decoration: none; font-weight: 700;
            box-shadow: 0 5px 15px rgba(0,0,0,0.2); z-index: 1000; display: flex; align-items: center; gap: 10px;
        }

        @media (max-width: 768px) { .hero h1 { font-size: 2.5rem; } nav { display: none; } }
    </style>
</head>
<body>

<header>
    <a href="#" class="logo">LOLO <span>KITCHEN</span></a>
    <nav>
        <a href="#menu" style="text-decoration:none; color:black; font-weight:600;">LE MENU</a>
        <a href="tel:+2250704511145" style="margin-left:20px; text-decoration:none; color:var(--gold); font-weight:700;">+225 07 04 51 11 45</a>
    </nav>
</header>

<section class="hero">
    <h1>L'Authenticité Ivoirienne</h1>
    <p>Cuisiné avec passion par des mains expertes</p>
</section>

<section class="section" id="menu">
    <h2 class="section-title">Nos Spécialités</h2>
    <div class="menu-grid">
        
        <div class="card">
            <img src="https://www.panierivoire.com/wp-content/uploads/2021/05/garba-thon-attiéké.jpg" onerror="this.src='https://via.placeholder.com/400x300?text=Garba+de+Luxe'" alt="Garba">
            <div class="card-content">
                <span class="card-price">5 000 CFA</span>
                <h3 class="card-title">Garba de Luxe</h3>
                <p class="card-desc">Attiéké de qualité, thon frais braisé, oignons, tomates et piments frais du marché.</p>
            </div>
        </div>

        <div class="card">
            <img src="https://static.fondation-louis-bonduelle.org/wp-content/uploads/2016/10/kedjenou-de-poulet.jpg" onerror="this.src='https://via.placeholder.com/400x300?text=Kedjenou+ivoirien'" alt="Kedjenou">
            <div class="card-content">
                <span class="card-price">8 000 CFA</span>
                <h3 class="card-title">Kedjenou de Poulet</h3>
                <p class="card-desc">Poulet fermier mijoté à l'étouffée dans sa jarre avec légumes frais. Servi avec attiéké.</p>
            </div>
        </div>

        <div class="card">
            <img src="https://img.cuisineaz.com/1280x720/2018/02/10/i135439-alloco.jpeg" onerror="this.src='https://via.placeholder.com/400x300?text=Alloco+Poisson'" alt="Alloco">
            <div class="card-content">
                <span class="card-price">4 500 CFA</span>
                <h3 class="card-title">Alloco Royal</h3>
                <p class="card-desc">Bananes plantains frites bien mûres, servies avec poisson frit et sa sauce tomate piquante.</p>
            </div>
        </div>

        <div class="card">
            <img src="https://www.koumous.com/wp-content/uploads/2020/07/sauce-graine-ivoirienne.jpg" onerror="this.src='https://via.placeholder.com/400x300?text=Sauce+Graine'" alt="Sauce Graine">
            <div class="card-content">
                <span class="card-price">6 500 CFA</span>
                <h3 class="card-title">Sauce Graine / Riz</h3>
                <p class="card-desc">Onctueuse sauce à base de noix de palme, viande de bœuf ou poisson fumé.</p>
            </div>
        </div>

    </div>
</section>

<footer>
    <div class="logo" style="color:var(--gold); margin-bottom: 10px;">LOLO KITCHEN</div>
    <p>Abidjan, Côte d'Ivoire</p>
    <p>Commandez maintenant via WhatsApp ou Téléphone :</p>
    <a href="tel:+2250704511145" class="footer-num">+225 07 04 51 11 45</a>
    <p style="font-size: 0.8rem; opacity: 0.6;">&copy; 2024 Lolo Kitchen - Authenticité & Passion</p>
</footer>

<a href="https://wa.me/2250704511145" class="wa-float" target="_blank">
    <span>Commander sur WhatsApp</span>
</a>

</body>
</html>
