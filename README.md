# Robux
Beleş robux
<!doctype html>
<html lang="tr">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Roblox Fan & Yasal Robux Rehberi</title>
  <style>
    body{font-family:system-ui,-apple-system,Segoe UI,Roboto,Arial;line-height:1.5;margin:0;color:#111}
    header{background:#072a4b;color:#fff;padding:24px}
    .container{max-width:980px;margin:24px auto;padding:0 16px}
    h1,h2{margin:8px 0}
    .grid{display:grid;grid-template-columns:1fr;gap:18px}
    .card{border:1px solid #e3e7ea;padding:16px;border-radius:8px;background:#fff;box-shadow:0 1px 3px rgba(0,0,0,.06)}
    ul{margin:8px 0 0 20px}
    .cta{display:inline-block;padding:10px 14px;border-radius:6px;background:#0b72b7;color:#fff;text-decoration:none}
    form input[type="email"]{padding:10px;border:1px solid #ccd; border-radius:6px;width:100%;box-sizing:border-box}
    form button{margin-top:8px;padding:10px 14px;border-radius:6px;border:none;background:#0b72b7;color:#fff;cursor:pointer}
    footer{font-size:13px;color:#555;margin:28px 0;text-align:center}
    .note{background:#fffbe6;border:1px solid #ffe8a1;padding:10px;border-radius:6px}
    @media(min-width:800px){ .grid{grid-template-columns:2fr 1fr} }
  </style>
</head>
<body>
  <header>
    <div class="container">
      <h1>Roblox Fan Sitesi — Yasal Robux Rehberi & Güvenli Çekiliş</h1>
      <p>Bu site <strong>bedava Robux vaat etmiyor</strong>. Burada yalnızca yasal yollar ve güvenli çekiliş örneği bulunur.</p>
    </div>
  </header>

  <main class="container">
    <div class="grid">
      <section class="card">
        <h2>Robux nasıl yasal kazanılır?</h2>
        <p>Robux almak için popüler ve yasal yollar:</p>
        <ul>
          <li><strong>Oyun geliştirerek:</strong> Oyun içi ürün (gamepasses, developer products) satarak Robux kazanabilirsiniz.</li>
          <li><strong>Roblox Premium:</strong> Aylık Premium üyeliği ile aylık Robux alımı ve satış imkanları.</li>
          <li><strong>Catalog (Avatar) ürünleri:</strong> Kendinize ait ürün tasarlayıp satabilirsiniz (şartlara uygun).</li>
          <li><strong>Resmi Promosyonlar & Hediye Kartları:</strong> Sadece Roblox veya yetkili mağazalardan alınmış kartlar.</li>
          <li><strong>Geliştirici takasları (DevEx):</strong> Yeterli gelir ve uygunluk koşullarını sağladığınızda gerçek para kazanabilirsiniz.</li>
        </ul>

        <h3>Nelerden kaçınmalısınız?</h3>
        <ul>
          <li>Hesap bilgilerinizi isteyen sitelere asla şifre veya güvenlik bilgisi vermeyin.</li>
          <li>“Bedava Robux” vaat eden bağlantılar çoğu zaman dolandırıcılıktır.</li>
          <li>Hesap paylaşımı, hile yapmak veya üçüncü taraf yazılımlar kullanmak Roblox kurallarını ihlal eder.</li>
        </ul>

        <h2>Güvenli Çekiliş (örnek)</h2>
        <p class="note"><strong>Not:</strong> Bu şablon sadece e-posta toplayan bir örnektir. Hediye kartı kodlarını MANUEL olarak site sahibinin alıp kullanıcıya iletmesi gerekir. Hiçbir şekilde hesap şifresi istenmez.</p>

        <form id="giveawayForm" onsubmit="handleSubmit(event)">
          <label for="email">Çekilişe katılmak için e-posta:</label>
          <input id="email" type="email" placeholder="ornek@eposta.com" required />
          <button type="submit">Katıl</button>
        </form>

        <p id="msg" style="margin-top:10px;color:green;display:none">Kayıt alındı! (Bu bir örnek; gerçek kod gönderimi yapılmaz.)</p>

        <h3>Çekiliş Kuralları Örneği</h3>
        <ul>
          <li>Katılım: Sadece e-posta ile kayıt.</li>
          <li>Kazananlar rastgele seçilir ve site sahibinin satın aldığı Roblox kartı kodu gönderilir.</li>
          <li>Hesap bilgileri istenmez; kazananlar kodu kendileri Roblox'ta kullanır.</li>
          <li>Sahte veya bot kayıtları elenir.</li>
        </ul>
      </section>

      <aside class="card">
        <h2>Hızlı Başlangıç (site sahibi için)</h2>
        <ol>
          <li>Bu dosyayı `index.html` olarak kaydedip bir statik hosta yükle (GitHub Pages, Netlify vb.).</li>
          <li>Çekilişleri gerçek yapmak istiyorsan <strong>ödül olarak gerçek Roblox hediye kartı satın al</strong> ve kazanana kodu manuel gönder.</li>
          <li>Gizlilik: E-posta topluyorsan bir gizlilik politikası ekle ve e-posta izinlerini sakla.</li>
        </ol>

        <h3>İdare</h3>
        <p>Admin: Çekiliş kazananını manuel seç ve kazanan e-postasına kodu gönder. Hiçbir zaman kullanıcıdan hesap bilgisi isteme.</p>

        <h3>Geliştirmek ister misin?</h3>
        <p>İstersen Google Forms veya Google Sheets bağlantısı, reCAPTCHA, SMTP e-posta doğrulama veya küçük bir backend (Node/PHP) ile kayıtları saklayabilirsin — istersen örnek kod eklerim.</p>
      </aside>
    </div>

    <div class="card" style="margin-top:18px">
      <h2>İlave kaynaklar ve adımlar</h2>
      <ul>
        <li>Roblox geliştirici merkezi (resmi) — oyun geliştirip ürün satma rehberleri.</li>
        <li>Roblox Premium ve DevEx şartları hakkında resmi dokümanları oku.</li>
      </ul>
    </div>

    <footer>
      <p>Bu site bir örnektir. "Bedava Robux" vaadi yasal/etik olmayan sonuçlara yol açabilir. Her zaman resmi kaynaklardan ve yetkili satıcılardan işlem yapın.</p>
    </footer>
  </main>

  <script>
    function handleSubmit(e){
      e.preventDefault();
      const email = document.getElementById('email').value.trim();
      if(!email) return;
      // Örnek: burası gerçek bir kayıt yerine lokal mesaj gösterir.
      document.getElementById('msg').style.display = 'block';
      // Gerçek projede: bu veriyi sunucuya POST et, Google Sheets'e ekle veya e-posta listesine kaydet.
      console.log('Çekiliş kaydı (örnek):', email);
      // formu temizle
      document.getElementById('email').value = '';
    }
  </script>
</body>
</html>
