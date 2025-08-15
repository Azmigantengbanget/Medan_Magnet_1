<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kuis Pengetahuan Umum Dasar</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            background-color: #f0f0f0;
            margin: 0;
            padding: 20px;
            box-sizing: border-box;
        }

        .quiz-container {
            background-color: white;
            padding: 30px;
            border-radius: 10px;
            box-shadow: 0 0 15px rgba(0, 0, 0, 0.2);
            width: 100%;
            max-width: 600px;
            text-align: center;
        }

        h1 {
            color: #333;
            margin-bottom: 10px;
        }

        #completion-message {
            color: #28a745;
            font-size: 1.2em;
            font-weight: bold;
            margin-top: 5px;
            margin-bottom: 20px;
        }

        .question-counter-text {
            font-size: 0.9em;
            color: #666;
            margin-bottom: 20px;
        }

        #question-container {
            margin-bottom: 20px;
        }

        #question {
            font-size: 1.5em;
            font-weight: bold;
            margin-bottom: 25px;
            color: #444;
        }

        .btn-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 10px;
            margin-bottom: 20px;
        }

        .btn {
            background-color: #007bff;
            color: white;
            border: none;
            padding: 12px 15px;
            border-radius: 5px;
            cursor: pointer;
            font-size: 1em;
            transition: background-color 0.2s ease, box-shadow 0.2s ease;
            word-wrap: break-word;
            min-height: 50px;
            display: flex;
            align-items: center;
            justify-content: center;
            outline: none;
            font-weight: bold;
        }

        .btn:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q) { background-color: #007bff; }
        .btn:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):focus {
            background-color: #007bff;
            box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.5);
        }
        .btn:not([disabled]):not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):hover {}
        .btn:not([disabled]):not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):focus:hover {
            background-color: #007bff;
            box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.5);
        }

        .btn.correct { background-color: #28a745 !important; box-shadow: none; }
        .btn.correct:hover { background-color: #218838 !important; }
        .btn.correct:focus {
            background-color: #28a745 !important;
            box-shadow: 0 0 0 3px rgba(40, 167, 69, 0.6) !important;
        }

        .btn.wrong { background-color: #dc3545 !important; box-shadow: none; }
        .btn.wrong:hover { background-color: #c82333 !important; }
        .btn.wrong:focus {
            background-color: #dc3545 !important;
            box-shadow: 0 0 0 3px rgba(220, 53, 69, 0.6) !important;
        }

        .btn:disabled {
            cursor: not-allowed;
            opacity: 0.65;
        }
        /* Adjusted to not conflict with new button's disabled state if it's not a skip-btn or answer btn */
        .btn:disabled:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q) {
            background-color: #6c757d !important;
            color: #ccc !important;
        }


        .controls {
            display: flex;
            justify-content: center;
            gap: 10px;
        }

        #skip-navigation-controls {
            justify-content: space-between; /* Adjusted to space-around or similar if needed for 3 buttons */
            margin-top: 40px;
            margin-bottom: 10px;
        }

        .skip-btn { /* This style is for prev-50 and next-50 */
            background-color: #28a745; /* Green */
            color: white;
            padding: 8px 12px;
            font-size: 0.9em;
            min-width: 80px; /* Ensures same width for all skip-type buttons */
        }
        .skip-btn:hover {
            background-color: #218838; /* Darker Green */
            color: white;
        }
        .skip-btn:disabled { /* Default disabled for green skip buttons */
            background-color: #a3d8b0 !important;
            color: #e9f5ec !important;
            /* cursor: not-allowed; is inherited from .btn:disabled */
            /* opacity: 0.65; is inherited from .btn:disabled */
        }

        /* New button style for "Previous Question" */
        .btn-prev-q {
            background-color: #5F9EA0; /* CadetBlue - "biru terang" */
            color: white; /* Text color */
            padding: 8px 12px; /* Same padding as skip-btn */
            font-size: 0.9em; /* Same font size as skip-btn */
            min-width: 80px; /* Same min-width as skip-btn */
        }
        .btn-prev-q:hover:not([disabled]) {
            background-color: #4682B4; /* SteelBlue - darker for hover */
            color: white;
        }
        .btn-prev-q:disabled {
            background-color: #B0C4DE !important; /* LightSteelBlue - for disabled state */
            color: #666666 !important; /* Darker text for readability on light blue */
            /* opacity will be applied by .btn:disabled */
        }


        .hide { display: none !important; }
    </style>
</head>
<body>
    <div class="quiz-container">
        <h1>Pengetahuan Umum Dasar</h1>
        <p id="completion-message" class="hide">Selamat Kuis Sudah Selesai 🎉</p>
        <div id="initial-controls" class="controls">
            <button id="start-btn" class="btn">Mulai</button>
            <button id="continue-btn" class="btn hide">Lanjutkan</button>
        </div>
        <div id="question-counter" class="question-counter-text hide">0/0</div>
        <div id="question-container" class="hide">
            <div id="question">Kata Bahasa Inggris</div>
            <div id="answer-buttons" class="btn-grid">
            </div>
            <div id="skip-navigation-controls" class="controls hide">
                <button id="prev-50-btn" class="btn skip-btn">&laquo; 50</button>
                <button id="prev-question-btn" class="btn btn-prev-q">&lt;</button> <button id="next-50-btn" class="btn skip-btn">50 &raquo;</button>
            </div>
        </div>
    </div>

    <script>
        const startButton = document.getElementById('start-btn');
        const continueButton = document.getElementById('continue-btn');
        const initialControls = document.getElementById('initial-controls');
        const completionMessageElement = document.getElementById('completion-message');
        const questionContainerElement = document.getElementById('question-container');
        const questionElement = document.getElementById('question');
        const answerButtonsElement = document.getElementById('answer-buttons');
        const questionCounterElement = document.getElementById('question-counter');

        const skipNavigationControls = document.getElementById('skip-navigation-controls');
        const prev50Button = document.getElementById('prev-50-btn');
        const prevQuestionButton = document.getElementById('prev-question-btn'); // Referensi untuk tombol baru
        const next50Button = document.getElementById('next-50-btn');
        const JUMP_AMOUNT = 50;

        let orderedQuestions, currentQuestionIndex;
        let score = 0;
        let questionTimeout;

        // Daftar kata mentah dari PDF (Inggris: Indonesia) - Total 1580 kata
        const rawVocabularyList = [



  { "en": "Apa itu medan elektromagnetik?", "id": "Medan listrik dan magnet yang berinteraksi." },
  { "en": "Apa itu muatan listrik?", "id": "Sifat dasar partikel subatomik." },
  { "en": "Apa satuan dari muatan listrik?", "id": "Coulomb (C) adalah satuan muatan." },
  { "en": "Apa itu muatan titik (point charge)?", "id": "Muatan listrik dalam satu titik." },
  { "en": "Sebutkan dua jenis muatan listrik?", "id": "Muatan positif dan muatan negatif." },
  { "en": "Apa itu Hukum Coulomb?", "id": "Menjelaskan gaya antara dua muatan." },
  { "en": "Bagaimana interaksi muatan sejenis?", "id": "Muatan sejenis akan saling tolak-menolak." },
  { "en": "Bagaimana interaksi muatan tak sejenis?", "id": "Muatan tak sejenis saling tarik-menarik." },
  { "en": "Gaya Coulomb sebanding dengan apa?", "id": "Perkalian kedua muatan." },
  { "en": "Gaya Coulomb berbanding terbalik dengan apa?", "id": "Kuadrat jarak antara kedua muatan." },
  { "en": "Apa itu medan listrik (E)?", "id": "Gaya listrik per satuan muatan." },
  { "en": "Apa satuan dari medan listrik?", "id": "Newton per Coulomb (N/C) atau Volt/meter." },
  { "en": "Arah medan listrik dari muatan positif?", "id": "Menjauhi atau keluar dari muatan." },
  { "en": "Arah medan listrik dari muatan negatif?", "id": "Menuju atau masuk ke muatan." },
  { "en": "Apa itu garis-garis medan listrik?", "id": "Garis imajiner menunjukkan arah medan." },
  { "en": "Bagaimana kerapatan garis medan menunjukkan kekuatan?", "id": "Makin rapat garisnya, makin kuat medannya." },
  { "en": "Apakah garis medan listrik bisa berpotongan?", "id": "Tidak, garis medan tidak pernah berpotongan." },
  { "en": "Apa itu permitivitas (ε)?", "id": "Kemampuan bahan membentuk medan listrik." },
  { "en": "Apa itu permitivitas vakum (ε₀)?", "id": "Permitivitas dalam ruang hampa." },
  { "en": "Apa itu permitivitas relatif (εr)?", "id": "Rasio permitivitas bahan terhadap vakum." },
  { "en": "Nilai εr untuk vakum berapa?", "id": "Nilai permitivitas relatifnya adalah 1." },
  { "en": "Apa itu fluks listrik (Ψ)?", "id": "Jumlah garis medan listrik yang menembus permukaan." },
  { "en": "Apa satuan dari fluks listrik?", "id": "Satuannya sama dengan muatan, Coulomb (C)." },
  { "en": "Apa itu rapat fluks listrik (D)?", "id": "Fluks listrik per satuan luas." },
  { "en": "Apa satuan rapat fluks listrik?", "id": "Coulomb per meter persegi (C/m²)." },
  { "en": "Apa hubungan antara D dan E?", "id": "D sama dengan permitivitas dikali E." },
  { "en": "Apa itu Hukum Gauss?", "id": "Menghubungkan fluks listrik dengan muatan terlingkup." },
  { "en": "Bunyi Hukum Gauss?", "id": "Fluks total sama dengan muatan terlingkup." },
  { "en": "Apa itu permukaan Gauss?", "id": "Permukaan imajiner tertutup untuk Hukum Gauss." },
  { "en": "Kapan Hukum Gauss sangat berguna?", "id": "Untuk distribusi muatan yang sangat simetris." },
  { "en": "Apa itu potensial listrik (V)?", "id": "Energi potensial listrik per satuan muatan." },
  { "en": "Apa satuan potensial listrik?", "id": "Volt (V) adalah satuan potensial." },
  { "en": "Apa itu beda potensial?", "id": "Perbedaan potensial antara dua titik." },
  { "en": "Nama lain beda potensial?", "id": "Disebut juga tegangan (voltage)." },
  { "en": "Hubungan medan listrik (E) dan potensial (V)?", "id": "Medan listrik adalah gradien dari potensial." },
  { "en": "Rumus E dari V?", "id": "E sama dengan negatif gradien V." },
  { "en": "Apa itu permukaan ekuipotensial?", "id": "Permukaan di mana potensialnya bernilai sama." },
  { "en": "Bagaimana arah medan listrik terhadap ekuipotensial?", "id": "Selalu tegak lurus permukaan ekuipotensial." },
  { "en": "Berapa kerja untuk memindah muatan di ekuipotensial?", "id": "Kerja yang dibutuhkan adalah nol." },
  { "en": "Apa itu gradien?", "id": "Operator vektor yang menunjukkan laju perubahan." },
  { "en": "Apa itu dipol listrik?", "id": "Dua muatan berlawanan yang terpisah jarak." },
  { "en": "Apa itu momen dipol listrik?", "id": "Ukuran kekuatan dan orientasi dipol." },
  { "en": "Apa itu konduktor?", "id": "Bahan yang mudah menghantarkan muatan listrik." },
  { "en": "Bagaimana medan listrik di dalam konduktor statis?", "id": "Medan listrik di dalamnya adalah nol." },
  { "en": "Di mana muatan berada pada konduktor?", "id": "Muatan berada di permukaan konduktor." },
  { "en": "Apa itu isolator?", "id": "Bahan yang sulit menghantarkan muatan." },
  { "en": "Nama lain dari isolator?", "id": "Disebut juga bahan dielektrik." },
  { "en": "Apa itu polarisasi dielektrik?", "id": "Pergeseran muatan dalam bahan dielektrik." },
  { "en": "Apa yang terjadi jika dielektrik diberi medan?", "id": "Terbentuk dipol-dipol listrik kecil." },
  { "en": "Apa itu kekuatan dielektrik?", "id": "Medan listrik maksimum sebelum bahan rusak." },
  { "en": "Apa itu 'breakdown' dielektrik?", "id": "Saat isolator gagal dan menjadi konduktif." },
  { "en": "Apa itu kapasitor?", "id": "Komponen yang dapat menyimpan energi listrik." },
  { "en": "Bagaimana kapasitor menyimpan energi?", "id": "Dalam bentuk medan listrik." },
  { "en": "Apa itu kapasitansi (C)?", "id": "Kemampuan menyimpan muatan per satuan tegangan." },
  { "en": "Apa satuan dari kapasitansi?", "id": "Farad (F) adalah satuan kapasitansi." },
  { "en": "Rumus dasar kapasitansi?", "id": "C sama dengan Q dibagi V." },
  { "en": "Apa itu kapasitor pelat sejajar?", "id": "Dua pelat konduktor dipisahkan dielektrik." },
  { "en": "Kapasitansi pelat sejajar sebanding dengan apa?", "id": "Sebanding dengan luas area pelat." },
  { "en": "Kapasitansi pelat sejajar berbanding terbalik apa?", "id": "Berbanding terbalik dengan jarak antar pelat." },
  { "en": "Bagaimana dielektrik mempengaruhi kapasitansi?", "id": "Meningkatkan nilai kapasitansi." },
  { "en": "Rumus energi yang tersimpan di kapasitor?", "id": "Setengah C dikali V kuadrat." },
  { "en": "Apa itu divergensi?", "id": "Ukuran sumber atau 'sink' dari medan vektor." },
  { "en": "Apa bentuk titik Hukum Gauss?", "id": "Divergensi D sama dengan rapat muatan." },
  { "en": "Apa itu Teorema Divergensi?", "id": "Menghubungkan integral permukaan dengan volume." },
  { "en": "Apa itu 'curl'?", "id": "Ukuran sirkulasi atau rotasi medan vektor." },
  { "en": "Berapa 'curl' dari medan elektrostatis?", "id": "Curl dari medan E adalah nol." },
  { "en": "Medan yang 'curl'-nya nol disebut apa?", "id": "Disebut medan konservatif." },
  { "en": "Apa itu Teorema Stokes?", "id": "Menghubungkan integral garis dengan permukaan." },
  { "en": "Apa itu Persamaan Laplace?", "id": "Del kuadrat V sama dengan nol." },
  { "en": "Kapan Persamaan Laplace digunakan?", "id": "Di daerah yang tidak ada muatan." },
  { "en": "Apa itu Persamaan Poisson?", "id": "Del kuadrat V sama dengan -rho/epsilon." },
  { "en": "Kapan Persamaan Poisson digunakan?", "id": "Di daerah yang terdapat distribusi muatan." },
  { "en": "Apa itu Teorema Keunikan (Uniqueness Theorem)?", "id": "Solusi Laplace/Poisson unik dengan syarat batas." },
  { "en": "Apa itu 'metode bayangan' (method of images)?", "id": "Metode untuk menyelesaikan masalah elektrostatik." },
  { "en": "Apa itu 'syarat batas' (boundary conditions)?", "id": "Kondisi medan di perbatasan dua medium." },
  { "en": "Bagaimana komponen tangensial E di perbatasan?", "id": "Komponen tangensial E bersifat kontinu." },
  { "en": "Bagaimana komponen normal D di perbatasan?", "id": "Komponen normal D tidak kontinu." },
  { "en": "Apa itu rapat muatan garis (ρL)?", "id": "Muatan per satuan panjang (C/m)." },
  { "en": "Apa itu rapat muatan permukaan (ρS)?", "id": "Muatan per satuan luas (C/m²)." },
  { "en": "Apa itu rapat muatan volume (ρV)?", "id": "Muatan per satuan volume (C/m³)." },
  { "en": "Medan listrik dari muatan garis tak hingga?", "id": "Berbanding terbalik dengan jarak radial." },
  { "en": "Medan listrik dari muatan bidang tak hingga?", "id": "Medannya konstan, tidak bergantung jarak." },
  { "en": "Apa itu superposisi dalam elektrostatik?", "id": "Medan total adalah jumlah vektor medan." },
  { "en": "Apa itu elektron?", "id": "Partikel subatomik dengan muatan negatif." },
  { "en": "Apa itu proton?", "id": "Partikel subatomik dengan muatan positif." },
  { "en": "Apa itu neutron?", "id": "Partikel subatomik tanpa muatan (netral)." },
  { "en": "Apa itu atom netral?", "id": "Jumlah proton sama dengan jumlah elektron." },
  { "en": "Apa itu ion?", "id": "Atom yang kekurangan atau kelebihan elektron." },
  { "en": "Apa itu ion positif (kation)?", "id": "Atom yang kehilangan elektron." },
  { "en": "Apa itu ion negatif (anion)?", "id": "Atom yang mendapatkan elektron." },
  { "en": "Apa itu 'faraday cage' (sangkar Faraday)?", "id": "Selungkup konduktif yang memblokir medan listrik." },
  { "en": "Bagaimana cara kerja sangkar Faraday?", "id": "Menginduksi muatan untuk membatalkan medan eksternal." },
  { "en": "Apa itu elektroskop?", "id": "Alat untuk mendeteksi adanya muatan listrik." },
  { "en": "Apa itu konduksi?", "id": "Transfer muatan melalui kontak langsung." },
  { "en": "Apa itu induksi?", "id": "Pemisahan muatan akibat medan listrik eksternal." },
  { "en": "Apa itu 'grounding' atau pentanahan?", "id": "Menghubungkan objek ke bumi." },
  { "en": "Apa fungsi 'grounding'?", "id": "Menetralkan muatan berlebih dengan aman." },
  { "en": "Apa itu petir?", "id": "Pelepasan muatan listrik masif di atmosfer." },
  { "en": "Apa itu penangkal petir?", "id": "Menyediakan jalur aman bagi petir ke tanah." },
  { "en": "Apa itu arus listrik (I)?", "id": "Aliran muatan listrik per satuan waktu." },
  { "en": "Apa satuan dari arus listrik?", "id": "Ampere (A) adalah satuan arus." },
  { "en": "Apa itu rapat arus (J)?", "id": "Arus listrik per satuan luas penampang." },
  { "en": "Apa satuan rapat arus?", "id": "Ampere per meter persegi (A/m²)." },
  { "en": "Apa itu hukum kekekalan muatan?", "id": "Muatan tidak dapat diciptakan atau dimusnahkan." },
  { "en": "Apa bentuk titik hukum kekekalan muatan?", "id": "Divergensi J sama dengan -turunan rho_v." },
  { "en": "Apa itu arus konveksi?", "id": "Aliran muatan di ruang hampa/isolator." },
  { "en": "Apa itu arus konduksi?", "id": "Aliran muatan di dalam bahan konduktor." },
  { "en": "Apa hubungan J dan E di konduktor?", "id": "J sama dengan konduktivitas dikali E." },
  { "en": "Persamaan J = σE disebut apa?", "id": "Bentuk titik dari Hukum Ohm." },
  { "en": "Apa itu konduktivitas (σ)?", "id": "Kemampuan bahan menghantarkan arus listrik." },
  { "en": "Apa satuan dari konduktivitas?", "id": "Siemens per meter (S/m)." },
  { "en": "Apa itu resistivitas (ρ)?", "id": "Kemampuan bahan menahan arus listrik." },
  { "en": "Apa hubungan konduktivitas dan resistivitas?", "id": "Konduktivitas adalah kebalikan dari resistivitas." },
  { "en": "Apa itu relaksasi muatan?", "id": "Proses muatan di konduktor menuju permukaan." },
  { "en": "Apa itu waktu relaksasi?", "id": "Waktu yang dibutuhkan muatan untuk meluruh." },
  { "en": "Apa itu medan magnetostatik?", "id": "Medan magnet yang tidak berubah terhadap waktu." },
  { "en": "Apa yang menghasilkan medan magnetostatik?", "id": "Arus listrik DC atau magnet permanen." },
  { "en": "Apa itu Hukum Biot-Savart?", "id": "Menghitung medan magnet dari elemen arus." },
  { "en": "Apa itu Hukum Sirkuit Ampere?", "id": "Menghubungkan medan magnet dengan arus terlingkup." },
  { "en": "Bunyi Hukum Ampere?", "id": "Integral garis H sama dengan arus terlingkup." },
  { "en": "Apa itu intensitas medan magnet (H)?", "id": "Ukuran kekuatan medan magnet dari sumber." },
  { "en": "Apa satuan dari intensitas medan magnet?", "id": "Ampere per meter (A/m)." },
  { "en": "Apa itu rapat fluks magnet (B)?", "id": "Ukuran kerapatan garis fluks magnet." },
  { "en": "Apa satuan rapat fluks magnet?", "id": "Tesla (T) atau Weber/m²." },
  { "en": "Hubungan antara B dan H?", "id": "B sama dengan permeabilitas dikali H." },
  { "en": "Apa itu permeabilitas (μ)?", "id": "Kemampuan bahan mendukung pembentukan medan magnet." },
  { "en": "Apa itu permeabilitas vakum (μ₀)?", "id": "Permeabilitas dalam ruang hampa." },
  { "en": "Apa itu permeabilitas relatif (μr)?", "id": "Rasio permeabilitas bahan terhadap vakum." },
  { "en": "Apa itu fluks magnetik (Φ)?", "id": "Jumlah garis medan magnet yang menembus permukaan." },
  { "en": "Apa satuan dari fluks magnetik?", "id": "Weber (Wb) adalah satuan fluks." },
  { "en": "Apa bentuk titik Hukum Ampere?", "id": "Curl H sama dengan rapat arus J." },
  { "en": "Berapa divergensi dari medan B?", "id": "Divergensi B selalu sama dengan nol." },
  { "en": "Apa arti fisis divergensi B = 0?", "id": "Tidak ada sumber magnet tunggal (monopole)." },
  { "en": "Medan yang divergensinya nol disebut apa?", "id": "Disebut medan solenoidal." },
  { "en": "Apa itu Teorema Stokes?", "id": "Menghubungkan integral garis dengan integral permukaan." },
  { "en": "Apa itu potensial skalar magnetik?", "id": "Analogi potensial listrik untuk medan magnet." },
  { "en": "Kapan potensial skalar magnetik bisa digunakan?", "id": "Hanya di daerah di mana J = 0." },
  { "en": "Apa itu potensial vektor magnetik (A)?", "id": "Potensial vektor di mana B = curl A." },
  { "en": "Apa itu gaya Lorentz?", "id": "Gaya total pada muatan bergerak." },
  { "en": "Gaya Lorentz terdiri dari gaya apa saja?", "id": "Gaya listrik (qE) dan gaya magnet (qvB)." },
  { "en": "Arah gaya magnet pada muatan?", "id": "Tegak lurus terhadap kecepatan dan medan B." },
  { "en": "Aturan apa yang digunakan untuk arah gaya magnet?", "id": "Aturan tangan kanan." },
  { "en": "Apakah gaya magnet melakukan kerja?", "id": "Tidak, karena selalu tegak lurus gerakan." },
  { "en": "Apa itu gaya pada elemen arus?", "id": "dF sama dengan I dL silang B." },
  { "en": "Apa itu gaya antara dua kawat sejajar?", "id": "Saling tarik jika arus searah, tolak jika berlawanan." },
  { "en": "Apa itu torsi magnetik?", "id": "Gaya putar pada loop arus." },
  { "en": "Apa itu momen dipol magnetik (m)?", "id": "Ukuran kekuatan dan orientasi loop arus." },
  { "en": "Rumus torsi dari momen dipol?", "id": "Torsi sama dengan m silang B." },
  { "en": "Apa itu bahan diamagnetik?", "id": "Bahan yang sedikit menolak medan magnet." },
  { "en": "Nilai μr untuk bahan diamagnetik?", "id": "Sedikit lebih kecil dari 1." },
  { "en": "Contoh bahan diamagnetik?", "id": "Tembaga, perak, air." },
  { "en": "Apa itu bahan paramagnetik?", "id": "Bahan yang sedikit tertarik medan magnet." },
  { "en": "Nilai μr untuk bahan paramagnetik?", "id": "Sedikit lebih besar dari 1." },
  { "en": "Contoh bahan paramagnetik?", "id": "Aluminium, platina, udara." },
  { "en": "Apa itu bahan feromagnetik?", "id": "Bahan yang sangat kuat tertarik medan magnet." },
  { "en": "Nilai μr untuk bahan feromagnetik?", "id": "Sangat besar (ratusan hingga ribuan)." },
  { "en": "Contoh bahan feromagnetik?", "id": "Besi, nikel, kobalt." },
  { "en": "Apa itu domain magnetik?", "id": "Daerah kecil di mana momen dipol sejajar." },
  { "en": "Apa itu histeresis?", "id": "Ketinggalan fluks magnetik saat medan H diubah." },
  { "en": "Apa itu kurva histeresis?", "id": "Plot B versus H untuk bahan feromagnetik." },
  { "en": "Apa itu magnet permanen?", "id": "Bahan feromagnetik dengan retentivitas tinggi." },
  { "en": "Apa itu induktor?", "id": "Komponen yang menyimpan energi dalam medan magnet." },
  { "en": "Apa itu induktansi (L)?", "id": "Kemampuan menghasilkan fluks per satuan arus." },
  { "en": "Apa satuan dari induktansi?", "id": "Henry (H) adalah satuan induktansi." },
  { "en": "Apa itu solenoida?", "id": "Kumparan kawat panjang untuk membuat medan seragam." },
  { "en": "Apa itu toroida?", "id": "Solenoida yang ditekuk menjadi bentuk donat." },
  { "en": "Rumus energi yang tersimpan di induktor?", "id": "Setengah L dikali I kuadrat." },
  { "en": "Apa itu induktansi bersama (mutual inductance)?", "id": "Induktansi antara dua kumparan yang berdekatan." },
  { "en": "Apa itu sirkuit magnetik?", "id": "Analogi rangkaian listrik untuk sistem magnet." },
  { "en": "Apa analogi tegangan di sirkuit magnetik?", "id": "Gaya gerak magnet (MMF)." },
  { "en": "Apa analogi arus di sirkuit magnetik?", "id": "Fluks magnetik (Φ)." },
  { "en": "Apa analogi resistansi di sirkuit magnetik?", "id": "Reluktansi (ℜ)." },
  { "en": "Apa itu gaya gerak magnet (MMF)?", "id": "MMF sama dengan N dikali I." },
  { "en": "Apa itu reluktansi (ℜ)?", "id": "Ukuran 'hambatan' terhadap fluks magnetik." },
  { "en": "Apa itu Hukum Hopkinson?", "id": "MMF sama dengan fluks dikali reluktansi." },
  { "en": "Bagaimana reluktansi celah udara?", "id": "Reluktansi celah udara sangat tinggi." },
  { "en": "Apa itu 'fringing effect'?", "id": "Efek melengkungnya fluks di celah udara." },
  { "en": "Apa itu syarat batas magnetostatik?", "id": "Kondisi medan di perbatasan dua medium." },
  { "en": "Bagaimana komponen normal B di perbatasan?", "id": "Komponen normal B bersifat kontinu." },
  { "en": "Bagaimana komponen tangensial H di perbatasan?", "id": "Komponen tangensial H tidak kontinu." },
  { "en": "Apa itu 'Hall effect' (efek Hall)?", "id": "Timbulnya tegangan pada konduktor bermedan B." },
  { "en": "Apa itu sensor efek Hall?", "id": "Sensor untuk mengukur medan magnet." },
  { "en": "Apa itu magnetosfer?", "id": "Medan magnet pelindung di sekitar Bumi." },
  { "en": "Apa itu kutub utara magnet?", "id": "Kutub yang mengarah ke utara geografis." },
  { "en": "Apa itu kutub selatan magnet?", "id": "Kutub yang mengarah ke selatan geografis." },
  { "en": "Apakah kutub magnet bisa dipisahkan?", "id": "Tidak, kutub utara dan selatan selalu berpasangan." },
  { "en": "Apa itu 'magnetic levitation' (Maglev)?", "id": "Mengambang menggunakan gaya tolak magnet." },
  { "en": "Apa itu 'shielding' magnetik?", "id": "Melindungi area dari medan magnet eksternal." },
  { "en": "Bahan apa untuk 'shielding' magnetik?", "id": "Bahan dengan permeabilitas sangat tinggi." },
  { "en": "Apa itu 'superkonduktor'?", "id": "Bahan dengan resistansi listrik nol." },
  { "en": "Apa itu 'efek Meissner'?", "id": "Penolakan total medan magnet oleh superkonduktor." },
  { "en": "Superkonduktor bersifat diamagnetik apa?", "id": "Superkonduktor adalah diamagnetik sempurna." },
  { "en": "Apa itu 'arus persisten'?", "id": "Arus di superkonduktor yang mengalir selamanya." },
  { "en": "Apa itu 'SQUID'?", "id": "Superconducting Quantum Interference Device." },
  { "en": "Apa fungsi SQUID?", "id": "Mengukur medan magnet yang sangat lemah." },
  { "en": "Apa itu 'MRI (Magnetic Resonance Imaging)'?", "id": "Teknik pencitraan medis menggunakan medan magnet." },
  { "en": "Apa itu 'NMR (Nuclear Magnetic Resonance)'?", "id": "Prinsip fisika di balik MRI." },
  { "en": "Apa itu medan yang berubah waktu?", "id": "Medan listrik/magnet yang nilainya berubah." },
  { "en": "Apa itu Hukum Induksi Faraday?", "id": "Perubahan fluks magnet hasilkan tegangan." },
  { "en": "Apa itu GGL (Gaya Gerak Listrik)?", "id": "Tegangan yang diinduksi dalam sebuah loop." },
  { "en": "Rumus GGL Induksi Faraday?", "id": "GGL sama dengan -turunan fluks magnet." },
  { "en": "Apa arti tanda negatif di Hukum Faraday?", "id": "Menunjukkan arah GGL (Hukum Lenz)." },
  { "en": "Apa itu Hukum Lenz?", "id": "Arus induksi melawan perubahan fluks penyebabnya." },
  { "en": "Apa itu GGL transformator?", "id": "GGL induksi pada loop diam, medan berubah." },
  { "en": "Apa itu GGL gerak (motional EMF)?", "id": "GGL induksi pada loop bergerak, medan statis." },
  { "en": "Apa bentuk titik Hukum Faraday?", "id": "Curl E sama dengan -turunan B." },
  { "en": "Apa implikasi Curl E tidak nol?", "id": "Medan listrik tak lagi konservatif." },
  { "en": "Apa itu arus perpindahan (displacement current)?", "id": "Konsep yang diusulkan oleh Maxwell." },
  { "en": "Apa fungsi arus perpindahan?", "id": "Agar Hukum Ampere konsisten untuk medan berubah." },
  { "en": "Apa sumber dari arus perpindahan?", "id": "Perubahan rapat fluks listrik (D)." },
  { "en": "Apa itu rapat arus perpindahan (Jd)?", "id": "Jd sama dengan turunan D." },
  { "en": "Apa itu Hukum Ampere-Maxwell?", "id": "Hukum Ampere yang dimodifikasi Maxwell." },
  { "en": "Bentuk titik Hukum Ampere-Maxwell?", "id": "Curl H sama dengan J + Jd." },
  { "en": "Siapa yang menyatukan kelistrikan dan kemagnetan?", "id": "James Clerk Maxwell." },
  { "en": "Ada berapa Persamaan Maxwell?", "id": "Ada empat persamaan fundamental." },
  { "en": "Sebutkan empat Persamaan Maxwell (bentuk titik)?", "id": "Hukum Gauss, Gauss Magnet, Faraday, Ampere-Maxwell." },
  { "en": "Apa makna fisik Persamaan Maxwell?", "id": "Deskripsi lengkap perilaku medan EM." },
  { "en": "Apa itu gelombang elektromagnetik?", "id": "Getaran medan E dan B yang merambat." },
  { "en": "Apa yang diramalkan oleh Persamaan Maxwell?", "id": "Keberadaan gelombang elektromagnetik." },
  { "en": "Bagaimana orientasi E, B, dan arah rambat?", "id": "Ketiganya saling tegak lurus." },
  { "en": "Siapa yang membuktikan eksperimen gelombang EM?", "id": "Heinrich Hertz." },
  { "en": "Apa itu persamaan gelombang?", "id": "Persamaan diferensial yang menggambarkan gelombang." },
  { "en": "Apa itu 'gelombang bidang' (plane wave)?", "id": "Gelombang yang bidang fasanya datar." },
  { "en": "Apa itu 'gelombang bidang seragam'?", "id": "Medan E dan B seragam di bidang fasa." },
  { "en": "Apa itu medium 'lossless'?", "id": "Medium tanpa kerugian (konduktivitas nol)." },
  { "en": "Apa itu medium 'lossy'?", "id": "Medium yang menyerap energi (konduktivitas > 0)." },
  { "en": "Apa itu kecepatan fasa (vp)?", "id": "Kecepatan rambat fasa gelombang." },
  { "en": "Rumus kecepatan fasa di ruang hampa?", "id": "Satu dibagi akar (μ₀ε₀)." },
  { "en": "Berapa kecepatan cahaya di vakum (c)?", "id": "Sekitar 3 x 10⁸ meter/detik." },
  { "en": "Apa itu panjang gelombang (λ)?", "id": "Jarak spasial satu siklus gelombang." },
  { "en": "Hubungan panjang gelombang dan frekuensi?", "id": "Panjang gelombang = kecepatan fasa / frekuensi." },
  { "en": "Apa itu impedansi intrinsik (η)?", "id": "Rasio antara medan E dan H." },
  { "en": "Apa satuan impedansi intrinsik?", "id": "Ohm (Ω) adalah satuannya." },
  { "en": "Berapa impedansi intrinsik vakum (η₀)?", "id": "Sekitar 377 Ohm atau 120π Ohm." },
  { "en": "Apa itu polarisasi gelombang?", "id": "Orientasi dan jejak vektor medan listrik." },
  { "en": "Apa itu polarisasi linier?", "id": "Medan E bergetar dalam satu garis." },
  { "en": "Apa itu polarisasi sirkular?", "id": "Ujung vektor medan E membentuk lingkaran." },
  { "en": "Apa itu polarisasi eliptik?", "id": "Ujung vektor medan E membentuk elips." },
  { "en": "Syarat polarisasi sirkular?", "id": "Amplitudo sama, beda fasa 90°." },
  { "en": "Apa itu polarisasi sirkular putar kanan (RHCP)?", "id": "Vektor E berputar searah jarum jam." },
  { "en": "Apa itu polarisasi sirkular putar kiri (LHCP)?", "id": "Vektor E berputar berlawanan jarum jam." },
  { "en": "Apa itu 'skin effect' (efek kulit)?", "id": "Kecenderungan arus AC mengalir di permukaan." },
  { "en": "Apa itu 'kedalaman kulit' (skin depth, δ)?", "id": "Ukuran penetrasi medan ke dalam konduktor." },
  { "en": "Bagaimana 'skin depth' bergantung frekuensi?", "id": "Berbanding terbalik dengan akar frekuensi." },
  { "en": "Pada frekuensi tinggi, 'skin depth' bagaimana?", "id": "Sangat tipis, arus di permukaan." },
  { "en": "Apa itu konduktor yang baik?", "id": "Bahan dengan konduktivitas sangat tinggi." },
  { "en": "Apa itu dielektrik yang baik?", "id": "Bahan dengan konduktivitas sangat rendah." },
  { "en": "Apa itu konstanta propagasi (γ)?", "id": "Menentukan atenuasi dan pergeseran fasa." },
  { "en": "Bentuk umum konstanta propagasi?", "id": "Gamma sama dengan alfa + j beta." },
  { "en": "Apa itu konstanta atenuasi (α)?", "id": "Menentukan peluruhan amplitudo gelombang." },
  { "en": "Apa itu konstanta fasa (β)?", "id": "Menentukan pergeseran fasa per satuan panjang." },
  { "en": "Satuan konstanta atenuasi?", "id": "Neper per meter (Np/m)." },
  { "en": "Satuan konstanta fasa?", "id": "Radian per meter (rad/m)." },
  { "en": "Apa itu 'loss tangent' (tan θ)?", "id": "Rasio antara rugi-rugi dan penyimpanan energi." },
  { "en": "Bahan 'lossless' punya 'loss tangent' berapa?", "id": "Nilai loss tangent-nya nol." },
  { "en": "Apa itu Vektor Poynting (P)?", "id": "Menunjukkan arah dan magnitudo aliran daya." },
  { "en": "Rumus Vektor Poynting?", "id": "P sama dengan E silang H." },
  { "en": "Apa satuan Vektor Poynting?", "id": "Watt per meter persegi (W/m²)." },
  { "en": "Apa itu Teorema Poynting?", "id": "Menyatakan kekekalan energi dalam medan EM." },
  { "en": "Apa itu daya rata-rata dalam gelombang EM?", "id": "Rata-rata waktu dari Vektor Poynting." },
  { "en": "Apa itu 'refleksi' (pantulan)?", "id": "Gelombang memantul saat mengenai medium lain." },
  { "en": "Apa itu 'transmisi' (penerusan)?", "id": "Gelombang melewati batas medium." },
  { "en": "Apa itu 'insiden normal'?", "id": "Gelombang datang tegak lurus ke permukaan." },
  { "en": "Apa itu 'insiden miring' (oblique incidence)?", "id": "Gelombang datang dengan sudut tertentu." },
  { "en": "Apa itu koefisien refleksi (Γ)?", "id": "Rasio amplitudo gelombang pantul dan datang." },
  { "en": "Apa itu koefisien transmisi (τ)?", "id": "Rasio amplitudo gelombang transmisi dan datang." },
  { "en": "Apa itu Hukum Snell?", "id": "Menghubungkan sudut datang dan sudut bias." },
  { "en": "Apa itu 'pembiasan' (refraction)?", "id": "Pembelokan arah gelombang saat ganti medium." },
  { "en": "Apa itu 'indeks bias' (n)?", "id": "Rasio kecepatan cahaya vakum dan di medium." },
  { "en": "Apa itu 'pantulan internal total'?", "id": "Pantulan total saat sudut datang melebihi kritis." },
  { "en": "Apa itu 'sudut kritis'?", "id": "Sudut datang yang menghasilkan sudut bias 90°." },
  { "en": "Apa itu 'sudut Brewster'?", "id": "Sudut datang di mana tidak ada pantulan." },
  { "en": "Polarisasi apa yang mengalami sudut Brewster?", "id": "Polarisasi paralel (TM)." },
  { "en": "Apa itu mode 'TM (Transverse Magnetic)'?", "id": "Medan magnet tegak lurus arah rambat." },
  { "en": "Apa itu mode 'TE (Transverse Electric)'?", "id": "Medan listrik tegak lurus arah rambat." },
  { "en": "Apa itu mode 'TEM (Transverse Electromagnetic)'?", "id": "Medan E dan B tegak lurus arah rambat." },
  { "en": "Apa itu 'dispersi'?", "id": "Fenomena kecepatan fasa bergantung pada frekuensi." },
  { "en": "Apa itu 'kecepatan grup' (vg)?", "id": "Kecepatan rambat paket gelombang atau informasi." },
  { "en": "Apa itu 'gelombang berdiri' (standing wave)?", "id": "Hasil superposisi gelombang datang dan pantul." },
  { "en": "Apa itu 'simpul' (node) pada gelombang berdiri?", "id": "Titik dengan amplitudo nol." },
  { "en": "Apa itu 'perut' (antinode) pada gelombang berdiri?", "id": "Titik dengan amplitudo maksimum." },
  { "en": "Apa itu 'SWR (Standing Wave Ratio)'?", "id": "Rasio antara amplitudo maksimum dan minimum." },
  { "en": "Nilai SWR yang ideal berapa?", "id": "SWR ideal adalah 1." },
  { "en": "Apa itu 'efek Doppler'?", "id": "Perubahan frekuensi akibat gerakan sumber/pengamat." },
  { "en": "Saat sumber mendekat, frekuensi bagaimana?", "id": "Frekuensi terdengar lebih tinggi." },
  { "en": "Saat sumber menjauh, frekuensi bagaimana?", "id": "Frekuensi terdengar lebih rendah." },
  { "en": "Apa itu 'radiasi elektromagnetik'?", "id": "Emisi energi dalam bentuk gelombang EM." },
  { "en": "Apa yang menghasilkan radiasi EM?", "id": "Muatan listrik yang dipercepat." },
  { "en": "Apa itu antena?", "id": "Struktur untuk meradiasikan atau menerima gelombang EM." },
  { "en": "Apa itu dipol Hertzian?", "id": "Antena teoretis yang sangat pendek." },
  { "en": "Apa itu 'daerah medan-dekat' (near-field)?", "id": "Daerah dekat antena di mana medan reaktif dominan." },
  { "en": "Apa itu 'daerah medan-jauh' (far-field)?", "id": "Daerah jauh di mana medan radiasi dominan." },
  { "en": "Apa itu 'resistansi radiasi'?", "id": "Resistansi ekuivalen yang merepresentasikan daya radiasi." },
  { "en": "Apa itu 'efisiensi antena'?", "id": "Rasio daya radiasi terhadap daya input." },
  { "en": "Apa itu 'gain antena'?", "id": "Ukuran kemampuan antena memfokuskan daya." },
  { "en": "Apa itu 'pemandu gelombang' (waveguide)?", "id": "Struktur logam untuk memandu gelombang EM." },
  { "en": "Apa keuntungan pemandu gelombang?", "id": "Rugi-rugi sangat rendah pada frekuensi tinggi." },
  { "en": "Apa bentuk pemandu gelombang paling umum?", "id": "Bentuk persegi panjang (rectangular)." },
  { "en": "Mode apa yang tidak bisa merambat di waveguide?", "id": "Mode TEM tidak bisa merambat." },
  { "en": "Apa itu 'frekuensi cut-off' waveguide?", "id": "Frekuensi terendah yang bisa merambat." },
  { "en": "Apa yang terjadi di bawah frekuensi cut-off?", "id": "Gelombang akan meluruh (attenuated)." },
  { "en": "Apa itu 'mode dominan'?", "id": "Mode dengan frekuensi cut-off terendah." },
  { "en": "Mode dominan pada waveguide persegi panjang?", "id": "Mode TE₁₀." },
  { "en": "Apa itu 'impedansi gelombang'?", "id": "Rasio E transversal terhadap H transversal." },
  { "en": "Apa itu 'kecepatan grup' di waveguide?", "id": "Kecepatan rambat energi atau informasi." },
  { "en": "Apa itu 'rongga resonator' (cavity resonator)?", "id": "Pemandu gelombang yang ditutup di kedua ujung." },
  { "en": "Fungsi rongga resonator?", "id": "Menyimpan energi EM pada frekuensi resonansi." },
  { "en": "Apa itu 'faktor kualitas' (Q) rongga?", "id": "Ukuran kemampuan rongga menyimpan energi." },
  { "en": "Apa itu 'saluran transmisi'?", "id": "Struktur untuk memandu energi EM." },
  { "en": "Contoh saluran transmisi?", "id": "Kabel koaksial, microstrip, stripline." },
  { "en": "Apa itu 'model parameter terdistribusi'?", "id": "Model saluran transmisi sebagai R,L,C,G kontinu." },
  { "en": "Apa itu R pada model saluran?", "id": "Resistansi per satuan panjang." },
  { "en": "Apa itu L pada model saluran?", "id": "Induktansi per satuan panjang." },
  { "en": "Apa itu C pada model saluran?", "id": "Kapasitansi per satuan panjang." },
  { "en": "Apa itu G pada model saluran?", "id": "Konduktansi dielektrik per satuan panjang." },
  { "en": "Apa itu 'impedansi karakteristik' (Z₀)?", "id": "Impedansi yang dilihat gelombang yang merambat." },
  { "en": "Rumus Z₀ untuk saluran lossless?", "id": "Akar dari L dibagi C." },
  { "en": "Apa itu 'koefisien refleksi' (Γ)?", "id": "Rasio gelombang pantul terhadap gelombang datang." },
  { "en": "Kapan terjadi refleksi?", "id": "Saat impedansi beban tidak cocok dengan Z₀." },
  { "en": "Apa itu 'beban cocok' (matched load)?", "id": "Saat impedansi beban sama dengan Z₀." },
  { "en": "Berapa koefisien refleksi jika beban cocok?", "id": "Koefisien refleksinya adalah nol." },
  { "en": "Apa itu 'VSWR (Voltage Standing Wave Ratio)'?", "id": "Rasio tegangan maksimum dan minimum." },
  { "en": "Apa hubungan VSWR dan koefisien refleksi?", "id": "VSWR = (1+|Γ|)/(1-|Γ|)." },
  { "en": "Nilai VSWR yang baik?", "id": "Nilai yang mendekati 1." },
  { "en": "Apa itu 'Diagram Smith' (Smith Chart)?", "id": "Alat grafis untuk analisis saluran transmisi." },
  { "en": "Apa itu 'pencocokan impedansi' (impedance matching)?", "id": "Membuat beban tampak cocok dengan saluran." },
  { "en": "Mengapa pencocokan impedansi penting?", "id": "Untuk transfer daya maksimum dan tanpa pantulan." },
  { "en": "Apa itu 'stub tuning'?", "id": "Pencocokan impedansi menggunakan saluran pendek." },
  { "en": "Apa itu 'transformator seperempat gelombang'?", "id": "Saluran λ/4 untuk mencocokkan impedansi." },
  { "en": "Apa itu 'kabel koaksial'?", "id": "Saluran transmisi dengan konduktor pusat dan luar." },
  { "en": "Apa itu 'microstrip'?", "id": "Saluran transmisi planar di atas PCB." },
  { "en": "Apa itu 'stripline'?", "id": "Saluran transmisi di antara dua ground plane." },
  { "en": "Apa itu 'parameter S' (Scattering parameters)?", "id": "Parameter untuk mengkarakterisasi jaringan frekuensi tinggi." },
  { "en": "Apa itu 'analisator jaringan' (network analyzer)?", "id": "Alat untuk mengukur parameter S." },
  { "en": "Apa itu 'radiasi dipol listrik'?", "id": "Radiasi dari antena dipol pendek." },
  { "en": "Apa itu 'resistansi radiasi'?", "id": "Resistansi fiktif yang merepresentasikan daya radiasi." },
  { "en": "Apa itu 'gain antena'?", "id": "Ukuran direktivitas dan efisiensi antena." },
  { "en": "Apa itu 'direktivitas'?", "id": "Kemampuan antena memfokuskan energi." },
  { "en": "Apa itu 'pola radiasi'?", "id": "Plot 3D dari kekuatan radiasi antena." },
  { "en": "Apa itu 'beamwidth' antena?", "id": "Lebar sudut dari 'main lobe'." },
  { "en": "Apa itu 'main lobe'?", "id": "Arah radiasi utama dari antena." },
  { "en": "Apa itu 'sidelobes'?", "id": "Radiasi yang tidak diinginkan ke arah samping." },
  { "en": "Apa itu 'backlobe'?", "id": "Radiasi yang tidak diinginkan ke arah belakang." },
  { "en": "Apa itu 'efisiensi antena'?", "id": "Rasio daya radiasi terhadap daya input." },
  { "en": "Apa itu 'array antena'?", "id": "Sekelompok antena untuk membentuk pola tertentu." },
  { "en": "Apa itu 'antena Yagi-Uda'?", "id": "Antena direktif yang umum untuk TV." },
  { "en": "Apa itu 'antena parabola'?", "id": "Antena dengan reflektor parabola untuk gain tinggi." },
  { "en": "Apa itu 'feed horn'?", "id": "Antena yang menerangi reflektor parabola." },
  { "en": "Apa itu 'panjang efektif' antena?", "id": "Ukuran kemampuan antena menangkap daya." },
  { "en": "Apa itu 'persamaan transmisi Friis'?", "id": "Menghitung daya diterima antara dua antena." },
  { "en": "Apa itu 'radar'?", "id": "Sistem yang menggunakan gelombang radio untuk deteksi." },
  { "en": "Apa kepanjangan dari 'radar'?", "id": "Radio Detection and Ranging." },
  { "en": "Apa itu 'penampang lintang radar' (RCS)?", "id": "Ukuran seberapa 'terlihat' target oleh radar." },
  { "en": "Apa itu 'persamaan radar'?", "id": "Menghubungkan daya diterima dengan parameter radar." },
  { "en": "Apa itu 'efek Doppler' pada radar?", "id": "Untuk mengukur kecepatan target." },
  { "en": "Apa itu 'elektrostatika'?", "id": "Studi tentang muatan listrik diam." },
  { "en": "Apa itu 'magnetostatika'?", "id": "Studi tentang arus listrik stasioner." },
  { "en": "Apa itu 'elektrodinamika'?", "id": "Studi tentang medan yang berubah waktu." },
  { "en": "Apa itu 'potensial retardasi'?", "id": "Potensial yang memperhitungkan waktu rambat terbatas." },
  { "en": "Apa itu 'gauge' dalam elektromagnetisme?", "id": "Pilihan kebebasan dalam mendefinisikan potensial." },
  { "en": "Apa itu 'Lorenz gauge'?", "id": "Kondisi gauge yang umum digunakan." },
  { "en": "Apa itu 'Coulomb gauge'?", "id": "Kondisi gauge lain yang berguna." },
  { "en": "Apa itu 'potensial Lienard-Wiechert'?", "id": "Potensial dari muatan titik yang bergerak." },
  { "en": "Apa itu 'radiasi sinkrotron'?", "id": "Radiasi dari muatan yang bergerak melingkar." },
  { "en": "Apa itu 'radiasi Bremsstrahlung'?", "id": "Radiasi dari muatan yang melambat." },
  { "en": "Apa itu 'hamburan' (scattering)?", "id": "Defleksi gelombang oleh suatu objek." },
  { "en": "Apa itu 'hamburan Rayleigh'?", "id": "Hamburan oleh partikel kecil (misal, langit biru)." },
  { "en": "Apa itu 'hamburan Mie'?", "id": "Hamburan oleh partikel berukuran sebanding λ." },
  { "en": "Apa itu 'difraksi'?", "id": "Penyebaran gelombang saat melewati celah." },
  { "en": "Apa itu 'prinsip Huygens'?", "id": "Setiap titik di muka gelombang adalah sumber." },
  { "en": "Apa itu 'interferensi'?", "id": "Superposisi dari dua atau lebih gelombang." },
  { "en": "Apa itu 'interferensi konstruktif'?", "id": "Gelombang saling menguatkan." },
  { "en": "Apa itu 'interferensi destruktif'?", "id": "Gelombang saling meniadakan." },
  { "en": "Apa itu 'optik geometris'?", "id": "Pendekatan EM saat λ sangat kecil." },
  { "en": "Apa itu 'sinar' (ray)?", "id": "Jalur yang tegak lurus muka gelombang." },
  { "en": "Apa itu 'metamaterial'?", "id": "Bahan rekayasa dengan sifat EM tak biasa." },
  { "en": "Apa itu 'indeks bias negatif'?", "id": "Sifat beberapa metamaterial." },
  { "en": "Apa itu 'jubah tembus pandang' (cloaking)?", "id": "Aplikasi potensial dari metamaterial." },
  { "en": "Apa itu 'kompatibilitas elektromagnetik' (EMC)?", "id": "Kemampuan perangkat berfungsi tanpa gangguan." },
  { "en": "Apa itu 'interferensi elektromagnetik' (EMI)?", "id": "Gangguan yang disebabkan oleh medan EM." },
  { "en": "Apa itu 'kerentanan elektromagnetik' (EMS)?", "id": "Seberapa rentan perangkat terhadap EMI." },
  { "en": "Apa itu 'emisi terkonduksi'?", "id": "EMI yang merambat melalui kabel." },
  { "en": "Apa itu 'emisi teradiasi'?", "id": "EMI yang merambat melalui udara." },
  { "en": "Apa itu 'filter saluran daya'?", "id": "Untuk menekan emisi terkonduksi." },
  { "en": "Apa itu 'pelindung' (shielding)?", "id": "Untuk menekan emisi teradiasi." },
  { "en": "Apa itu 'grounding' untuk EMC?", "id": "Menyediakan jalur impedansi rendah untuk noise." },
  { "en": "Apa itu 'manik ferit' (ferrite bead)?", "id": "Komponen untuk menekan noise frekuensi tinggi." },
  { "en": "Apa itu 'kapasitor bypass'?", "id": "Menyediakan jalur impedansi rendah untuk noise." },
  { "en": "Apa itu 'ruang anechoic'?", "id": "Ruangan yang dirancang untuk menyerap gelombang EM." },
  { "en": "Untuk apa ruang anechoic digunakan?", "id": "Untuk pengujian antena dan emisi." },
  { "en": "Apa itu 'Hukum Biot-Savart'?", "id": "Menghitung medan magnet dari arus." },
  { "en": "Medan magnet dari kawat lurus tak hingga?", "id": "Berbanding terbalik dengan jarak dari kawat." },
  { "en": "Apa itu 'Hukum Sirkuit Ampere'?", "id": "Integral H mengelilingi loop sama dengan arus." },
  { "en": "Apa itu 'arus perpindahan'?", "id": "Konsep Maxwell untuk melengkapi Hukum Ampere." },
  { "en": "Apa sumber dari 'arus perpindahan'?", "id": "Perubahan medan listrik terhadap waktu." },
  { "en": "Apa bentuk integral Persamaan Maxwell pertama?", "id": "Hukum Gauss untuk medan listrik." },
  { "en": "Apa bentuk integral Persamaan Maxwell kedua?", "id": "Hukum Gauss untuk medan magnet." },
  { "en": "Apa bentuk integral Persamaan Maxwell ketiga?", "id": "Hukum Induksi Faraday." },
  { "en": "Apa bentuk integral Persamaan Maxwell keempat?", "id": "Hukum Sirkuit Ampere-Maxwell." },
  { "en": "Apa makna dari Divergensi B = 0?", "id": "Tidak ada monopole magnetik." },
  { "en": "Apa makna dari Curl E ≠ 0?", "id": "Medan listrik tidak konservatif (menginduksi)." },
  { "en": "Apa itu 'gelombang bidang seragam'?", "id": "Medan E dan H konstan di bidang fasa." },
  { "en": "Apa itu 'polarisasi linier'?", "id": "Medan listrik bergetar dalam satu garis lurus." },
  { "en": "Apa itu 'polarisasi sirkular'?", "id": "Ujung vektor medan listrik membentuk lingkaran." },
  { "en": "Apa itu 'polarisasi eliptik'?", "id": "Bentuk polarisasi yang paling umum." },
  { "en": "Apa itu 'Vektor Poynting'?", "id": "Menunjukkan aliran daya gelombang EM." },
  { "en": "Apa satuan dari Vektor Poynting?", "id": "Watt per meter persegi (W/m²)." },
  { "en": "Apa itu 'impedansi intrinsik' medium?", "id": "Rasio antara amplitudo medan E dan H." },
  { "en": "Berapa impedansi intrinsik ruang hampa?", "id": "Sekitar 377 Ohm." },
  { "en": "Apa itu 'efek kulit' (skin effect)?", "id": "Arus AC mengalir di permukaan konduktor." },
  { "en": "Apa itu 'kedalaman kulit' (skin depth)?", "id": "Ukuran seberapa dalam medan menembus." },
  { "en": "Frekuensi naik, kedalaman kulit bagaimana?", "id": "Kedalaman kulit akan semakin tipis." },
  { "en": "Apa itu 'Hukum Snell'?", "id": "Menjelaskan pembiasan gelombang di perbatasan." },
  { "en": "Apa itu 'indeks bias'?", "id": "Rasio kecepatan cahaya di vakum dan medium." },
  { "en": "Apa itu 'pemantulan internal total'?", "id": "Gelombang memantul total, tidak ada transmisi." },
  { "en": "Apa itu 'sudut Brewster'?", "id": "Sudut di mana tidak ada pantulan polarisasi TM." },
  { "en": "Apa itu 'pemandu gelombang' (waveguide)?", "id": "Struktur pipa logam untuk memandu gelombang." },
  { "en": "Apa itu 'frekuensi cut-off'?", "id": "Frekuensi terendah yang bisa lewat waveguide." },
  { "en": "Apa itu 'mode dominan'?", "id": "Mode dengan frekuensi cut-off terendah." },
  { "en": "Mode apa yang tidak bisa ada di waveguide?", "id": "Mode TEM tidak bisa merambat." },
  { "en": "Apa itu 'rongga resonator'?", "id": "Waveguide tertutup untuk menyimpan energi." },
  { "en": "Apa itu 'saluran transmisi'?", "id": "Struktur untuk memandu gelombang EM." },
  { "en": "Apa itu 'impedansi karakteristik'?", "id": "Impedansi yang 'dilihat' oleh gelombang." },
  { "en": "Apa itu 'koefisien pantul'?", "id": "Rasio gelombang pantul terhadap gelombang datang." },
  { "en": "Kapan koefisien pantul bernilai nol?", "id": "Saat beban cocok dengan impedansi saluran." },
  { "en": "Apa itu 'VSWR'?", "id": "Voltage Standing Wave Ratio." },
  { "en": "Berapa nilai VSWR yang ideal?", "id": "Nilai idealnya adalah 1." },
  { "en": "Apa itu 'Diagram Smith'?", "id": "Alat bantu untuk analisis impedansi." },
  { "en": "Apa itu 'pencocokan impedansi'?", "id": "Membuat beban tampak cocok dengan saluran." },
  { "en": "Apa itu 'radiasi'?", "id": "Pancaran energi dalam bentuk gelombang EM." },
  { "en": "Apa yang menghasilkan radiasi?", "id": "Muatan listrik yang dipercepat." },
  { "en": "Apa itu 'antena dipol pendek'?", "id": "Antena dasar, disebut dipol Hertzian." },
  { "en": "Apa itu 'resistansi radiasi'?", "id": "Resistansi fiktif yang mewakili daya radiasi." },
  { "en": "Apa itu 'pola radiasi'?", "id": "Pola pancaran daya dari antena." },
  { "en": "Apa itu 'gain' antena?", "id": "Ukuran direktivitas dan efisiensi antena." },
  { "en": "Apa itu 'direktivitas' antena?", "id": "Kemampuan antena memfokuskan energi." },
  { "en": "Apa itu 'array antena'?", "id": "Sekelompok antena yang bekerja sama." },
  { "en": "Apa itu 'potensial skalar listrik' (V)?", "id": "Energi potensial per satuan muatan." },
  { "en": "Apa itu 'potensial vektor magnetik' (A)?", "id": "Potensial di mana B = curl A." },
  { "en": "Apa itu 'syarat batas' (boundary conditions)?", "id": "Kondisi medan di perbatasan dua medium." },
  { "en": "Bagaimana komponen tangensial E di perbatasan?", "id": "Komponen E tangensial selalu kontinu." },
  { "en": "Bagaimana komponen normal B di perbatasan?", "id": "Komponen B normal selalu kontinu." },
  { "en": "Apa itu 'metode bayangan'?", "id": "Teknik menyelesaikan masalah elektrostatik." },
  { "en": "Apa itu 'muatan bayangan'?", "id": "Muatan fiktif yang digunakan dalam metode bayangan." },
  { "en": "Apa itu 'Persamaan Laplace'?", "id": "Berlaku di daerah tanpa muatan." },
  { "en": "Apa itu 'Persamaan Poisson'?", "id": "Berlaku di daerah yang ada muatan." },
  { "en": "Apa itu 'Teorema Keunikan'?", "id": "Solusi unik jika syarat batas diberikan." },
  { "en": "Apa itu 'gaya magnetik' pada kawat?", "id": "Gaya yang dialami kawat berarus di medan B." },
  { "en": "Apa itu 'torsi magnetik'?", "id": "Torsi pada loop arus di medan B." },
  { "en": "Apa itu 'momen dipol magnetik'?", "id": "Ukuran kekuatan magnetik suatu loop." },
  { "en": "Apa itu 'induktansi-diri' (self-inductance)?", "id": "Fluks terhubung per satuan arus." },
  { "en": "Apa itu 'induktansi-bersama' (mutual-inductance)?", "id": "Fluks di satu kumparan akibat kumparan lain." },
  { "en": "Apa itu 'energi medan magnet'?", "id": "Energi yang tersimpan dalam medan magnet." },
  { "en": "Apa itu 'kerapatan energi magnetik'?", "id": "Energi magnetik per satuan volume." },
  { "en": "Apa itu 'energi medan listrik'?", "id": "Energi yang tersimpan dalam medan listrik." },
  { "en": "Apa itu 'kerapatan energi listrik'?", "id": "Energi listrik per satuan volume." },
  { "en": "Apa itu 'medan quasistatik'?", "id": "Medan berubah lambat, efek radiasi diabaikan." },
  { "en": "Apa itu 'efek Doppler'?", "id": "Perubahan frekuensi akibat gerakan relatif." },
  { "en": "Saat sumber menjauh, frekuensinya bagaimana?", "id": "Frekuensi yang teramati menjadi lebih rendah." },
  { "en": "Saat sumber mendekat, frekuensinya bagaimana?", "id": "Frekuensi yang teramati menjadi lebih tinggi." },
  { "en": "Apa itu 'dispersi'?", "id": "Kecepatan gelombang bergantung pada frekuensi." },
  { "en": "Apa itu 'medium dispersif'?", "id": "Medium yang menyebabkan dispersi." },
  { "en": "Apa itu 'kecepatan grup'?", "id": "Kecepatan rambat dari selubung gelombang." },
  { "en": "Apa itu 'kecepatan fasa'?", "id": "Kecepatan rambat dari fasa gelombang." },
  { "en": "Kapan kecepatan grup dan fasa sama?", "id": "Pada medium non-dispersif." },
  { "en": "Apa itu 'gelombang permukaan'?", "id": "Gelombang yang merambat di antarmuka." },
  { "en": "Apa itu 'mode TE'?", "id": "Transverse Electric (medan E transversal)." },
  { "en": "Apa itu 'mode TM'?", "id": "Transverse Magnetic (medan B transversal)." },
  { "en": "Apa itu 'mode TEM'?", "id": "Medan E dan B transversal." },
  { "en": "Contoh gelombang TEM?", "id": "Gelombang di ruang hampa atau kabel koaksial." },
  { "en": "Apa itu 'hukum kekekalan energi' EM?", "id": "Disebut juga Teorema Poynting." },
  { "en": "Apa itu 'hukum kekekalan muatan'?", "id": "Disebut juga persamaan kontinuitas." },
  { "en": "Apa itu 'elektrolit'?", "id": "Konduktor ionik." },
  { "en": "Apa itu 'plasma'?", "id": "Gas terionisasi, konduktor yang baik." },
  { "en": "Apa itu 'magnetohidrodinamika' (MHD)?", "id": "Studi tentang dinamika fluida konduktif." },
  { "en": "Apa itu 'medan konservatif'?", "id": "Medan yang integral lintasannya nol." },
  { "en": "Apakah medan elektrostatis konservatif?", "id": "Ya, medan elektrostatis bersifat konservatif." },
  { "en": "Apakah medan magnetostatik konservatif?", "id": "Tidak, medan magnetostatik tidak konservatif." },
  { "en": "Apa itu 'sistem koordinat Kartesian'?", "id": "Sistem (x, y, z)." },
  { "en": "Apa itu 'sistem koordinat silinder'?", "id": "Sistem (ρ, φ, z)." },
  { "en": "Apa itu 'sistem koordinat bola'?", "id": "Sistem (r, θ, φ)." },
  { "en": "Apa itu operator 'del' (∇)?", "id": "Operator diferensial vektor." },
  { "en": "Apa itu 'gradien'?", "id": "Operasi del pada fungsi skalar." },
  { "en": "Apa itu 'divergensi'?", "id": "Operasi del titik (dot product) dengan vektor." },
  { "en": "Apa itu 'curl'?", "id": "Operasi del silang (cross product) dengan vektor." },
  { "en": "Apa itu 'Laplacian'?", "id": "Divergensi dari gradien (∇²V)." },
  { "en": "Apa itu 'Hukum Faraday'?", "id": "Perubahan fluks magnet menghasilkan GGL." },
  { "en": "Apa itu 'GGL gerak' (motional EMF)?", "id": "GGL akibat konduktor bergerak dalam medan B." },
  { "en": "Apa itu 'GGL transformator'?", "id": "GGL akibat perubahan medan B terhadap waktu." },
  { "en": "Apa itu 'Hukum Lenz'?", "id": "Arus induksi melawan perubahan yang menyebabkannya." },
  { "en": "Bentuk titik dari Hukum Faraday?", "id": "Curl E sama dengan minus turunan B." },
  { "en": "Apa itu 'arus perpindahan' Maxwell?", "id": "Melengkapi Hukum Ampere untuk medan berubah." },
  { "en": "Apa yang menghasilkan arus perpindahan?", "id": "Perubahan medan listrik terhadap waktu." },
  { "en": "Sebutkan 4 Persamaan Maxwell?", "id": "Gauss (E), Gauss (B), Faraday, Ampere-Maxwell." },
  { "en": "Apa yang disatukan oleh Persamaan Maxwell?", "id": "Kelistrikan, kemagnetan, dan cahaya." },
  { "en": "Apa itu 'gelombang elektromagnetik'?", "id": "Getaran medan E dan B yang merambat." },
  { "en": "Bagaimana orientasi E, B, dan arah rambat?", "id": "Saling tegak lurus satu sama lain." },
  { "en": "Berapa kecepatan cahaya di vakum?", "id": "Sekitar 300,000 kilometer per detik." },
  { "en": "Apa itu 'polarisasi' gelombang?", "id": "Arah getaran dari vektor medan listrik." },
  { "en": "Apa itu 'polarisasi linier'?", "id": "Medan E bergetar dalam satu garis." },
  { "en": "Apa itu 'Vektor Poynting'?", "id": "Menunjukkan kerapatan dan arah aliran daya." },
  { "en": "Apa satuan Vektor Poynting?", "id": "Watt per meter persegi (W/m²)." },
  { "en": "Apa itu 'refleksi' gelombang?", "id": "Pemantulan gelombang saat mengenai batas." },
  { "en": "Apa itu 'transmisi' gelombang?", "id": "Penerusan gelombang melewati batas." },
  { "en": "Apa itu 'Hukum Snell'?", "id": "Mengatur pembiasan gelombang." },
  { "en": "Apa itu 'indeks bias'?", "id": "Ukuran seberapa cepat cahaya merambat." },
  { "en": "Apa itu 'pemantulan internal total'?", "id": "Gelombang memantul sempurna di dalam medium." },
  { "en": "Apa itu 'sudut Brewster'?", "id": "Sudut di mana tidak ada pantulan." },
  { "en": "Apa itu 'efek kulit' (skin effect)?", "id": "Arus AC cenderung mengalir di permukaan." },
  { "en": "Apa itu 'kedalaman kulit'?", "id": "Ukuran penetrasi medan ke dalam konduktor." },
  { "en": "Apa itu 'pemandu gelombang' (waveguide)?", "id": "Pipa logam untuk memandu gelombang mikro." },
  { "en": "Apa itu 'frekuensi cut-off'?", "id": "Frekuensi minimum yang dapat lewat." },
  { "en": "Apa itu 'rongga resonator'?", "id": "Waveguide tertutup untuk menyimpan energi." },
  { "en": "Apa itu 'saluran transmisi'?", "id": "Struktur untuk memandu energi EM." },
  { "en": "Apa itu 'impedansi karakteristik'?", "id": "Impedansi yang 'dilihat' oleh gelombang." },
  { "en": "Apa itu 'pencocokan impedansi'?", "id": "Menyesuaikan impedansi untuk transfer daya maksimal." },
  { "en": "Apa itu 'VSWR'?", "id": "Voltage Standing Wave Ratio." },
  { "en": "Apa itu 'Diagram Smith'?", "id": "Alat bantu untuk analisis impedansi." },
  { "en": "Apa itu 'antena'?", "id": "Mengubah sinyal listrik menjadi gelombang EM." },
  { "en": "Apa itu 'gain' antena?", "id": "Kemampuan antena memfokuskan energi." },
  { "en": "Apa itu 'pola radiasi'?", "id": "Pola pancaran energi dari antena." },
  { "en": "Apa itu 'dipol setengah gelombang'?", "id": "Jenis antena dasar yang umum." },
  { "en": "Apa itu 'array antena'?", "id": "Sekelompok antena yang bekerja sama." },
  { "en": "Apa itu 'Hukum Coulomb'?", "id": "Gaya antara dua muatan titik." },
  { "en": "Apa itu 'medan listrik' (E)?", "id": "Gaya per satuan muatan." },
  { "en": "Apa itu 'Hukum Gauss'?", "id": "Fluks listrik total sama dengan muatan terlingkup." },
  { "en": "Apa itu 'potensial listrik' (V)?", "id": "Energi potensial per satuan muatan." },
  { "en": "Apa itu 'kapasitor'?", "id": "Menyimpan energi dalam medan listrik." },
  { "en": "Apa itu 'dielektrik'?", "id": "Isolator di antara pelat kapasitor." },
  { "en": "Apa itu 'polarisasi' dielektrik?", "id": "Pergeseran muatan dalam bahan dielektrik." },
  { "en": "Apa itu 'Hukum Biot-Savart'?", "id": "Menghitung medan B dari elemen arus." },
  { "en": "Apa itu 'Hukum Ampere'?", "id": "Integral H sama dengan arus terlingkup." },
  { "en": "Apa itu 'medan magnet' (B)?", "id": "Kerapatan fluks magnetik." },
  { "en": "Apa itu 'intensitas medan magnet' (H)?", "id": "Kekuatan medan magnet dari sumber." },
  { "en": "Apa itu 'permeabilitas'?", "id": "Kemampuan bahan mendukung medan magnet." },
  { "en": "Apa itu 'gaya Lorentz'?", "id": "Gaya pada muatan bergerak di medan E dan B." },
  { "en": "Apa itu 'induktor'?", "id": "Menyimpan energi dalam medan magnet." },
  { "en": "Apa itu 'induktansi'?", "id": "Kemampuan menghasilkan fluks per satuan arus." },
  { "en": "Apa itu 'sirkuit magnetik'?", "id": "Analogi rangkaian listrik untuk sistem magnet." },
  { "en": "Apa itu 'reluktansi'?", "id": "Hambatan terhadap pembentukan fluks magnet." },
  { "en": "Apa itu 'histeresis'?", "id": "Ketinggalan fluks B saat H diubah." },
  { "en": "Apa itu 'bahan feromagnetik'?", "id": "Bahan yang sangat kuat tertarik magnet." },
  { "en": "Apa itu 'medan solenoidal'?", "id": "Medan yang divergensinya nol (seperti B)." },
  { "en": "Apa itu 'medan konservatif'?", "id": "Medan yang curl-nya nol (seperti E statis)." },
  { "en": "Apa itu 'syarat batas'?", "id": "Kondisi medan di perbatasan dua medium." },
  { "en": "Bagaimana komponen tangensial E?", "id": "Komponen E tangensial bersifat kontinu." },
  { "en": "Bagaimana komponen normal B?", "id": "Komponen B normal bersifat kontinu." },
  { "en": "Apa itu 'Persamaan Laplace'?", "id": "Del kuadrat V sama dengan nol." },
  { "en": "Apa itu 'Persamaan Poisson'?", "id": "Del kuadrat V sama dengan -rho/epsilon." },
  { "en": "Apa itu 'resistansi radiasi'?", "id": "Resistansi fiktif yang mewakili daya radiasi." },
  { "en": "Apa itu 'efisiensi antena'?", "id": "Rasio daya radiasi terhadap daya input." },
  { "en": "Apa itu 'persamaan transmisi Friis'?", "id": "Menghitung daya diterima antara dua antena." },
  { "en": "Apa itu 'radar'?", "id": "Sistem deteksi menggunakan gelombang radio." },
  { "en": "Apa itu 'persamaan radar'?", "id": "Menghubungkan daya diterima dengan parameter target." },
  { "en": "Apa itu 'dispersi'?", "id": "Kecepatan rambat bergantung pada frekuensi." },
  { "en": "Apa itu 'interferensi'?", "id": "Penjumlahan dua atau lebih gelombang." },
  { "en": "Apa itu 'difraksi'?", "id": "Pembelokan gelombang di sekitar penghalang." },
  { "en": "Apa itu 'efek Doppler'?", "id": "Perubahan frekuensi akibat gerakan relatif." },
  { "en": "Apa itu 'arus konduksi'?", "id": "Aliran muatan di dalam konduktor." },
  { "en": "Apa itu 'arus konveksi'?", "id": "Aliran muatan di ruang hampa." },
  { "en": "Apa itu 'persamaan kontinuitas'?", "id": "Menyatakan hukum kekekalan muatan." },
  { "en": "Apa itu 'waktu relaksasi'?", "id": "Waktu meluruhnya muatan di dalam konduktor." },
  { "en": "Apa itu 'permitivitas'?", "id": "Ukuran respons bahan terhadap medan E." },
  { "en": "Apa itu 'permitivitas kompleks'?", "id": "Untuk merepresentasikan medium yang merugi." },
  { "en": "Apa itu 'konduktivitas'?", "id": "Ukuran kemampuan bahan menghantarkan arus." },
  { "en": "Apa itu 'daya rata-rata' Poynting?", "id": "Aliran daya rata-rata per satuan luas." },
  { "en": "Bagaimana gelombang merambat di konduktor baik?", "id": "Gelombang meluruh dengan sangat cepat." },
  { "en": "Apa itu 'kecepatan grup'?", "id": "Kecepatan rambat dari informasi gelombang." },
  { "en": "Apa itu 'kecepatan fasa'?", "id": "Kecepatan rambat dari fasa gelombang." },
  { "en": "Apa itu 'resonator rongga'?", "id": "Menyimpan energi EM pada frekuensi resonansi." },
  { "en": "Apa itu 'faktor kualitas' rongga?", "id": "Ukuran seberapa baik rongga menyimpan energi." },
  { "en": "Apa itu 'panjang gelombang cut-off'?", "id": "Panjang gelombang terpanjang yang bisa lewat." },
  { "en": "Apa itu 'impedansi gelombang'?", "id": "Rasio E terhadap H untuk mode tertentu." },
  { "en": "Apa itu 'gelombang berdiri'?", "id": "Hasil superposisi gelombang datang dan pantul." },
  { "en": "Apa itu 'simpul' gelombang berdiri?", "id": "Titik di mana amplitudo selalu nol." },
  { "en": "Apa itu 'perut' gelombang berdiri?", "id": "Titik di mana amplitudo maksimum." },
  { "en": "Apa itu 'beban cocok'?", "id": "Beban yang impedansinya sama dengan saluran." },
  { "en": "Apa itu 'transformator seperempat gelombang'?", "id": "Saluran λ/4 untuk mencocokkan impedansi." },
  { "en": "Apa itu 'parameter S'?", "id": "Parameter hamburan untuk jaringan frekuensi tinggi." },
  { "en": "Apa itu 'rugi-rugi penyisipan' (insertion loss)?", "id": "Daya yang hilang saat komponen disisipkan." },
  { "en": "Apa itu 'rugi-rugi pembalikan' (return loss)?", "id": "Ukuran seberapa baik pencocokan impedansi." },
  { "en": "Apa itu 'isolasi'?", "id": "Ukuran kebocoran sinyal antar port." },
  { "en": "Apa itu 'daerah medan-dekat' antena?", "id": "Daerah dekat antena, medan kompleks." },
  { "en": "Apa itu 'daerah medan-jauh' antena?", "id": "Daerah jauh, gelombang bidang." },
  { "en": "Apa itu 'persamaan kontinuitas' untuk arus?", "id": "Menyatakan bahwa muatan bersifat kekal." },
  { "en": "Apa itu 'potensial retardasi'?", "id": "Potensial yang memperhitungkan waktu rambat terbatas." },
  { "en": "Apa itu 'Hukum Induksi Faraday'?", "id": "Perubahan fluks magnetik menghasilkan tegangan." },
  { "en": "Apa itu 'Gaya Gerak Listrik' (GGL)?", "id": "Tegangan yang diinduksi dalam loop." },
  { "en": "Apa itu 'Hukum Lenz'?", "id": "Arus induksi melawan perubahan penyebabnya." },
  { "en": "Apa itu 'arus perpindahan' Maxwell?", "id": "Perubahan medan listrik berfungsi sebagai arus." },
  { "en": "Apa itu 'Persamaan Maxwell'?", "id": "Empat hukum dasar elektromagnetisme." },
  { "en": "Apa itu 'gelombang elektromagnetik'?", "id": "Getaran medan listrik dan magnet." },
  { "en": "Apa itu 'kecepatan cahaya' (c)?", "id": "Kecepatan rambat gelombang EM di vakum." },
  { "en": "Apa itu 'polarisasi'?", "id": "Arah getaran medan listrik gelombang." },
  { "en": "Apa itu 'Vektor Poynting'?", "id": "Menunjukkan arah dan laju aliran energi." },
  { "en": "Apa itu 'impedansi intrinsik'?", "id": "Rasio antara medan E dan H." },
  { "en": "Apa itu 'efek kulit'?", "id": "Arus AC mengalir di permukaan konduktor." },
  { "en": "Apa itu 'pembiasan' (refraction)?", "id": "Pembelokan gelombang saat melewati medium." },
  { "en": "Apa itu 'pemantulan' (reflection)?", "id": "Pemantulan gelombang saat mengenai batas." },
  { "en": "Apa itu 'difraksi'?", "id": "Penyebaran gelombang saat melewati celah." },
  { "en": "Apa itu 'interferensi'?", "id": "Gabungan dua atau lebih gelombang." },
  { "en": "Apa itu 'pemandu gelombang'?", "id": "Struktur pipa untuk memandu gelombang." },
  { "en": "Apa itu 'frekuensi cut-off'?", "id": "Frekuensi terendah yang bisa lewat." },
  { "en": "Apa itu 'saluran transmisi'?", "id": "Struktur untuk memandu gelombang EM." },
  { "en": "Apa itu 'impedansi karakteristik'?", "id": "Impedansi yang dilihat oleh gelombang." },
  { "en": "Apa itu 'VSWR'?", "id": "Voltage Standing Wave Ratio." },
  { "en": "Apa itu 'antena'?", "id": "Mengubah sinyal listrik menjadi gelombang radio." },
  { "en": "Apa itu 'gain' antena?", "id": "Kemampuan antena memfokuskan energi." },
  { "en": "Apa itu 'elektrostatika'?", "id": "Studi tentang muatan listrik diam." },
  { "en": "Apa itu 'Hukum Coulomb'?", "id": "Gaya antara dua muatan listrik." },
  { "en": "Apa itu 'medan listrik'?", "id": "Daerah yang dipengaruhi oleh muatan." },
  { "en": "Apa itu 'Hukum Gauss'?", "id": "Fluks listrik total sama dengan muatan." },
  { "en": "Apa itu 'potensial listrik'?", "id": "Energi potensial per satuan muatan." },
  { "en": "Apa itu 'kapasitansi'?", "id": "Kemampuan menyimpan muatan listrik." },
  { "en": "Apa itu 'dielektrik'?", "id": "Bahan isolator dalam kapasitor." },
  { "en": "Apa itu 'magnetostatika'?", "id": "Studi tentang medan magnet stasioner." },
  { "en": "Apa itu 'Hukum Biot-Savart'?", "id": "Menghitung medan magnet dari arus." },
  { "en": "Apa itu 'Hukum Ampere'?", "id": "Integral H sama dengan arus terlingkup." },
  { "en": "Apa itu 'medan magnet' (B)?", "id": "Kerapatan fluks magnetik." },
  { "en": "Apa itu 'intensitas medan magnet' (H)?", "id": "Kekuatan medan akibat sumber arus." },
  { "en": "Apa itu 'permeabilitas'?", "id": "Kemampuan bahan mendukung medan magnet." },
  { "en": "Apa itu 'gaya Lorentz'?", "id": "Gaya pada muatan bergerak." },
  { "en": "Apa itu 'induktansi'?", "id": "Kemampuan menghasilkan fluks per satuan arus." },
  { "en": "Apa itu 'reluktansi'?", "id": "Hambatan terhadap pembentukan fluks magnet." },
  { "en": "Apa itu 'bahan feromagnetik'?", "id": "Bahan yang sangat tertarik oleh magnet." },
  { "en": "Apa itu 'syarat batas'?", "id": "Kondisi medan di perbatasan medium." },
  { "en": "Apa itu 'gelombang bidang'?", "id": "Gelombang dengan muka gelombang datar." },
  { "en": "Apa itu 'panjang gelombang'?", "id": "Jarak satu siklus penuh gelombang." },
  { "en": "Apa itu 'konstanta fasa' (β)?", "id": "Pergeseran fasa per satuan panjang." },
  { "en": "Apa itu 'konstanta atenuasi' (α)?", "id": "Peluruhan amplitudo per satuan panjang." },
  { "en": "Apa itu 'medium merugi' (lossy)?", "id": "Medium yang menyerap energi gelombang." },
  { "en": "Apa itu 'sudut Brewster'?", "id": "Sudut di mana tidak ada pantulan." },
  { "en": "Apa itu 'pemantulan internal total'?", "id": "Pemantulan sempurna di dalam medium." },
  { "en": "Apa itu 'mode TEM'?", "id": "Medan E dan B transversal." },
  { "en": "Apa itu 'mode TE'?", "id": "Medan E transversal, B tidak." },
  { "en": "Apa itu 'mode TM'?", "id": "Medan B transversal, E tidak." },
  { "en": "Apa itu 'rongga resonator'?", "id": "Menyimpan energi EM pada frekuensi tertentu." },
  { "en": "Apa itu 'pencocokan impedansi'?", "id": "Menyesuaikan impedansi untuk transfer daya." },
  { "en": "Apa itu 'Diagram Smith'?", "id": "Alat bantu analisis impedansi." },
  { "en": "Apa itu 'pola radiasi' antena?", "id": "Pola pancaran energi dari antena." },
  { "en": "Apa itu 'resistansi radiasi'?", "id": "Resistansi fiktif mewakili daya radiasi." },
  { "en": "Apa itu 'Persamaan Laplace'?", "id": "Del kuadrat V sama dengan nol." },
  { "en": "Apa itu 'Persamaan Poisson'?", "id": "Del kuadrat V sama dengan -rho/epsilon." },
  { "en": "Apa itu 'momen dipol listrik'?", "id": "Ukuran kekuatan dan orientasi dipol." },
  { "en": "Apa itu 'momen dipol magnetik'?", "id": "Ukuran kekuatan magnetik suatu loop." },
  { "en": "Apa itu 'energi medan listrik'?", "id": "Energi yang tersimpan di medan listrik." },
  { "en": "Apa itu 'energi medan magnet'?", "id": "Energi yang tersimpan di medan magnet." },
  { "en": "Apa itu 'efek Doppler'?", "id": "Perubahan frekuensi akibat gerakan relatif." },
  { "en": "Apa itu 'gelombang berdiri'?", "id": "Hasil interferensi gelombang datang dan pantul." },
  { "en": "Apa itu 'hamburan' (scattering)?", "id": "Penyebaran gelombang oleh suatu objek." },
  { "en": "Apa itu 'persamaan kontinuitas'?", "id": "Menyatakan hukum kekekalan muatan." },
  { "en": "Apa itu 'permitivitas kompleks'?", "id": "Untuk merepresentasikan medium yang merugi." },
  { "en": "Apa itu 'arus konduksi'?", "id": "Aliran muatan di dalam konduktor." },
  { "en": "Apa itu 'arus konveksi'?", "id": "Aliran muatan di ruang hampa." },
  { "en": "Apa itu 'sistem koordinat Kartesian'?", "id": "Sistem (x, y, z)." },
  { "en": "Apa itu 'sistem koordinat silinder'?", "id": "Sistem (ρ, φ, z)." },
  { "en": "Apa itu 'sistem koordinat bola'?", "id": "Sistem (r, θ, φ)." },
  { "en": "Apa itu 'gradien'?", "id": "Operasi del pada fungsi skalar." },
  { "en": "Apa itu 'divergensi'?", "id": "Operasi del titik (dot product) dengan vektor." },
  { "en": "Apa itu 'curl'?", "id": "Operasi del silang (cross product) dengan vektor." },
  { "en": "Apa itu 'Laplacian'?", "id": "Divergensi dari gradien." },
  { "en": "Apa itu 'Teorema Divergensi'?", "id": "Menghubungkan integral permukaan dengan volume." },
  { "en": "Apa itu 'Teorema Stokes'?", "id": "Menghubungkan integral garis dengan permukaan." },
  { "en": "Apa itu 'muatan bayangan'?", "id": "Muatan fiktif untuk metode bayangan." },
  { "en": "Apa itu 'polarisasi eliptik'?", "id": "Bentuk polarisasi yang paling umum." },
  { "en": "Apa itu 'koefisien refleksi'?", "id": "Rasio gelombang pantul dan datang." },
  { "en": "Apa itu 'koefisien transmisi'?", "id": "Rasio gelombang transmisi dan datang." },
  { "en": "Apa itu 'antena Yagi-Uda'?", "id": "Antena direktif untuk TV." },
  { "en": "Apa itu 'antena parabola'?", "id": "Antena gain tinggi dengan reflektor." },
  { "en": "Apa itu 'parameter S'?", "id": "Parameter hamburan untuk jaringan RF." },
  { "en": "Apa itu 'medan quasistatik'?", "id": "Medan berubah lambat, radiasi diabaikan." },
  { "en": "Apa itu 'Hukum Faraday' dalam bentuk titik?", "id": "Curl E sama dengan -turunan B." },
  { "en": "Apa itu 'Hukum Ampere-Maxwell' bentuk titik?", "id": "Curl H sama dengan J + turunan D." },
  { "en": "Apa itu 'persamaan gelombang Helmholtz'?", "id": "Persamaan gelombang dalam domain frekuensi." },
  { "en": "Apa itu 'kerapatan energi listrik'?", "id": "Energi listrik per satuan volume." },
  { "en": "Apa itu 'kerapatan energi magnetik'?", "id": "Energi magnetik per satuan volume." },
  { "en": "Apa itu 'sumber arus dependen'?", "id": "Sumber arus yang nilainya dependen." },
  { "en": "Apa itu 'sumber tegangan dependen'?", "id": "Sumber tegangan yang nilainya dependen." },
  { "en": "Apa itu 'bahan diamagnetik'?", "id": "Bahan yang sedikit menolak medan magnet." },
  { "en": "Apa itu 'bahan paramagnetik'?", "id": "Bahan yang sedikit tertarik medan magnet." },
  { "en": "Apa itu 'arus eddy'?", "id": "Arus sirkulasi yang terinduksi di konduktor." },
  { "en": "Apa itu 'medan solenoidal'?", "id": "Medan yang divergensinya nol." },
  { "en": "Apa itu 'medan konservatif'?", "id": "Medan yang curl-nya nol." },
  { "en": "Apa itu 'kapasitansi per satuan panjang'?", "id": "Parameter C untuk saluran transmisi." },
  { "en": "Apa itu 'induktansi per satuan panjang'?", "id": "Parameter L untuk saluran transmisi." },
  { "en": "Apa itu 'resistansi per satuan panjang'?", "id": "Parameter R untuk saluran transmisi." },
  { "en": "Apa itu 'konduktansi per satuan panjang'?", "id": "Parameter G untuk saluran transmisi." },
  { "en": "Apa itu 'daya rata-rata' Poynting?", "id": "Aliran daya rata-rata per luas." },
  { "en": "Apa itu 'potensial retardasi'?", "id": "Potensial yang memperhitungkan waktu rambat terbatas." },
  { "en": "Mengapa 'potensial retardasi' penting?", "id": "Karena kecepatan cahaya tidak tak hingga." },
  { "en": "Apa itu 'gauge' dalam elektromagnetisme?", "id": "Pilihan matematis untuk mendefinisikan potensial." },
  { "en": "Apa itu 'transformasi gauge'?", "id": "Mengubah gauge tanpa mengubah medan E/B." },
  { "en": "Sebutkan dua 'gauge' yang umum?", "id": "Lorenz gauge dan Coulomb gauge." },
  { "en": "Apa itu 'potensial Liénard–Wiechert'?", "id": "Potensial dari satu muatan titik bergerak." },
  { "en": "Apa itu 'radiasi sinkrotron'?", "id": "Radiasi dari muatan yang bergerak melingkar cepat." },
  { "en": "Apa itu 'radiasi Bremsstrahlung'?", "id": "Radiasi dari muatan yang diperlambat." },
  { "en": "Apa itu 'hamburan Thomson'?", "id": "Hamburan gelombang EM oleh elektron bebas." },
  { "en": "Apa itu 'hamburan Compton'?", "id": "Hamburan foton yang menunjukkan sifat partikel." },
  { "en": "Apa itu 'hamburan Rayleigh'?", "id": "Hamburan oleh partikel yang lebih kecil dari λ." },
  { "en": "Mengapa langit berwarna biru?", "id": "Karena hamburan Rayleigh cahaya matahari." },
  { "en": "Apa itu 'hamburan Mie'?", "id": "Hamburan oleh partikel seukuran panjang gelombang." },
  { "en": "Mengapa awan berwarna putih?", "id": "Karena hamburan Mie oleh tetesan air." },
  { "en": "Apa itu 'tensor tegangan Maxwell'?", "id": "Mendeskripsikan momentum dan gaya dalam medan EM." },
  { "en": "Apa itu 'momentum elektromagnetik'?", "id": "Momentum yang disimpan dalam medan EM." },
  { "en": "Apa itu 'tekanan radiasi'?", "id": "Tekanan yang diberikan oleh gelombang EM." },
  { "en": "Apa itu 'layar surya' (solar sail)?", "id": "Memanfaatkan tekanan radiasi untuk mendorong wahana." },
  { "en": "Apa itu 'resonator dielektrik'?", "id": "Objek dielektrik yang beresonansi pada frekuensi mikro." },
  { "en": "Apa itu 'metamaterial'?", "id": "Bahan buatan dengan sifat EM tak biasa." },
  { "en": "Apa itu 'indeks bias negatif'?", "id": "Sifat metamaterial yang membelokkan cahaya secara negatif." },
  { "en": "Aplikasi potensial 'indeks bias negatif'?", "id": "Lensa sempurna dan jubah tembus pandang." },
  { "en": "Apa itu 'osilasi plasma'?", "id": "Osilasi kolektif dari elektron dalam plasma." },
  { "en": "Apa itu 'frekuensi plasma'?", "id": "Frekuensi alami dari osilasi plasma." },
  { "en": "Apa itu 'efek Cherenkov'?", "id": "Radiasi EM saat partikel lewati medium lebih cepat cahaya." },
  { "en": "Apa itu 'bahan anisotropik'?", "id": "Sifat bahan bergantung pada arah." },
  { "en": "Contoh bahan anisotropik?", "id": "Kristal kalsit atau bahan ferit." },
  { "en": "Apa itu 'tensor permitivitas'?", "id": "Permitivitas untuk bahan anisotropik." },
  { "en": "Apa itu 'efek Faraday' (rotasi Faraday)?", "id": "Rotasi polarisasi akibat medan magnet." },
  { "en": "Apa itu 'efek Kerr'?", "id": "Perubahan indeks bias akibat medan listrik." },
  { "en": "Apa itu 'efek Pockels'?", "id": "Efek Kerr yang linier pada kristal." },
  { "en": "Apa itu 'optik non-linier'?", "id": "Studi interaksi cahaya intens dengan materi." },
  { "en": "Apa itu 'pembangkitan harmonisa kedua' (SHG)?", "id": "Mengubah dua foton menjadi satu foton 2x energi." },
  { "en": "Apa itu 'serat optik'?", "id": "Pemandu gelombang untuk sinyal cahaya." },
  { "en": "Prinsip kerja serat optik?", "id": "Berdasarkan pemantulan internal total." },
  { "en": "Apa itu 'mode' dalam serat optik?", "id": "Pola propagasi cahaya yang diizinkan." },
  { "en": "Apa itu 'serat mode-tunggal'?", "id": "Serat yang hanya mendukung satu mode." },
  { "en": "Apa itu 'serat mode-jamak'?", "id": "Serat yang mendukung banyak mode." },
  { "en": "Apa itu 'dispersi kromatik'?", "id": "Kecepatan grup bergantung pada panjang gelombang." },
  { "en": "Apa itu 'atenuasi' dalam serat optik?", "id": "Pelemahan sinyal cahaya di dalam serat." },
  { "en": "Apa itu 'jendela transmisi'?", "id": "Rentang panjang gelombang dengan atenuasi rendah." },
  { "en": "Apa itu 'soliton'?", "id": "Pulsa yang menjaga bentuknya saat merambat." },
  { "en": "Apa itu 'laser'?", "id": "Sumber cahaya koheren dan monokromatik." },
  { "en": "Apa kepanjangan dari 'laser'?", "id": "Light Amplification by Stimulated Emission of Radiation." },
  { "en": "Apa itu 'emisi terstimulasi'?", "id": "Proses dasar untuk penguatan cahaya." },
  { "en": "Apa itu 'inversi populasi'?", "id": "Kondisi yang diperlukan untuk kerja laser." },
  { "en": "Apa itu 'cahaya koheren'?", "id": "Semua foton memiliki fasa yang sama." },
  { "en": "Apa itu 'cahaya monokromatik'?", "id": "Cahaya yang terdiri dari satu panjang gelombang." },
  { "en": "Apa itu 'holografi'?", "id": "Teknik merekam dan merekonstruksi citra 3D." },
  { "en": "Apa itu 'ruang anechoic'?", "id": "Ruangan yang dirancang menyerap gelombang EM." },
  { "en": "Apa itu 'bahan penyerap radar' (RAM)?", "id": "Material untuk menyerap energi gelombang mikro." },
  { "en": "Apa itu 'pesawat siluman' (stealth)?", "id": "Dirancang untuk memiliki penampang radar kecil." },
  { "en": "Apa itu 'penampang lintang radar' (RCS)?", "id": "Ukuran seberapa 'terlihat' target oleh radar." },
  { "en": "Apa itu 'efek Aharonov-Bohm'?", "id": "Efek kuantum potensial EM pada partikel." },
  { "en": "Apa itu 'monopole magnetik'?", "id": "Partikel hipotetis dengan satu kutub magnet." },
  { "en": "Apakah monopole magnetik pernah ditemukan?", "id": "Tidak, belum pernah terbukti secara eksperimental." },
  { "en": "Apa itu 'elektrodinamika kuantum' (QED)?", "id": "Teori kuantum dari medan elektromagnetik." },
  { "en": "Apa itu 'foton'?", "id": "Kuantum atau partikel dari medan EM." },
  { "en": "Apa itu 'foton virtual'?", "id": "Partikel pembawa gaya elektromagnetik." },
  { "en": "Apa itu 'dualitas gelombang-partikel'?", "id": "Cahaya bisa bersifat gelombang dan partikel." },
  { "en": "Apa itu 'efek fotolistrik'?", "id": "Elektron lepas dari logam akibat cahaya." },
  { "en": "Apa itu 'pasangan elektron-positron'?", "id": "Penciptaan partikel dari energi foton." },
  { "en": "Apa itu 'anihilasi'?", "id": "Elektron dan positron bertemu menghasilkan foton." },
  { "en": "Apa itu 'ruang bebas' (free space)?", "id": "Vakum ideal, medium tanpa materi." },
  { "en": "Apa itu 'konduktor listrik sempurna' (PEC)?", "id": "Konduktor ideal dengan konduktivitas tak hingga." },
  { "en": "Medan E di dalam PEC?", "id": "Medan listrik di dalamnya selalu nol." },
  { "en": "Medan B tangensial di permukaan PEC?", "id": "Medan B tangensial sama dengan nol." },
  { "en": "Apa itu 'konduktor magnetik sempurna' (PMC)?", "id": "Bahan hipotetis dual dari PEC." },
  { "en": "Apa itu 'kiralitas' dalam EM?", "id": "Sifat medium yang merespon berbeda pada polarisasi." },
  { "en": "Apa itu 'antena loop'?", "id": "Antena berbentuk loop atau kumparan." },
  { "en": "Apa itu 'antena patch'?", "id": "Antena datar yang dicetak pada PCB." },
  { "en": "Apa itu 'antena horn'?", "id": "Antena berbentuk corong untuk gelombang mikro." },
  { "en": "Apa itu 'lensa dielektrik'?", "id": "Lensa untuk memfokuskan gelombang mikro." },
  { "en": "Apa itu 'radome'?", "id": "Selubung pelindung antena yang transparan." },
  { "en": "Apa itu 'near-field communication' (NFC)?", "id": "Komunikasi nirkabel jarak sangat dekat." },
  { "en": "Prinsip kerja NFC?", "id": "Berdasarkan kopling induktif medan dekat." },
  { "en": "Apa itu 'RFID (Radio-Frequency Identification)'?", "id": "Identifikasi menggunakan tag dan pembaca nirkabel." },
  { "en": "Apa itu 'backscatter'?", "id": "Prinsip tag RFID pasif memantulkan sinyal." },
  { "en": "Apa itu 'interferometer'?", "id": "Alat yang menggunakan interferensi untuk pengukuran." },
  { "en": "Contoh interferometer?", "id": "Interferometer Michelson-Morley." },
  { "en": "Apa itu 'tomografi'?", "id": "Teknik pencitraan penampang lintang." },
  { "en": "Apa itu 'tomografi impedansi listrik'?", "id": "Pencitraan berdasarkan konduktivitas listrik." },
  { "en": "Apa itu 'magnetometer'?", "id": "Alat untuk mengukur kekuatan medan magnet." },
  { "en": "Apa itu 'arus eddy'?", "id": "Arus induksi melingkar di dalam konduktor." },
  { "en": "Aplikasi arus eddy?", "id": "Pengereman magnetik dan pemanasan induksi." },
  { "en": "Apa itu 'pengereman magnetik'?", "id": "Melambatkan gerakan menggunakan arus eddy." },
  { "en": "Apa itu 'persamaan kontinuitas'?", "id": "Menyatakan hukum kekekalan muatan." },
  { "en": "Apa itu 'gaya elektromotif'?", "id": "Nama lain untuk GGL." },
  { "en": "Apa itu 'gelombang evanesen'?", "id": "Gelombang yang meluruh secara eksponensial." },
  { "en": "Di mana gelombang evanesen terjadi?", "id": "Pada pemantulan internal total." },
  { "en": "Apa itu 'terowongan kuantum'?", "id": "Analogi kuantum dari gelombang evanesen." },
  { "en": "Apa itu 'sirkulator'?", "id": "Perangkat tiga-port non-resiprokal." },
  { "en": "Apa itu 'isolator' (perangkat RF)?", "id": "Perangkat dua-port yang hanya melewatkan satu arah." },
  { "en": "Apa itu 'duplekser'?", "id": "Memungkinkan antena dipakai mengirim dan menerima." },
  { "en": "Apa itu 'FEM (Finite Element Method)'?", "id": "Metode numerik untuk menyelesaikan persamaan Maxwell." },
  { "en": "Apa itu 'FDTD (Finite-Difference Time-Domain)'?", "id": "Metode numerik lain untuk simulasi EM." },
  { "en": "Apa itu 'MoM (Method of Moments)'?", "id": "Metode numerik untuk masalah radiasi/hamburan." },
  { "en": "Siapa yang merumuskan hukum gaya antar muatan?", "id": "Charles-Augustin de Coulomb." },
  { "en": "Siapa yang mengusulkan konsep medan listrik?", "id": "Michael Faraday mengusulkan konsep medan." },
  { "en": "Siapa yang menemukan induksi elektromagnetik?", "id": "Michael Faraday menemukan induksi." },
  { "en": "Siapa yang menyatukan teori EM secara matematis?", "id": "James Clerk Maxwell." },
  { "en": "Siapa yang pertama membuktikan gelombang radio?", "id": "Heinrich Hertz membuktikannya secara eksperimental." },
  { "en": "Apa itu 'vektor normal' permukaan?", "id": "Vektor yang tegak lurus terhadap permukaan." },
  { "en": "Apa itu 'integral permukaan'?", "id": "Integral atas suatu permukaan dua dimensi." },
  { "en": "Apa itu 'integral garis'?", "id": "Integral di sepanjang suatu kurva." },
  { "en": "Apa makna fisis divergensi D?", "id": "Kerapatan sumber muatan listrik (ρv)." },
  { "en": "Apa makna fisis curl E?", "id": "Laju perubahan medan magnet (Hukum Faraday)." },
  { "en": "Apa itu 'gaya ikat' (binding force)?", "id": "Gaya yang menahan elektron pada atom." },
  { "en": "Apa itu 'elektron bebas'?", "id": "Elektron yang tidak terikat pada atom." },
  { "en": "Apa itu 'mobilitas' pembawa muatan (μ)?", "id": "Kecepatan hanyut per satuan medan listrik." },
  { "en": "Apa itu 'kecepatan hanyut' (drift velocity)?", "id": "Kecepatan rata-rata elektron dalam konduktor." },
  { "en": "Apa itu 'arus saturasi' pada dioda?", "id": "Arus bocor kecil saat bias mundur." },
  { "en": "Apa itu 'efek piezoelektrik'?", "id": "Tekanan mekanis menghasilkan tegangan listrik." },
  { "en": "Aplikasi efek piezoelektrik?", "id": "Sensor tekanan, mikrofon, pemantik api." },
  { "en": "Apa itu 'efek piroelektrik'?", "id": "Perubahan suhu menghasilkan tegangan listrik." },
  { "en": "Aplikasi efek piroelektrik?", "id": "Sensor gerak pasif inframerah (PIR)." },
  { "en": "Apa itu 'bahan feroelektrik'?", "id": "Bahan dengan polarisasi spontan yang bisa dibalik." },
  { "en": "Apa itu 'kurva histeresis' feroelektrik?", "id": "Plot D versus E." },
  { "en": "Apa itu 'relaksasi dielektrik'?", "id": "Waktu tunda polarisasi dielektrik." },
  { "en": "Apa itu 'permitivitas kompleks'?", "id": "Merepresentasikan rugi-rugi dalam dielektrik." },
  { "en": "Bagian imajiner permitivitas menandakan apa?", "id": "Menandakan rugi-rugi dielektrik." },
  { "en": "Apa itu 'dinding domain' (domain wall)?", "id": "Batas antara domain magnetik." },
  { "en": "Apa itu 'efek Barkhausen'?", "id": "Lonjakan diskrit saat magnetisasi berubah." },
  { "en": "Apa itu 'anisotropi magnetik'?", "id": "Sifat magnetik bergantung pada arah kristal." },
  { "en": "Apa itu 'sumbu mudah' (easy axis)?", "id": "Arah di mana magnetisasi paling mudah." },
  { "en": "Apa itu 'magnetostriksi'?", "id": "Perubahan bentuk bahan saat dimagnetisasi." },
  { "en": "Apa itu 'bahan antiferomagnetik'?", "id": "Momen magnetik bertetangga saling berlawanan." },
  { "en": "Apa itu 'bahan ferrimagnetik' (ferit)?", "id": "Momen berlawanan tapi tidak sama besar." },
  { "en": "Kelebihan bahan ferit?", "id": "Resistivitas tinggi, rugi arus eddy rendah." },
  { "en": "Apa itu 'suhu Curie'?", "id": "Suhu di atas mana feromagnetik hilang." },
  { "en": "Apa itu 'medan demagnetisasi'?", "id": "Medan internal yang melawan magnetisasi." },
  { "en": "Apa itu 'medan koersif'?", "id": "Medan balik untuk menghilangkan sisa magnet." },
  { "en": "Apa itu 'remanensi'?", "id": "Sisa magnetisasi saat medan H nol." },
  { "en": "Apa itu 'produk energi' (BH)max?", "id": "Ukuran kekuatan sebuah magnet permanen." },
  { "en": "Apa itu 'saturasi' magnetik?", "id": "Kondisi magnetisasi maksimum telah tercapai." },
  { "en": "Apa itu 'arus permukaan ekuivalen'?", "id": "Arus fiktif di permukaan bahan magnet." },
  { "en": "Apa itu 'muatan magnetik ekuivalen'?", "id": "Muatan fiktif di ujung bahan magnet." },
  { "en": "Apa itu 'elektromagnet'?", "id": "Magnet yang dibuat dengan arus listrik." },
  { "en": "Bagaimana cara kerja bel listrik?", "id": "Menggunakan prinsip elektromagnet." },
  { "en": "Bagaimana cara kerja relai?", "id": "Elektromagnet mengoperasikan saklar mekanis." },
  { "en": "Apa itu 'gaya gerak balik' (back EMF)?", "id": "Tegangan terinduksi pada motor yang berputar." },
  { "en": "Apa itu 'generator homopolar'?", "id": "Generator DC sederhana (cakram Faraday)." },
  { "en": "Apa itu 'persamaan gelombang Helmholtz'?", "id": "Persamaan gelombang dalam domain frekuensi." },
  { "en": "Apa itu 'bilangan gelombang' (k)?", "id": "Besarnya 2π dibagi panjang gelombang." },
  { "en": "Apa itu 'muka gelombang' (wavefront)?", "id": "Permukaan dengan fasa yang konstan." },
  { "en": "Apa itu 'tekanan radiasi'?", "id": "Gaya yang diberikan gelombang EM pada permukaan." },
  { "en": "Apa itu 'momentum' gelombang EM?", "id": "Gelombang EM membawa momentum." },
  { "en": "Apa itu 'vektor gelombang' (k)?", "id": "Vektor yang menunjukkan arah propagasi." },
  { "en": "Apa itu 'ruang-k' (k-space)?", "id": "Ruang yang direpresentasikan oleh vektor gelombang." },
  { "en": "Apa itu 'prinsip superposisi'?", "id": "Medan total adalah jumlah vektor setiap medan." },
  { "en": "Apa itu 'percikan busur' (arcing)?", "id": "Pelepasan muatan listrik melalui gas." },
  { "en": "Apa itu 'peluahan korona'?", "id": "Pelepasan muatan dari konduktor tajam." },
  { "en": "Apa itu 'ionosfer'?", "id": "Lapisan atmosfer terionisasi oleh radiasi matahari." },
  { "en": "Fungsi ionosfer bagi gelombang radio?", "id": "Memantulkan gelombang radio frekuensi rendah." },
  { "en": "Apa itu 'gelombang langit' (skywave)?", "id": "Propagasi radio yang dipantulkan ionosfer." },
  { "en": "Apa itu 'gelombang tanah' (groundwave)?", "id": "Propagasi radio yang mengikuti permukaan bumi." },
  { "en": "Apa itu 'fading'?", "id": "Fluktuasi kekuatan sinyal yang diterima." },
  { "en": "Apa itu 'lintasan ganda' (multipath)?", "id": "Sinyal diterima dari beberapa lintasan berbeda." },
  { "en": "Apa itu 'jendela atmosfer'?", "id": "Rentang frekuensi yang bisa menembus atmosfer." },
  { "en": "Apa itu 'radiasi benda hitam'?", "id": "Radiasi EM dari objek berdasarkan suhunya." },
  { "en": "Apa itu 'hukum Stefan-Boltzmann'?", "id": "Total daya radiasi sebanding T pangkat empat." },
  { "en": "Apa itu 'hukum pergeseran Wien'?", "id": "Panjang gelombang puncak berbanding terbalik suhu." },
  { "en": "Apa itu 'bencana ultraviolet'?", "id": "Masalah teori klasik pada radiasi benda hitam." },
  { "en": "Siapa yang menyelesaikan 'bencana ultraviolet'?", "id": "Max Planck dengan hipotesis kuantum." },
  { "en": "Apa itu 'kuanta'?", "id": "Paket energi diskrit." },
  { "en": "Apa itu 'medan dekat reaktif'?", "id": "Bagian medan dekat yang menyimpan energi." },
  { "en": "Apa itu 'medan dekat radiatif'?", "id": "Bagian medan dekat yang meradiasi." },
  { "en": "Apa itu 'zona Fresnel'?", "id": "Daerah di antara medan dekat dan jauh." },
  { "en": "Apa itu 'apertur efektif' antena?", "id": "Area efektif antena untuk menangkap daya." },
  { "en": "Hubungan gain dan apertur efektif?", "id": "Keduanya saling sebanding." },
  { "en": "Apa itu 'suhu derau' (noise temperature) antena?", "id": "Ukuran noise yang diterima antena." },
  { "en": "Apa itu 'antena larik berfasa' (phased array)?", "id": "Array yang arah pancarannya dikontrol elektronik." },
  { "en": "Bagaimana cara kerja 'phased array'?", "id": "Dengan mengubah fasa sinyal setiap elemen." },
  { "en": "Apa itu 'beamforming'?", "id": "Proses mengarahkan pancaran sinyal." },
  { "en": "Apa itu 'antena cerdas' (smart antenna)?", "id": "Antena yang bisa beradaptasi dengan lingkungan." },
  { "en": "Apa itu 'MIMO'?", "id": "Multiple-Input Multiple-Output." },
  { "en": "Fungsi MIMO dalam komunikasi?", "id": "Meningkatkan kapasitas dan keandalan data." },
  { "en": "Apa itu 'polarisasi silang' (cross-polarization)?", "id": "Komponen polarisasi yang tidak diinginkan." },
  { "en": "Apa itu 'diskriminasi polarisasi silang'?", "id": "Kemampuan antena menolak sinyal polarisasi silang." },
  { "en": "Apa itu 'transformasi relativistik' medan?", "id": "Bagaimana E dan B berubah antar kerangka acuan." },
  { "en": "Medan listrik bisa tampak sebagai medan magnet?", "id": "Ya, bagi pengamat yang bergerak." },
  { "en": "Apa itu 'tensor medan elektromagnetik'?", "id": "Representasi matematis medan EM dalam relativitas." },
  { "en": "Apa itu 'invarian' relativistik?", "id": "Besaran yang nilainya sama di semua kerangka." },
  { "en": "Contoh invarian EM?", "id": "E dot B, dan E² - c²B²." },
  { "en": "Apa itu 'teori Kalutza-Klein'?", "id": "Upaya menyatukan gravitasi dan elektromagnetisme." },
  { "en": "Apa itu 'elektromagnetisme komputasi' (CEM)?", "id": "Menyelesaikan masalah EM dengan komputer." },
  { "en": "Apa itu 'kondisi batas periodik'?", "id": "Syarat batas untuk mensimulasikan struktur periodik." },
  { "en": "Apa itu 'kondisi batas menyerap'?", "id": "Syarat batas untuk mensimulasikan ruang tak terbatas." },
  { "en": "Contoh kondisi batas menyerap?", "id": "Perfectly Matched Layer (PML)." },
  { "en": "Apa itu 'EEG (Electroencephalography)'?", "id": "Mengukur medan listrik dari aktivitas otak." },
  { "en": "Apa itu 'MEG (Magnetoencephalography)'?", "id": "Mengukur medan magnet dari aktivitas otak." },
  { "en": "Medan mana yang lebih sulit diukur, EEG/MEG?", "id": "Medan magnet (MEG) jauh lebih lemah." },
  { "en": "Apa itu 'terapi diatermi'?", "id": "Pemanasan jaringan tubuh menggunakan gelombang EM." },
  { "en": "Apa itu 'ablasi frekuensi radio'?", "id": "Menghancurkan jaringan (misal tumor) dengan panas RF." },
  { "en": "Apa itu 'efek proksimitas' (proximity effect)?", "id": "Arus terdistribusi ulang karena konduktor lain." },
  { "en": "Apa itu 'arus eddy' pada transformator?", "id": "Arus sirkulasi yang menyebabkan rugi-rugi inti." },
  { "en": "Apa itu 'laminasi' pada inti besi?", "id": "Lapisan tipis untuk mengurangi arus eddy." },
  { "en": "Apa itu 'celah udara' (air gap) di inti?", "id": "Mencegah saturasi magnetik pada induktor." },
  { "en": "Apa itu 'faktor pengisian' (filling factor)?", "id": "Rasio volume lilitan terhadap volume inti." },
  { "en": "Apa itu 'medan sisa' (residual field)?", "id": "Medan magnet yang tersisa setelah H nol." },
  { "en": "Apa itu 'degaussing' atau 'demagnetisasi'?", "id": "Proses menghilangkan sisa medan magnet." },
  { "en": "Bagaimana cara melakukan 'degaussing'?", "id": "Dengan medan AC yang amplitudonya menurun." },
  { "en": "Apa itu 'siklotron'?", "id": "Akselerator partikel yang menggunakan medan magnet." },
  { "en": "Apa itu 'frekuensi siklotron'?", "id": "Frekuensi putaran partikel dalam siklotron." },
  { "en": "Apa itu 'spektrometer massa'?", "id": "Memisahkan ion berdasarkan rasio massa/muatan." },
  { "en": "Apa itu 'motor homopolar'?", "id": "Motor DC sederhana tanpa komutator." },
  { "en": "Apa itu 'generator MHD'?", "id": "Membangkitkan listrik dari plasma lewat medan B." },
  { "en": "Apa itu 'efek Zeeman'?", "id": "Pemisahan garis spektrum akibat medan magnet." },
  { "en": "Apa itu 'efek Stark'?", "id": "Pemisahan garis spektrum akibat medan listrik." },
  { "en": "Apa itu 'presesi Larmor'?", "id": "Presesi momen magnetik di sekitar medan B." },
  { "en": "Apa itu 'resonansi paramagnetik elektron' (EPR)?", "id": "Studi materi menggunakan absorpsi gelombang mikro." },
  { "en": "Apa itu 'elektroforesis'?", "id": "Gerakan partikel bermuatan dalam medan listrik." },
  { "en": "Apa itu 'presipitator elektrostatik'?", "id": "Membersihkan polusi udara menggunakan medan E." },
  { "en": "Apa itu 'penyemprotan elektrostatik'?", "id": "Pengecatan efisien menggunakan muatan statis." },
  { "en": "Apa itu 'lensa elektrostatik'?", "id": "Memfokuskan berkas partikel bermuatan." },
  { "en": "Apa itu 'lensa magnetik'?", "id": "Memfokuskan berkas partikel menggunakan medan B." },
  { "en": "Di mana lensa magnetik digunakan?", "id": "Pada mikroskop elektron." },
  { "en": "Apa itu 'gelombang kejut' (shock wave)?", "id": "Gelombang yang merambat lebih cepat dari suara." },
  { "en": "Apa itu 'gelombang mikro kosmik' (CMB)?", "id": "Sisa radiasi dari Big Bang." },
  { "en": "Apa itu 'pergeseran merah' (redshift)?", "id": "Penurunan frekuensi cahaya dari objek menjauh." },
  { "en": "Apa itu 'pergeseran biru' (blueshift)?", "id": "Kenaikan frekuensi cahaya dari objek mendekat." },
  { "en": "Apa itu 'lensa gravitasi'?", "id": "Pembelokan cahaya oleh gravitasi benda masif." },
  { "en": "Apa itu 'lubang hitam'?", "id": "Objek dengan gravitasi sangat kuat." },
  { "en": "Apa itu 'horizon peristiwa'?", "id": "Batas di mana cahaya tak bisa lolos." },
  { "en": "Apa itu 'radiasi Hawking'?", "id": "Radiasi termal yang dipancarkan lubang hitam." },
  { "en": "Apa itu 'sabuk radiasi Van Allen'?", "id": "Zona partikel bermuatan di sekitar Bumi." },
  { "en": "Apa itu 'angin surya' (solar wind)?", "id": "Aliran partikel bermuatan dari Matahari." },
  { "en": "Apa itu 'aurora' (cahaya utara/selatan)?", "id": "Interaksi angin surya dengan magnetosfer." },
  { "en": "Apa itu 'badai geomagnetik'?", "id": "Gangguan besar pada magnetosfer Bumi." },
  { "en": "Apa itu 'resonansi Schumann'?", "id": "Resonansi EM global antara permukaan Bumi-ionosfer." },
  { "en": "Apa itu 'mode TEM' pada kabel koaksial?", "id": "Mode propagasi utama di kabel koaksial." },
  { "en": "Apa itu 'faktor kecepatan' (velocity factor)?", "id": "Rasio kecepatan di kabel terhadap kecepatan cahaya." },
  { "en": "Apa itu 'dielektrik' kabel koaksial?", "id": "Isolator antara konduktor dalam dan luar." },
  { "en": "Apa itu 'pelindung' (shield) pada kabel?", "id": "Melindungi sinyal dari interferensi eksternal." },
  { "en": "Apa itu 'kabel pasangan terpilin' (twisted pair)?", "id": "Dua kawat dipilin untuk mengurangi interferensi." },
  { "en": "Apa itu 'kabel UTP'?", "id": "Unshielded Twisted Pair." },
  { "en": "Apa itu 'kabel STP'?", "id": "Shielded Twisted Pair." },
  { "en": "Apa itu 'crosstalk'?", "id": "Interferensi antara kabel yang berdekatan." },
  { "en": "Apa itu 'konektor BNC'?", "id": "Konektor bayonet untuk sinyal RF." },
  { "en": "Apa itu 'konektor TNC'?", "id": "Versi ulir dari konektor BNC." },
  { "en": "Apa itu 'konektor SMA'?", "id": "Konektor ulir kecil untuk frekuensi tinggi." },
  { "en": "Apa itu 'konektor N'?", "id": "Konektor ulir besar untuk daya tinggi." },
  { "en": "Apa itu 'pemandu gelombang celah' (slotline)?", "id": "Jenis pemandu gelombang planar." },
  { "en": "Apa itu 'pemandu gelombang koplanar' (CPW)?", "id": "Pemandu gelombang planar dengan ground di sisi." },
  { "en": "Apa itu 'iris' pada pemandu gelombang?", "id": "Rintangan logam untuk membuat reaktansi." },
  { "en": "Apa itu 'sekrup penala' (tuning screw)?", "id": "Sekrup untuk mengubah impedansi waveguide." },
  { "en": "Apa itu 'sambungan putar' (rotary joint)?", "id": "Menghubungkan waveguide yang bisa berputar." },
  { "en": "Apa itu 'directional coupler'?", "id": "Mengambil sampel daya ke satu arah." },
  { "en": "Apa itu 'kopling' (coupling) pada coupler?", "id": "Ukuran daya yang disadap (dalam dB)." },
  { "en": "Apa itu 'direktivitas' (directivity) pada coupler?", "id": "Ukuran isolasi antara port." },
  { "en": "Apa itu 'isolasi' (isolation) pada coupler?", "id": "Ukuran total pemisahan daya." },
  { "en": "Apa itu 'pembagi daya' (power divider)?", "id": "Membagi sinyal input ke beberapa output." },
  { "en": "Apa itu 'penggabung daya' (power combiner)?", "id": "Menggabungkan beberapa sinyal menjadi satu." },
  { "en": "Apa itu 'pembagi Wilkinson'?", "id": "Jenis pembagi daya tiga-port." },
  { "en": "Apa itu 'hibrida kuadratur' (90° hybrid)?", "id": "Coupler dengan beda fasa 90°." },
  { "en": "Apa itu 'rat-race coupler' (180° hybrid)?", "id": "Coupler cincin dengan beda fasa 180°." },
  { "en": "Apa itu 'antena mikrostrip' (patch antenna)?", "id": "Antena datar yang dicetak pada PCB." },
  { "en": "Keuntungan antena patch?", "id": "Ringan, murah, dan mudah diintegrasikan." },
  { "en": "Kelemahan antena patch?", "id": "Bandwidth sempit dan efisiensi rendah." },
  { "en": "Apa itu 'antena fraktal'?", "id": "Antena yang menggunakan bentuk fraktal." },
  { "en": "Keuntungan antena fraktal?", "id": "Kompak dan bisa bekerja di banyak frekuensi." },
  { "en": "Apa itu 'antena Vivaldi'?", "id": "Antena 'tapered slot' untuk bandwidth lebar." },
  { "en": "Apa itu 'antena log-periodik'?", "id": "Antena direktif dengan bandwidth sangat lebar." },
  { "en": "Apa itu 'efek korona'?", "id": "Pelepasan muatan dari konduktor tegangan tinggi." },
  { "en": "Apa itu 'medan listrik statis'?", "id": "Medan E yang tidak berubah waktu." },
  { "en": "Apa itu 'medan magnet statis'?", "id": "Medan B yang tidak berubah waktu." },
  { "en": "Apa itu 'analisator jaringan vektor' (VNA)?", "id": "Mengukur parameter S (amplitudo dan fasa)." },
  { "en": "Apa itu 'analisator spektrum'?", "id": "Mengukur magnitudo sinyal di domain frekuensi." },
  { "en": "Apa itu 'daya isotropik teradiasi efektif' (EIRP)?", "id": "Daya total yang dipancarkan dari antena." },
  { "en": "Apa itu 'kerapatan daya'?", "id": "Daya per satuan luas (W/m²)." },
  { "en": "Apa itu 'intensitas radiasi'?", "id": "Daya per satuan sudut ruang (W/sr)." },
  { "en": "Apa itu 'sudut ruang' (solid angle)?", "id": "Sudut tiga dimensi." },
  { "en": "Apa satuan sudut ruang?", "id": "Steradian (sr) adalah satuannya." },
  { "en": "Apa itu 'hukum kuadrat terbalik'?", "id": "Intensitas berbanding terbalik kuadrat jarak." },
  { "en": "Apa itu 'propagasi garis pandang' (LoS)?", "id": "Propagasi di mana pemancar dan penerima terlihat." },
  { "en": "Apa itu 'zona Fresnel'?", "id": "Elipsoid di sekitar jalur LoS." },
  { "en": "Mengapa zona Fresnel harus bebas hambatan?", "id": "Untuk menghindari redaman sinyal." },
  { "en": "Apa itu 'redaman hujan' (rain attenuation)?", "id": "Pelemahan sinyal radio oleh hujan." },
  { "en": "Frekuensi mana yang paling terpengaruh hujan?", "id": "Frekuensi di atas 10 GHz." },
  { "en": "Apa itu 'sintilasi' (scintillation)?", "id": "Fluktuasi cepat akibat turbulensi atmosfer." },
  { "en": "Apa itu 'redaman atmosfer'?", "id": "Pelemahan sinyal oleh gas di atmosfer." },
  { "en": "Apa itu 'sirkuit terintegrasi fotonik' (PIC)?", "id": "Sirkuit optik yang terintegrasi pada chip." },
  { "en": "Apa itu 'elektro-optik'?", "id": "Studi interaksi antara cahaya dan medan E." },
  { "en": "Apa itu 'magneto-optik'?", "id": "Studi interaksi antara cahaya dan medan B." },
  { "en": "Apa itu 'modulator elektro-optik'?", "id": "Mengubah sinyal listrik menjadi sinyal optik." },
  { "en": "Apa itu 'fotodetektor'?", "id": "Mengubah sinyal optik menjadi sinyal listrik." },
  { "en": "Apa itu 'dioda PIN'?", "id": "Jenis fotodioda yang cepat dan efisien." },
  { "en": "Apa itu 'dioda avalanche' (APD)?", "id": "Fotodioda dengan penguatan internal." },
  { "en": "Apa itu 'derau tembakan' (shot noise)?", "id": "Derau akibat sifat diskrit dari elektron/foton." },
  { "en": "Apa itu 'derau termal' (Johnson noise)?", "id": "Derau akibat gerakan termal pembawa muatan." },
  { "en": "Beda utama antara medan E statis & terinduksi?", "id": "Medan E terinduksi memiliki curl tidak nol." },
  { "en": "Beda utama antara Hukum Ampere & Ampere-Maxwell?", "id": "Ampere-Maxwell menyertakan arus perpindahan." },
  { "en": "Apa syarat agar medan E bersifat konservatif?", "id": "Medan tersebut harus tidak berubah waktu." },
  { "en": "Apa makna fisis dari permitivitas (ε)?", "id": "Kemampuan medium menyimpan energi listrik." },
  { "en": "Apa makna fisis dari permeabilitas (μ)?", "id": "Kemampuan medium menyimpan energi magnetik." },
  { "en": "Apa itu 'elemen sirkuit terdistribusi'?", "id": "Saat R, L, C tidak bisa dipisahkan." },
  { "en": "Kapan elemen sirkuit dianggap terdistribusi?", "id": "Saat dimensi fisik sebanding panjang gelombang." },
  { "en": "Apa itu 'elemen sirkuit tergumpal' (lumped)?", "id": "R, L, C dianggap ada di satu titik." },
  { "en": "Batas frekuensi untuk analisis sirkuit tergumpal?", "id": "Saat dimensi << panjang gelombang." },
  { "en": "Apa itu 'persamaan telegraf'?", "id": "Persamaan gelombang untuk saluran transmisi." },
  { "en": "Apa itu 'saluran transmisi tanpa distorsi'?", "id": "Saluran di mana bentuk pulsa terjaga." },
  { "en": "Syarat saluran tanpa distorsi?", "id": "Rasio R/L sama dengan G/C." },
  { "en": "Apa itu 'atenuasi'?", "id": "Pelemahan amplitudo gelombang saat merambat." },
  { "en": "Apa penyebab atenuasi di kabel koaksial?", "id": "Resistansi konduktor dan rugi-rugi dielektrik." },
  { "en": "Apa itu 'dispersi'?", "id": "Kecepatan fasa bergantung pada frekuensi." },
  { "en": "Apa akibat dari dispersi pada pulsa?", "id": "Menyebabkan pulsa melebar dan terdistorsi." },
  { "en": "Apa itu 'dispersi material'?", "id": "Dispersi yang disebabkan oleh sifat material." },
  { "en": "Apa itu 'dispersi pemandu gelombang'?", "id": "Dispersi akibat geometri pemandu gelombang." },
  { "en": "Apa itu 'konstanta dielektrik'?", "id": "Nama lain untuk permitivitas relatif." },
  { "en": "Apa itu 'faktor rugi' (loss factor)?", "id": "Bagian imajiner dari permitivitas kompleks." },
  { "en": "Apa itu 'daya disipasi'?", "id": "Energi yang diubah menjadi panas." },
  { "en": "Apa itu 'efek proksimitas' pada konduktor?", "id": "Arus terdistribusi ulang akibat medan kawat lain." },
  { "en": "Bagaimana cara mengurangi 'efek proksimitas'?", "id": "Menggunakan kawat Litz." },
  { "en": "Apa itu 'kawat Litz'?", "id": "Kawat terpilin yang terisolasi individual." },
  { "en": "Apa itu 'potensial skalar'?", "id": "Fungsi skalar yang gradiennya adalah medan." },
  { "en": "Apa itu 'potensial vektor'?", "id": "Medan vektor yang curl-nya adalah medan lain." },
  { "en": "Apakah potensial vektor A unik?", "id": "Tidak, bisa diubah dengan transformasi gauge." },
  { "en": "Apa itu 'ruang bebas' (free space)?", "id": "Vakum ideal tanpa muatan atau arus." },
  { "en": "Apa itu 'sumber non-ide'?", "id": "Sumber dengan resistansi internal." },
  { "en": "Apa itu 'daya spesifik terabsorpsi' (SAR)?", "id": "Ukuran penyerapan energi RF oleh tubuh." },
  { "en": "Mengapa nilai SAR pada ponsel penting?", "id": "Untuk keamanan dan batas paparan radiasi." },
  { "en": "Apa itu 'kesetimbangan termal'?", "id": "Kondisi di mana suhu tidak berubah." },
  { "en": "Apa itu 'radiasi termal'?", "id": "Radiasi EM yang dipancarkan akibat suhu." },
  { "en": "Apa itu 'benda hitam'?", "id": "Objek ideal yang menyerap semua radiasi." },
  { "en": "Apa itu 'emisivitas'?", "id": "Rasio radiasi objek terhadap benda hitam." },
  { "en": "Apa itu 'Hukum Kirchhoff' untuk radiasi?", "id": "Emisivitas sama dengan absorptivitas." },
  { "en": "Apa itu 'efek rumah kaca'?", "id": "Atmosfer menahan radiasi inframerah." },
  { "en": "Apa itu 'spektrum sichtbar' (cahaya tampak)?", "id": "Rentang EM yang bisa dilihat mata." },
  { "en": "Warna apa yang punya frekuensi tertinggi?", "id": "Ungu dan violet." },
  { "en": "Warna apa yang punya panjang gelombang terpanjang?", "id": "Warna merah." },
  { "en": "Apa itu 'inframerah'?", "id": "EM dengan frekuensi di bawah merah." },
  { "en": "Apa itu 'ultraviolet'?", "id": "EM dengan frekuensi di atas ungu." },
  { "en": "Apa bahaya radiasi ultraviolet?", "id": "Dapat merusak kulit dan menyebabkan kanker." },
  { "en": "Apa itu 'sinar-X'?", "id": "Gelombang EM dengan energi sangat tinggi." },
  { "en": "Apa itu 'sinar gamma'?", "id": "Bentuk radiasi EM paling energik." },
  { "en": "Dari mana sinar gamma berasal?", "id": "Berasal dari peluruhan radioaktif inti atom." },
  { "en": "Apa itu 'sumber titik' (point source)?", "id": "Sumber yang dimensinya jauh lebih kecil." },
  { "en": "Bagaimana intensitas menyebar dari sumber titik?", "id": "Berkurang sebanding satu per kuadrat jarak." },
  { "en": "Apa itu 'gelombang bola'?", "id": "Gelombang yang menyebar dari sumber titik." },
  { "en": "Apa itu 'gelombang silinder'?", "id": "Gelombang yang menyebar dari sumber garis." },
  { "en": "Apa itu 'efek fotokonduktif'?", "id": "Peningkatan konduktivitas akibat cahaya." },
  { "en": "Apa itu 'sel fotokonduktif'?", "id": "Sensor cahaya berbasis efek fotokonduktif." },
  { "en": "Apa itu 'efek fotovoltaik'?", "id": "Pembangkitan tegangan di sambungan pn akibat cahaya." },
  { "en": "Apa itu 'sel surya'?", "id": "Perangkat yang menggunakan efek fotovoltaik." },
  { "en": "Apa itu 'kopling kapasitif'?", "id": "Interferensi melalui medan listrik." },
  { "en": "Apa itu 'kopling induktif'?", "id": "Interferensi melalui medan magnet." },
  { "en": "Apa itu 'kopling mode-bersama'?", "id": "Interferensi akibat impedansi ground bersama." },
  { "en": "Apa itu 'mode diferensial'?", "id": "Sinyal yang berlawanan pada sepasang kabel." },
  { "en": "Apa itu 'mode bersama' (common mode)?", "id": "Sinyal yang sama pada sepasang kabel." },
  { "en": "Apa itu 'transformator mode-bersama' (choke)?", "id": "Induktor untuk menekan noise mode-bersama." },
  { "en": "Apa itu 'kabel pasangan terpilin'?", "id": "Meminimalisir kopling induktif dari luar." },
  { "en": "Apa itu 'pelindung elektrostatik'?", "id": "Konduktor untuk memblokir medan listrik." },
  { "en": "Apa itu 'efektivitas pelindung' (SE)?", "id": "Ukuran seberapa baik pelindung bekerja (dB)." },
  { "en": "Apa itu 'rugi-rugi absorpsi'?", "id": "Pelemahan gelombang saat melewati pelindung." },
  { "en": "Apa itu 'rugi-rugi refleksi'?", "id": "Pemantulan gelombang di permukaan pelindung." },
  { "en": "Mengapa pelindung harus di-ground?", "id": "Untuk menyediakan jalur bagi muatan terinduksi." },
  { "en": "Apa itu 'jendela optik'?", "id": "Rentang frekuensi cahaya tampak." },
  { "en": "Apa itu 'jendela radio'?", "id": "Rentang frekuensi radio yang menembus atmosfer." },
  { "en": "Apa itu 'resonansi siklotron elektron'?", "id": "Penyerapan energi oleh elektron di medan B." },
  { "en": "Apa itu 'pemanasan gelombang mikro'?", "id": "Pemanasan dielektrik menggunakan gelombang mikro." },
  { "en": "Bagaimana oven microwave bekerja?", "id": "Molekul air bergetar menyerap energi mikro." },
  { "en": "Apa itu 'kesetimbangan hidrostatis'?", "id": "Keseimbangan antara gravitasi dan tekanan." },
  { "en": "Apa itu 'gaya magnetik' antar kutub?", "id": "Kutub sejenis tolak-menolak, beda jenis tarik." },
  { "en": "Beda utama muatan listrik dan kutub magnet?", "id": "Muatan bisa diisolasi, kutub tidak." },
  { "en": "Apa itu 'bahan linear'?", "id": "Polarisasi/magnetisasi sebanding dengan medan." },
  { "en": "Apa itu 'bahan homogen'?", "id": "Sifatnya sama di setiap titik." },
  { "en": "Apa itu 'bahan isotropik'?", "id": "Sifatnya sama di semua arah." },
  { "en": "Apa itu 'magnetoresistansi'?", "id": "Perubahan resistansi akibat medan magnet." },
  { "en": "Apa itu 'GMR (Giant Magnetoresistance)'?", "id": "Efek magnetoresistansi yang sangat besar." },
  { "en": "Aplikasi GMR?", "id": "Kepala baca pada hard disk modern." },
  { "en": "Apa itu 'spintronik'?", "id": "Elektronika yang memanfaatkan spin elektron." },
  { "en": "Apa itu 'MRAM'?", "id": "Magnetoresistive Random-Access Memory." },
  { "en": "Apa itu 'gelombang gravitasi'?", "id": "Riak dalam kelengkungan ruang-waktu." },
  { "en": "Apakah gelombang gravitasi bagian dari spektrum EM?", "id": "Tidak, gelombang gravitasi adalah fenomena berbeda." },
  { "en": "Apa itu 'magnetar'?", "id": "Bintang neutron dengan medan magnet sangat kuat." },
  { "en": "Apa itu 'rekoneksi magnetik'?", "id": "Proses restrukturisasi medan magnet secara cepat." },
  { "en": "Di mana rekoneksi magnetik terjadi?", "id": "Di atmosfer matahari dan magnetosfer bumi." },
  { "en": "Apa itu 'dinamo' (teori)?", "id": "Teori bagaimana benda langit menghasilkan medan magnet." },
  { "en": "Apa itu 'vektor polarisasi' (P)?", "id": "Momen dipol listrik per satuan volume." },
  { "en": "Apa itu 'vektor magnetisasi' (M)?", "id": "Momen dipol magnetik per satuan volume." },
  { "en": "Hubungan D, E, dan P?", "id": "D sama dengan ε₀E ditambah P." },
  { "en": "Hubungan B, H, dan M?", "id": "B sama dengan μ₀(H ditambah M)." },
  { "en": "Apa itu 'suseptibilitas listrik' (χe)?", "id": "Ukuran seberapa mudah bahan dipolarisasi." },
  { "en": "Apa itu 'suseptibilitas magnetik' (χm)?", "id": "Ukuran seberapa mudah bahan dimagnetisasi." },
  { "en": "Apa itu 'koersivitas'?", "id": "Kekuatan medan balik untuk menghilangkan magnet." },
  { "en": "Apa itu 'indeks bias grup'?", "id": "Indeks bias yang menentukan kecepatan grup." },
  { "en": "Apa itu 'cahaya tak terpolarisasi'?", "id": "Orientasi medan listriknya acak." },
  { "en": "Bagaimana cara mempolarisasi cahaya?", "id": "Menggunakan filter polarisasi (polarizer)." }



        ];

        let questions = [];

        rawVocabularyList.sort((a, b) => {
            const enA = a.en.toLowerCase();
            const enB = b.en.toLowerCase();
            if (enA < enB) return -1;
            if (enA > enB) return 1;
            return 0;
        });

        function generateQuestions() {
            const allIndonesianTranslations = rawVocabularyList.map(item => item.id);
            questions = [];
            rawVocabularyList.forEach(vocabItem => {
                const correctAnswer = vocabItem.id;
                const distractors = [];
                let attempts = 0;
                while (distractors.length < 3 && attempts < allIndonesianTranslations.length * 2) {
                    const randomIndex = Math.floor(Math.random() * allIndonesianTranslations.length);
                    const potentialDistractor = allIndonesianTranslations[randomIndex];
                    if (potentialDistractor !== correctAnswer && !distractors.includes(potentialDistractor)) {
                        distractors.push(potentialDistractor);
                    }
                    attempts++;
                }
                while (distractors.length < 3) {
                    const fallbackOptions = ["opsi lain A", "opsi lain B", "opsi lain C", "opsi lain D", "opsi lain E", "opsi lain F"];
                    let fallbackIndex = 0;
                    let safetyNet = 0;
                    while(distractors.length < 3 && safetyNet < fallbackOptions.length * 3) {
                        const fbOption = fallbackOptions[fallbackIndex % fallbackOptions.length] + `_${distractors.length}${Math.floor(Math.random()*100)}`;
                        if (fbOption !== correctAnswer && !distractors.includes(fbOption)) {
                             distractors.push(fbOption);
                        }
                        fallbackIndex++;
                        safetyNet++;
                    }
                     if(distractors.length < 3) {
                        for(let i=0; i < (3-distractors.length); i++){
                            distractors.push("pilihan default " + (i+1+distractors.length) + Math.random().toString(36).substring(7));
                        }
                     }
                }
                const answerOptions = [
                    { text: correctAnswer, correct: true },
                    { text: distractors[0], correct: false },
                    { text: distractors[1], correct: false },
                    { text: distractors[2], correct: false }
                ];
                questions.push({
                    question: vocabItem.en,
                    answers: answerOptions
                });
            });
        }

        generateQuestions();

        function saveProgress() {
            if (!questionContainerElement.classList.contains('hide') && orderedQuestions && currentQuestionIndex < orderedQuestions.length) {
                 const progress = {
                    currentQuestionIndex: currentQuestionIndex,
                    score: score,
                    orderedQuestions: orderedQuestions
                };
                localStorage.setItem('quizProgress', JSON.stringify(progress));
            }
        }

        function loadProgress() {
            const savedProgress = localStorage.getItem('quizProgress');
            if (savedProgress) {
                try {
                    const progressData = JSON.parse(savedProgress);
                    if (progressData && typeof progressData.currentQuestionIndex === 'number' &&
                        typeof progressData.score === 'number' && Array.isArray(progressData.orderedQuestions) &&
                        progressData.orderedQuestions.length > 0 &&
                        progressData.currentQuestionIndex < progressData.orderedQuestions.length &&
                        progressData.orderedQuestions.length === questions.length) { // Validasi tambahan: jumlah soal harus sama
                        return progressData;
                    } else {
                        clearProgress();
                        return null;
                    }
                } catch (e) {
                    console.error("Error parsing saved progress:", e);
                    clearProgress();
                    return null;
                }
            }
            return null;
        }

        function clearProgress() {
            localStorage.removeItem('quizProgress');
        }

        prev50Button.addEventListener('click', () => navigateQuestions(-JUMP_AMOUNT));
        prevQuestionButton.addEventListener('click', () => navigateQuestions(-1)); // Event listener untuk tombol baru
        next50Button.addEventListener('click', () => navigateQuestions(JUMP_AMOUNT));

        function navigateQuestions(amount) {
            clearTimeout(questionTimeout);
            if (!orderedQuestions || orderedQuestions.length === 0) return;

            let newIndex = currentQuestionIndex + amount;
            if (newIndex < 0) newIndex = 0;
            else if (newIndex >= orderedQuestions.length) newIndex = orderedQuestions.length - 1;

            if (newIndex !== currentQuestionIndex) {
                currentQuestionIndex = newIndex;
                setNextQuestion();
            } else {
                updateSkipButtonStates();
            }
        }

        function updateSkipButtonStates() {
            if (!orderedQuestions || orderedQuestions.length === 0 || questionContainerElement.classList.contains('hide')) {
                skipNavigationControls.classList.add('hide');
                if(prev50Button) prev50Button.disabled = true;
                if(prevQuestionButton) prevQuestionButton.disabled = true; // Nonaktifkan tombol baru
                if(next50Button) next50Button.disabled = true;
                return;
            }
            skipNavigationControls.classList.remove('hide');
            const isFirstQuestion = currentQuestionIndex === 0;
            const isLastQuestion = currentQuestionIndex === (orderedQuestions.length - 1);

            if(prev50Button) prev50Button.disabled = isFirstQuestion;
            if(prevQuestionButton) prevQuestionButton.disabled = isFirstQuestion; // Atur status disabled tombol baru
            if(next50Button) next50Button.disabled = isLastQuestion;

            if (orderedQuestions.length <= 1) {
                if(prev50Button) prev50Button.disabled = true;
                if(prevQuestionButton) prevQuestionButton.disabled = true; // Atur status disabled tombol baru
                if(next50Button) next50Button.disabled = true;
            }
        }


        window.addEventListener('load', () => {
            const savedData = loadProgress();
            startButton.innerText = 'Mulai';
            completionMessageElement.classList.add('hide');
            if (savedData) {
                continueButton.classList.remove('hide');
            } else {
                continueButton.classList.add('hide');
            }
            if (questionContainerElement.classList.contains('hide')) {
                initialControls.classList.remove('hide');
                skipNavigationControls.classList.add('hide');
            } else {
                 initialControls.classList.add('hide');
                 // Mungkin juga perlu updateSkipButtonStates() di sini jika kuis dilanjutkan
                 // dan langsung menampilkan soal.
            }
        });

        startButton.addEventListener('click', () => startGame(false));
        continueButton.addEventListener('click', () => startGame(true));

        function startGame(isContinuing = false) {
            clearTimeout(questionTimeout);
            completionMessageElement.classList.add('hide');
            if (!isContinuing) {
                startButton.innerText = 'Mulai';
            }
            initialControls.classList.add('hide');
            questionContainerElement.classList.remove('hide');
            questionCounterElement.classList.remove('hide');

            const savedData = loadProgress();
            if (isContinuing && savedData && savedData.orderedQuestions && savedData.orderedQuestions.length === questions.length) {
                orderedQuestions = savedData.orderedQuestions;
                currentQuestionIndex = savedData.currentQuestionIndex;
                score = savedData.score;
            } else {
                clearProgress();
                orderedQuestions = [...questions];
                currentQuestionIndex = 0;
                score = 0;
            }

            if (!orderedQuestions || orderedQuestions.length === 0) {
                showResults();
                completionMessageElement.innerText = "Tidak ada soal untuk ditampilkan.";
                completionMessageElement.style.color = "#dc3545";
                completionMessageElement.classList.remove('hide');
                startButton.innerText = 'Mulai';
                return;
            }
            setNextQuestion();
        }

        function setNextQuestion() {
            resetState();
            if (orderedQuestions && currentQuestionIndex < orderedQuestions.length) {
                questionCounterElement.innerText = `${currentQuestionIndex + 1} / ${orderedQuestions.length}`;
                showQuestion(orderedQuestions[currentQuestionIndex]);
                saveProgress();
                if (document.activeElement && typeof document.activeElement.blur === 'function') {
                    document.activeElement.blur();
                }
            } else {
                showResults();
            }
            updateSkipButtonStates(); // Panggil di sini untuk memastikan state tombol selalu update
        }

        function showQuestion(questionData) {
            questionElement.innerText = questionData.question;
            answerButtonsElement.innerHTML = '';
            const shuffledAnswers = [...questionData.answers].sort(() => Math.random() - 0.5);
            shuffledAnswers.forEach(answer => {
                const button = document.createElement('button');
                button.innerText = answer.text;
                button.classList.add('btn');
                if (answer.correct) {
                    button.dataset.correct = answer.correct;
                }
                button.addEventListener('click', selectAnswer);
                answerButtonsElement.appendChild(button);
            });
        }

        function resetState() {
            clearTimeout(questionTimeout);
            while (answerButtonsElement.firstChild) {
                answerButtonsElement.removeChild(answerButtonsElement.firstChild);
            }
        }

        function selectAnswer(e) {
            const selectedButton = e.target;
            const correct = selectedButton.dataset.correct === 'true';
            if (correct) { score++; }
            Array.from(answerButtonsElement.children).forEach(button => {
                setStatusClass(button, button.dataset.correct === 'true');
                button.disabled = true;
            });
            saveProgress();
            questionTimeout = setTimeout(() => {
                if (orderedQuestions && currentQuestionIndex < orderedQuestions.length -1) {
                    currentQuestionIndex++;
                    setNextQuestion();
                } else if (orderedQuestions && currentQuestionIndex === orderedQuestions.length -1) {
                    showResults();
                }
            }, 7000);
        }

        function setStatusClass(element, correct) {
            clearStatusClass(element);
            if (correct) { element.classList.add('correct'); }
            else { element.classList.add('wrong'); }
        }

        function clearStatusClass(element) {
            element.classList.remove('correct');
            element.classList.remove('wrong');
        }

        function showResults() {
            clearTimeout(questionTimeout);
            questionContainerElement.classList.add('hide');
            questionCounterElement.classList.add('hide');
            skipNavigationControls.classList.add('hide');
            clearProgress();
            completionMessageElement.innerText = "Selamat Kuis Sudah Selesai 🎉";
            completionMessageElement.style.color = "#28a745";
            completionMessageElement.classList.remove('hide');
            startButton.innerText = 'Ulangi Kuis';
            initialControls.classList.remove('hide');
            continueButton.classList.add('hide');
        }
    </script>
</body>
</html>
