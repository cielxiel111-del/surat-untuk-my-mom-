<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Untuk Ibun si paling cerewet ♡</title>

<style>
@import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Playfair+Display:wght@500;600;700&display=swap');

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

html {
    scroll-behavior: smooth;
}

body {
    font-family: 'DM Sans', sans-serif;
    background: #f8f5ed;
    color: #315c59;
    overflow-x: hidden;
}

/* NAVIGASI */
nav {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 25px 9%;
    background: #f8f5ed;
}

nav h2 {
    font-family: 'Playfair Display', serif;
    font-size: 22px;
}

nav span {
    font-size: 12px;
    letter-spacing: 1px;
    color: #a17c5d;
}

/* HALAMAN PEMBUKA */
.hero {
    min-height: 85vh;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    text-align: center;
    padding: 50px 20px;

    background:
        radial-gradient(circle at 10% 20%, #d9e9df 0%, transparent 30%),
        linear-gradient(145deg, #f8f5ed, #e2f0e9, #c3e2dc);
}

.subjudul {
    letter-spacing: 4px;
    font-size: 11px;
    margin-bottom: 25px;
    color: #a17c5d;
}

.hero h1 {
    font-family: 'Playfair Display', serif;
    font-size: clamp(40px, 7vw, 75px);
    line-height: 1.2;
    color: #315c59;
}

.hero h1 span {
    color: #a17c5d;
    font-style: italic;
}

.deskripsi {
    max-width: 480px;
    line-height: 1.8;
    margin: 25px 0;
    color: #647c75;
}

button {
    background: #397f78;
    color: white;
    border: none;
    padding: 15px 30px;
    border-radius: 30px;
    font-size: 14px;
    cursor: pointer;
    transition: 0.3s;
}

button:hover {
    background: #285b56;
    transform: translateY(-3px);
}

.hiasan {
    font-size: 30px;
    margin-top: 50px;
}

/* SURAT */
.surat {
    padding: 100px 20px;
    display: none;
    justify-content: center;
    background: #e4eeea;
}

.surat.aktif {
    display: flex;
    animation: muncul 1s ease;
}

.kertas {
    max-width: 650px;
    width: 100%;
    background: #fffdf7;
    padding: 55px;
    border-radius: 8px;
    box-shadow: 0 15px 40px #315c5915;
    border: 1px solid #e5d9c6;
}

.label {
    color: #ae8967;
    font-size: 10px;
    letter-spacing: 3px;
    margin-bottom: 25px;
}

.kertas h2 {
    font-family: 'Playfair Display', serif;
    font-size: 38px;
    margin-bottom: 25px;
}

.kertas p {
    line-height: 2;
    margin-bottom: 18px;
    color: #66766d;
    font-size: 14px;
}

.kertas h3 {
    font-family: 'Playfair Display', serif;
    color: #397f78;
    font-size: 27px;
    margin: 30px 0 15px;
}

.kertas .penutup {
    color: #a17c5d;
    font-style: italic;
}

/* KEJUTAN */
.kejutan {
    text-align: center;
    padding: 100px 20px;
    background: #c8e1d9;
}

.kejutan h2 {
    font-family: 'Playfair Display', serif;
    font-size: 35px;
    margin-bottom: 15px;
}

.kejutan p {
    margin-bottom: 25px;
}

#pesanRahasia {
    margin: 30px auto 0;
    max-width: 450px;
    line-height: 1.8;
    color: #315c59;
    font-weight: 600;
}

/* FOOTER */
footer {
    background: #315c59;
    color: #fffdf7;
    text-align: center;
    padding: 30px;
    font-size: 12px;
    line-height: 2;
}

/* ANIMASI */
@keyframes muncul {
    from {
        opacity: 0;
        transform: translateY(25px);
    }

    to {
        opacity: 1;
        transform: translateY(0);
    }
}

/* RESPONSIVE HP */
@media (max-width: 600px) {
    nav {
        padding: 20px;
    }

    nav span {
        font-size: 10px;
    }

    .kertas {
        padding: 30px 24px;
    }

    .hero {
        min-height: 80vh;
    }
}
</style>
</head>

<body>

<!-- NAVIGASI -->
<nav>
    <h2>♡ Untuk Ibun</h2>
    <span>22 Desember 2026</span>
</nav>

<!-- PEMBUKA -->
<section class="hero">

    <p class="subjudul">
        SURAT MINI UNTUK IBUN - karna  sekarang aku tipis tipis bisa coding -
    </p>

    <h1>
        Untuk Ibu,<br>
        <span>yang luchu dan cerewet.</span>
    </h1>

    <p class="deskripsi">
        Ada banyak hal yang belum sempet aku ucapkan,
        jadi kali ini aku tulis lewat halaman kecil ini.
    </p>

    <button id="bukaSurat">
        Buka suratnya ♡
    </button>

    <div class="hiasan">
        🐚　🌴　☀️　🌊
    </div>

</section>

<!-- ISI SURAT -->
<section class="surat" id="surat">

    <div class="kertas">

        <p class="label">SURAT KECIL UNTUK IBUN</p>

        <h2>Hai, mbun 🤍</h2>

        <p>Selamat Hari Ibu!</p>

        <p>
            Makasih ya, Bun, udah selalu ada buat aku.
            Makasih udah sabar menghadapi segala tingkah
            anakmu yang kadang kiding kodong.
        </p>

        <p>
            Aku mungkin nggak selalu bilang sayang,
            kadang juga suka jawab "iya" tapi ujung-ujungnya
            lupa disuruh ngapain. Sampe kadang ibu suka kesel sendiri.
            Tapi percaya, aku sayang banget sama Ibun.
        </p>

        <p>
            Terima kasih karena selalu jadi tempat pulang,
            tempat cerita, tempat minta bantuan,
            sekaligus tempat paling ampuh kalau dompet
            lagi sekarat minta diisi. heiehieiehiei.
        </p>

        <p>
            Semoga mbun selalu sehat, bahagia,
            panjang umur, dan semua hal baik selalu
            datang menghampiri mbun.
        </p>

        <p>
            Maaf kalau aku masih sering bikin kesel.
            Aku masih belajar jadi anak yang lebih baik.
        </p>

        <h3>Love you, Bu! ♡</h3>

        <p class="penutup">
            Dari anakmu yang paling cantik, imyut, kece.
        </p>

    </div>

</section>

<!-- PESAN KEJUTAN -->
<section class="kejutan">

    <h2>Eh, satu lagi...</h2>

    <p>
        Ada pesan kecil dan penyemangat buat my mom ceriwis.
    </p>

    <button id="kejutan">
        Klik di sini ♡
    </button>

    <p id="pesanRahasia"></p>

</section>

<!-- FOOTER -->
<footer>
    Dibuat dengan lope lope akyu ke ibun. ♡
    <br>
    Selamat Hari Ibu!
</footer>

<!-- JAVASCRIPT -->
<script>

const tombolSurat = document.getElementById("bukaSurat");
const bagianSurat = document.getElementById("surat");

tombolSurat.addEventListener("click", function() {

    bagianSurat.classList.toggle("aktif");

    if (bagianSurat.classList.contains("aktif")) {

        tombolSurat.textContent = "Tutup surat ♡";

        bagianSurat.scrollIntoView({
            behavior: "smooth"
        });

    } else {

        tombolSurat.textContent = "Buka suratnya ♡";

    }

});

const tombolKejutan = document.getElementById("kejutan");
const pesanRahasia = document.getElementById("pesanRahasia");

tombolKejutan.addEventListener("click", function() {

    pesanRahasia.innerHTML =
        "Ternyata orang yang paling nyaris hilang dikota ini pukan penjahat atau pejabat, " +
        "Tapi orang tua yang rela menghapus dirinya sendiri agar anaknya tetap merasa utuh." +
        " <br><br> - kata kata roblok - 🤍 " +
        "<br><br> jangan lupa bahagia. " +
        " ♡";

    tombolKejutan.textContent = "Pesan sudah dibuka ♡";

});

</script>

</body>
</html>

