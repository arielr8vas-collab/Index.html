<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Micropigmentación de Labios | Luxury Skin Art</title>

<style>
:root{
  --negro:#0a0a0f;
  --oscuro:#12121c;
  --fucsia:#ff4f9a;
  --dorado:#e6c27a;
  --blanco:#ffffff;
}

*{
  box-sizing:border-box;
}

body{
  margin:0;
  font-family:'Poppins', Arial, sans-serif;
  background:var(--negro);
  color:var(--blanco);
  line-height:1.6;
}

/* HERO */
.hero{
  min-height:100vh;
  background:
    radial-gradient(circle at top, rgba(255,79,154,0.15), transparent 60%),
    linear-gradient(160deg, #000000, #12121c);
  display:flex;
  align-items:center;
  justify-content:center;
  text-align:center;
  padding:40px 20px;
}

.hero h1{
  font-size:38px;
  color:var(--fucsia);
  margin-bottom:10px;
  letter-spacing:1px;
}

.hero h2{
  font-weight:300;
  font-size:18px;
  color:#dddddd;
  max-width:700px;
  margin:auto;
}

.hero .btn{
  display:inline-block;
  margin-top:30px;
  padding:16px 36px;
  background:linear-gradient(135deg, var(--fucsia), #ff2f82);
  color:white;
  text-decoration:none;
  border-radius:40px;
  font-weight:600;
  font-size:18px;
  box-shadow:0 12px 35px rgba(255,79,154,0.4);
  transition:transform .3s ease, box-shadow .3s ease;
}

.hero .btn:hover{
  transform:translateY(-3px);
  box-shadow:0 18px 45px rgba(255,79,154,0.6);
}

/* SECCIONES */
.section{
  max-width:1000px;
  margin:auto;
  padding:70px 20px;
}

.section-title{
  text-align:center;
  font-size:30px;
  color:var(--dorado);
  margin-bottom:40px;
}

/* CARDS */
.cards{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
  gap:25px;
}

.card{
  background:linear-gradient(160deg, #141422, #0f0f18);
  border-radius:22px;
  padding:25px;
  text-align:center;
  box-shadow:0 10px 25px rgba(0,0,0,.5);
  transition:transform .3s ease;
}

.card:hover{
  transform:translateY(-6px);
}

.card span{
  font-size:26px;
}

.card p{
  margin-top:12px;
  font-size:15px;
  color:#e0e0e0;
}

/* TEXTO LUJO */
.lux-text{
  text-align:center;
  max-width:850px;
  margin:auto;
  font-size:17px;
  color:#eaeaea;
}

/* FOOTER */
.footer{
  background:#050508;
  text-align:center;
  padding:35px 20px;
  font-size:14px;
  color:#bbbbbb;
}

.footer strong{
  color:var(--fucsia);
}
</style>
</head>

<body>

<!-- HERO -->
<section class="hero">
  <div>
    <h1>💄 Micropigmentación de Labios</h1>
    <h2>
      El arte de realzar tu belleza natural con color elegante, definición perfecta
      y un acabado sofisticado que se siente lujo desde el primer día ✨
    </h2>

    <a class="btn" 
       href="https://wa.me/59171481920?text=Hola%20%F0%9F%98%8A%20me%20interesa%20realizarme%20una%20micropigmentaci%C3%B3n%20de%20labios%20%F0%9F%92%8B.%0AMe%20podr%C3%ADas%20brindar%20informaci%C3%B3n%20sobre%20precios%2C%20el%20procedimiento%20y%20horarios%3F%20Gracias"
       target="_blank">
      📲 Agenda tu cita exclusiva
    </a>
  </div>
</section>

<!-- BENEFICIOS -->
<section class="section">
  <h3 class="section-title">Resultados que hablan por ti</h3>

  <div class="cards">
    <div class="card">
      <span>✨</span>
      <p>Realza el tono natural de tus labios</p>
    </div>
    <div class="card">
      <span>💋</span>
      <p>Define el contorno y aporta frescura</p>
    </div>
    <div class="card">
      <span>🎨</span>
      <p>Neutraliza tonos oscuros o apagados</p>
    </div>
    <div class="card">
      <span>🖤</span>
      <p>Elegancia permanente sin maquillaje</p>
    </div>
  </div>
</section>

<!-- TEXTO EMOCIONAL -->
<section class="section">
  <p class="lux-text">
    Trabajamos con técnicas seguras, pigmentos de alta calidad y una atención
    totalmente personalizada.<br><br>
    Porque cada rostro es único y merece un tratamiento a su altura.<br>
    <strong>Lujo, precisión y belleza consciente.</strong>
  </p>
</section>

<!-- FOOTER -->
<footer class="footer">
  📍 Cochabamba, Bolivia <br>
  Instagram: <strong>@mavii.skinart</strong>
<a href="https://www.instagram.com/mavii.skinart?igsh=bmE2M3gxOW9zZjNn"
   target="_blank"
   style="
     display:inline-block;
     margin-top:15px;
     padding:14px 34px;
     background:linear-gradient(135deg,#833ab4,#fd1d1d,#fcb045);
     color:white;
     text-decoration:none;
     border-radius:40px;
     font-weight:600;
     font-size:16px;
     box-shadow:0 10px 30px rgba(253,29,29,0.4);
   ">
   📸 Síguenos en Instagram
</a>  <br><br>
  💎 Descubrí lo hermoso que es sentirte bien con vos misma, desde el primer espejo del día.
</footer>

</body>
</html>
