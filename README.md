# CanlıKur — Anlık Canlı Altın & Döviz Grafikleri ve Kur Çevirici

Dolar, Euro, Sterlin, Gram Altın, Çeyrek/Yarım/Tam Altın ve Ons Altın fiyatlarını **yalnızca anlık canlı akış grafiğiyle** gösteren, seçilen kaynak para birimine göre tüm kurları anlık olarak dönüştüren tek dosyalık web uygulaması.

## Özellikler
- **Sadece Anlık Canlı Akış Grafiği:** Gerçek zamanlı piyasa verileriyle her 2 saniyede bir otomatik güncellenen ve canlı olarak akan dahili SVG grafik motoru içerir.
- **Sıfır Harici Kütüphane Bağımlılığı:** Grafik motoru saf SVG ve JavaScript ile kodlanmıştır; yerel bilgisayarda (`file://`) ve GitHub Pages üzerinde hiçbir eklenti engeline takılmadan çalışır.
- **Canlı Piyasa Kartları:** Dolar/TL, Euro/TL, Sterlin/TL, Gram Altın/TL ve Ons Altın/USD değerlerini anlık fiyat değişim animasyonlarıyla sunar; kartlara tıklanarak aktif canlı grafik değiştirilebilir.
- **Çoklu Dinamik Kur Çevirici:** Girilen tutar ve seçilen kaynak birime (TRY, USD, EUR, GBP, Gram Altın vb.) göre 20'den fazla döviz ve altın türünün karşılığını yazdığınız anda hesaplar.
- **API Anahtarı Gerektirmez:** Ücretsiz ve CORS destekli **Binance Canlı Fiyat Akışı** ve **Open Exchange Rates (ER-API)** servislerini kullanır.

## GitHub Pages Üzerinde Yayınlama
1. GitHub hesabınızda yeni bir **Public** repository (depo) oluşturun.
2. İndirdiğiniz `index.html` dosyasını bu depoya yükleyin.
3. Depo ayarlarından **Settings > Pages** sekmesine gidin.
4. **Source** kısmından `Deploy from a branch`, dal olarak `main` seçip **Save** butonuna tıklayın.
5. Birkaç dakika içinde siteniz ücretsiz olarak yayına alınacaktır.
