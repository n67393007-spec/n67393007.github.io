<!DOCTYPE html>
<style>
body { font-family: Arial, sans-serif; margin:0; padding:0; }
header {
background: #f8c8d8;
padding: 20px;
text-align: center;
}
header h1 { margin:0; font-size: 2.5rem; }
.hero {
display:flex;
flex-direction:column;
align-items:center;
padding:60px 20px;
background:#ffeef4;
}
.hero p { max-width:500px; text-align:center; font-size:1.1rem; }
.btn-primary {
margin-top:20px;
padding:12px 24px;
background:#e84393;
color:white;
border:none;
border-radius:8px;
font-size:1rem;
cursor:pointer;
}
.section {
padding:60px 20px;
text-align:center;
}
footer {
background:#f8c8d8;
text-align:center;
padding:20px;
font-size:0.9rem;
}
</style>
</head>
<body>
<header>
<h1>Beauty & Empowerment</h1>
</header>


<section class="hero">
<h2>Selamat Datang!</h2>
<p>
Kami hadir untuk membantu perempuan menjadi versi terbaik dirinya melalui kecantikan, kesehatan, dan kepercayaan diri.
</p>
<button class="btn-primary" onclick="ctaClicked()">Gabung Sekarang</button>
</section>


<section class="section" id="about">
<h3>Tentang Kami</h3>
<p>
Komunitas yang berfokus pada pengembangan perempuan melalui edukasi, produk berkualitas, dan dukungan positif.
</p>
</section>


<footer>
&copy; 2025 Empower Women. Hak Cipta Dilindungi.
</footer>


<script>
function ctaClicked() {
alert("Terima kasih telah bergabung! Kami akan menghubungi Anda segera.");
}
</script>
</body>
</html>
