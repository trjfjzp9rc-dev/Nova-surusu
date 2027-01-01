Nova Sürüsü — Mobil Arena
Nova Sürüsü, tek bir ⁠index.html⁠ dosyasından oluşan, iOS ve masaüstü tarayıcılar için tasarlanmış neon temalı bir hayatta kalma arena (bullet-heaven / roguelite) oyunudur. Sunucu kurulumu gerektirmeden GitHub Pages üzerinde doğrudan çalışır ve 2–4 oyunculu çevrimiçi P2P Co-op desteği sunar.
Özellikler
Oynanış ve Savaş
￼ 10 Dalgalı Ana Mod ve Sonsuz Mod: 5. dalgada şok dalgalı Elit Kaya Devi, 7. dalgada Çember Kuşatması ve 10. dalgada Boşluk Efendisi boss savaşı. Zafer sonrası artan zorlukla Sonsuz Mod (Endless) devam edebilir.
￼ 5 Silah, 8 Pasif ve 5 Silah Evrimi: Sv 5'e ulaşan silahlar, eşleşen pasifle birleştiğinde benzersiz görsel ve mekaniklere sahip evrimleşmiş forma geçer.
￼ Kart Yenileme ve Banlama: Her koşuda seviye atlama ekranında 2 Yenile (Reroll) ve 1 Banla hakkıyla build kontrolü.
￼ Çevresel Olaylar (3. Dalgadan İtibaren): Haritada rastgele beliren Buz Çekirdeği (düşmanları dondurur), Kıvılcım Çekirdeği (haritadaki tüm XP'leri çeker) ve Patlayıcı Variller (alan hasarı).
￼ 3 Zorluk Seviyesi: Kolay (skor ×0.8), Normal (skor ×1.0) ve Zor (skor ×1.5).
Nova Mirası (Kalıcı Gelişim)
￼ 6 Kalıcı Yükseltme: Sağlam Gövde (can), Hızlı İtki (atılım bekleme), Plazma Çekirdeği (hasar), Çekim Bobini (mıknatıs), Jeton Çarpanı ve İkinci Şans (koşuda 1 kez %40 canla dirilme).
￼ 3 Açılabilir Gemi:
￼ Nova Işığı: Dengeli başlangıç (Kıvılcım Oku).
￼ Hızlı Avcı: Yüksek hız ve kritik şansı (Zincir Şimşek).
￼ Ağır Zırhlı: Yüksek can ve başlangıç zırhı (Nova Halkası).
￼ Günlük Görevler ve Başarımlar: Tamamlandığında otomatik jeton ödülü ve anlık bildirim.
Çevrimiçi Co-op (2–4 Oyuncu)
￼ Sunucusuz WebRTC (PeerJS) P2P: Ana menüdeki ÇEVRİMİÇİ CO-OP (2-4) ekranından bir oyuncu Oda Oluştur diyerek 4 haneli oda kodunu paylaşır; diğer oyuncular kodu girerek aynı arenaya katılır.
￼ Takım Dinamikleri: Düşman yoğunluğu oyuncu sayısına göre ölçeklenir. Canı sıfırlanan oyuncu yaralı duruma geçer; takım arkadaşı yanında 2 saniye durarak onu %50 canla diriltebilir.
Mobil Hissiyat ve Arayüz
￼ Ekran Dışı Kenar Okları: Sandık, kalp, enerji çekirdeği, elit ve boss hedeflerini ekran kenarından işaret eder.
￼ Koşu Sonu Hasar Dökümü: Ölüm ve zafer ekranlarında silah bazlı toplam hasar ve yüzde dağılımı.
￼ PWA / iOS Desteği: Safari'de Paylaş → Ana Ekrana Ekle ile tam ekran uygulama gibi açılır.
￼ Prosedürel Ses: Harici ses dosyası olmadan Web Audio API ile dinamik müzik ve efektler.
Silah Evrimleri
Silah (Sv 5)
Gerekli Pasif
Evrimleşmiş Silah
Kıvılcım Oku
Zaman Bükücü
Plazma Yağmuru
Yörünge Küreleri
Mıknatıs Alanı
Süpernova Halkası
Nova Halkası
Kalp Çekirdeği
Yıldız Patlaması
Zincir Şimşek
Güç Kristali
Fırtına Çağı
Kuyruklu Yıldız
İtki Çizmeleri
Meteor Yağmuru

Kontroller
Eylem
Mobil (Dokunmatik)
Masaüstü (Klavye)
Hareket
Ekranda sürükle (sanal joystick)
W A S D veya Ok Tuşları
Atılım (Dash)
Sağ alt ATILIM butonu
Boşluk (Space)
Kart Seçimi
Karta dokun
1, 2, 3
Duraklat / Devam
Sağ üst duraklat ikonu
P veya Esc
Sesi Aç / Kapat
Sağ üst ses ikonu
M

Kurulum ve Yayınlama
Oyun derleme adımı gerektirmez.
￼ Yerelde oynama: ⁠index.html⁠ dosyasını herhangi bir modern tarayıcıda açmanız yeterlidir.
￼ GitHub Pages ile yayınlama:
1. ⁠index.html⁠ ve ⁠README.md⁠ dosyalarını deponuzun ana dalına (⁠main⁠) yükleyin.
2. GitHub depo ayarlarından Settings → Pages → Source: Deploy from a branch (⁠main⁠ / ⁠/root⁠) seçeneğini etkinleştirin.
3. Oluşan bağlantı üzerinden telefonunuzdan veya bilgisayarınızdan anında oynayın.
Gizlilik ve Veri Saklama
Tüm kayıtlar (en yüksek skor, Nova Mirası yükseltmeleri, açık gemiler, başarımlar, günlük görevler ve ses tercihi) yalnızca tarayıcınızın ⁠localStorage⁠ alanında saklanır; harici bir veritabanına gönderilmez. Çevrimiçi Co-op özelliği yalnızca oyuncular arası P2P bağlantı kurulumu için PeerJS sinyalizasyon servisini kullanır; tek oyunculu mod tamamen çevrimdışı çalışır.
