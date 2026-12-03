
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="Pixels Store - Juegos digitales">
  <title>Pixels Store</title>

  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      background: #100b19;
      color: white;
      font-family: Arial, sans-serif;
      min-height: 100vh;
    }

    header {
      background: #1b1029;
      padding: 22px 8%;
      display: flex;
      justify-content: space-between;
      align-items: center;
      border-bottom: 1px solid #46236b;
    }

    .logo {
      color: #bd80ff;
      font-size: 27px;
      font-weight: bold;
    }

    header a {
      color: white;
      text-decoration: none;
    }

    .hero {
      text-align: center;
      padding: 65px 20px 45px;
    }

    .hero h1 {
      font-size: 42px;
      margin-bottom: 15px;
    }

    .hero h1 span {
      color: #bd80ff;
    }

    .hero p {
      color: #bdb3ca;
      font-size: 17px;
    }

    .productos {
      max-width: 1100px;
      margin: auto;
      padding: 25px 20px 80px;
      display: flex;
      justify-content: center;
    }

    .producto {
      background: #21152f;
      border: 1px solid #533078;
      border-radius: 16px;
      overflow: hidden;
      width: 100%;
      max-width: 350px;
      transition: transform 0.2s;
    }

    .producto:hover {
      transform: translateY(-6px);
    }

    .producto img {
      width: 100%;
      height: 190px;
      object-fit: cover;
      display: block;
    }

    .contenido {
      padding: 22px;
    }

    .categoria {
      color: #bd80ff;
      font-size: 13px;
      margin-bottom: 10px;
    }

    .contenido h2 {
      font-size: 22px;
      margin-bottom: 12px;
    }

    .descripcion {
      color: #c4bacf;
      font-size: 14px;
      line-height: 1.6;
      min-height: 67px;
    }

    .precio {
      font-size: 29px;
      font-weight: bold;
      color: #bd80ff;
      margin: 22px 0;
    }

    .boton {
      display: block;
      width: 100%;
      padding: 14px;
      border: none;
      border-radius: 9px;
      background: #923ee6;
      color: white;
      font-size: 16px;
      font-weight: bold;
      text-align: center;
      text-decoration: none;
      cursor: pointer;
      transition: background 0.2s;
    }

    .boton:hover {
      background: #ad62ff;
    }

    .aviso {
      color: #a99bb7;
      font-size: 12px;
      line-height: 1.5;
      text-align: center;
      margin-top: 15px;
    }

    footer {
      background: #1b1029;
      border-top: 1px solid #46236b;
      text-align: center;
      padding: 30px 15px;
      color: #aaa0b7;
    }

    footer a {
      color: #bd80ff;
      text-decoration: none;
    }

    @media (max-width: 600px) {
      .hero h1 {
        font-size: 32px;
      }

      header {
        padding: 20px;
      }
    }
  </style>
</head>

<body>

  <header>
    <div class="logo">PIXELS STORE</div>
    <a href="mailto:buscarofertones@gmail.com">Contacto</a>
  </header>

  <section class="hero">
    <h1>Bienvenido a <span>Pixels Store</span></h1>
    <p>Tus juegos favoritos, en un solo lugar.</p>
  </section>

  <section class="productos">

    <article class="producto">

      <img
        src="https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/322330/header.jpg"
        alt="Don't Starve Together"
      >

      <div class="contenido">

        <div class="categoria">VIDEOJUEGOS</div>

        <h2>Don't Starve Together</h2>

        <p class="descripcion">
          Explorá un mundo extraño, conseguí recursos,
          construí y sobreviví junto a tus amigos.
        </p>

        <div class="precio">$1.500 ARS</div>

        <a
          class="boton"
          href="https://mail.google.com/mail/?view=cm&fs=1&to=buscarofertones%40gmail.com&su=Pedido%20-%20Dont%20Starve%20Together&body=Hola%2C%20quiero%20consultar%20por%20Don't%20Starve%20Together%20a%20%241.500."
          target="_blank"
          rel="noopener"
        >
          Pedir por Gmail
        </a>

        <p class="aviso">
          La compra y la entrega se coordinan por correo electrónico.
        </p>

      </div>
    </article>

  </section>

  <footer>
    <p>© 2026 Pixels Store - Todos los derechos reservados.</p>
    <p>Contacto: <a href="mailto:buscarofertones@gmail.com">
      buscarofertones@gmail.com
    </a></p>
  </footer>

</body>
</html>
