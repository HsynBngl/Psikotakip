# Psikotakip
Psikiyatri kliniklerinde doktor–hasta ilişkisini dijital ortama taşımak için geliştirilmiş, Python + Tkinter tabanlı bir masaüstü uygulamasıdır. Doktorlar hastalarına ait tanı, ilaç ve klinik notları kolayca kaydeder; hastalar ise kendilerine ait bu bilgileri kendi panellerinden görüntüler.
📌 Özellikler

🔐 Rol Tabanlı Giriş — Doktor ve Hasta olmak üzere iki ayrı giriş paneli
👨‍⚕️ Doktor Paneli

Kendi hastalarını listeleme
Yeni hasta kaydı oluşturma (otomatik kullanıcı oluşturma)
Seçilen hastaya tanı, ilaç + doz ve klinik not ekleme
Hasta geçmişini anlık görüntüleme


🧍 Hasta Paneli

Kendisine ait tanıları görüntüleme
Aldığı ilaçları ve dozajları görüntüleme
Doktorun yazdığı notları okuma


🎨 Modern Arayüz — Kart tabanlı, sade ve okunabilir tasarım (Microsoft mavi #0078D4 tema)
🛡️ SQL Injection Koruması — Tüm sorgular parametreli (%s) kullanılır


🛠️ Kullanılan Teknolojiler
TeknolojiAçıklamaPython 3.8+Ana programlama diliTkinterGrafik arayüz kütüphanesi (standart kütüphane)MySQLİlişkisel veritabanımysql-connector-pythonPython ↔ MySQL bağlantı sürücüsü

📂 Proje Yapısı
psikotakip/
├── psikotakip.py     # Ana uygulama (grid layout, güncel sürüm)
├── bot.py            # Yedek / alternatif sürüm
├── ilk.py            # İlk geliştirme sürümü (pack layout)
├── facts.txt         # Yardımcı metin dosyası
└── README.md         # Bu dosya

Not: Çalıştırmak için psikotakip.py dosyasını kullanmanız önerilir.


⚙️ Kurulum
1. Depoyu Klonlayın
bashgit clone https://github.com/<kullanici-adiniz>/psikotakip.git
cd psikotakip
2. Gerekli Python Paketini Yükleyin
bashpip install mysql-connector-python
3. MySQL Veritabanını Hazırlayın
MySQL sunucunuzda takip adında bir veritabanı oluşturun ve aşağıdaki tabloları içine ekleyin:
sqlCREATE DATABASE takip CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
USE takip;

-- Kullanıcılar (ortak)
CREATE TABLE kullanici (
    id INT AUTO_INCREMENT PRIMARY KEY,
    ad_soyad VARCHAR(100) NOT NULL,
    kullanici_adi VARCHAR(50) UNIQUE NOT NULL,
    sifre VARCHAR(255) NOT NULL,
    rol ENUM('doktor','hasta') NOT NULL
);

-- Doktorlar
CREATE TABLE doktor (
    id INT AUTO_INCREMENT PRIMARY KEY,
    kullanici_id INT NOT NULL,
    FOREIGN KEY (kullanici_id) REFERENCES kullanici(id) ON DELETE CASCADE
);

-- Hastalar (her hasta bir doktora bağlıdır)
CREATE TABLE hasta (
    id INT AUTO_INCREMENT PRIMARY KEY,
    kullanici_id INT NOT NULL,
    doktor_id INT NOT NULL,
    FOREIGN KEY (kullanici_id) REFERENCES kullanici(id) ON DELETE CASCADE,
    FOREIGN KEY (doktor_id) REFERENCES doktor(id) ON DELETE CASCADE
);

-- Tanılar
CREATE TABLE tani (
    id INT AUTO_INCREMENT PRIMARY KEY,
    hasta_id INT NOT NULL,
    doktor_id INT NOT NULL,
    tani_adi VARCHAR(255) NOT NULL,
    tarih DATETIME DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (hasta_id) REFERENCES hasta(id) ON DELETE CASCADE,
    FOREIGN KEY (doktor_id) REFERENCES doktor(id) ON DELETE CASCADE
);

-- İlaçlar
CREATE TABLE ilac (
    id INT AUTO_INCREMENT PRIMARY KEY,
    hasta_id INT NOT NULL,
    doktor_id INT NOT NULL,
    ilac_adi VARCHAR(255) NOT NULL,
    doz VARCHAR(100),
    FOREIGN KEY (hasta_id) REFERENCES hasta(id) ON DELETE CASCADE,
    FOREIGN KEY (doktor_id) REFERENCES doktor(id) ON DELETE CASCADE
);

-- Doktor Notları
CREATE TABLE notlar (
    id INT AUTO_INCREMENT PRIMARY KEY,
    hasta_id INT NOT NULL,
    doktor_id INT NOT NULL,
    not_metni TEXT NOT NULL,
    tarih DATETIME DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (hasta_id) REFERENCES hasta(id) ON DELETE CASCADE,
    FOREIGN KEY (doktor_id) REFERENCES doktor(id) ON DELETE CASCADE
);
4. Örnek Doktor Hesabı Ekleyin
Sistemde başlangıçta hiç doktor olmadığı için manuel olarak bir tane eklemeniz gerekir:
sql-- Önce kullanıcıyı ekle
INSERT INTO kullanici (ad_soyad, kullanici_adi, sifre, rol)
VALUES ('Dr. Ahmet Yılmaz', 'ahmet', '1234', 'doktor');

-- Sonra doktor tablosuna kullanıcı ID'sini bağla
INSERT INTO doktor (kullanici_id) VALUES (LAST_INSERT_ID());
5. Veritabanı Bağlantı Bilgilerini Düzenleyin
psikotakip.py dosyasının başındaki bağlantı bilgilerini kendi MySQL ayarlarınıza göre güncelleyin:
pythonveritabani = mysql.connector.connect(
    host="localhost",
    user="root",
    password="",          # ← MySQL şifrenizi girin
    database="takip"
)

🚀 Çalıştırma
bashpython psikotakip.py
Açılan giriş ekranından:

Doktor Girişi ile yukarıda oluşturduğunuz hesapla giriş yapın.
Hasta Girişi ile doktorun panelden eklediği hasta hesabını kullanın.
