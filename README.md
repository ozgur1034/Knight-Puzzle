<div align="center">

# ♞ Knight Puzzle

**Günlük satranç taktik antrenmanı — tek dosya, sıfır bağımlılık.**

[![Live Demo](https://img.shields.io/badge/🌐_Canlı_Demo-GitHub_Pages-81b64c?style=for-the-badge&logo=githubpages&logoColor=white)](https://ozgur1034.github.io/Knight-Puzzle/)
[![GitHub](https://img.shields.io/badge/GitHub-ozgur1034/Knight--Puzzle-181717?style=for-the-badge&logo=github)](https://github.com/ozgur1034/Knight-Puzzle)
[![License](https://img.shields.io/badge/Lisans-MIT-blue?style=for-the-badge)](LICENSE)

</div>

---

## 🎯 Nedir?

**Knight Puzzle**, [Lichess](https://lichess.org) açık API'sini kullanarak gerçek satranç bulmacalarını sunan bir web uygulamasıdır. Tek bir HTML dosyasından oluşur — kurulum, sunucu, derleme adımı yoktur. Tarayıcıda açtığın anda çalışır.

## 🌐 Canlı Site

👉 **[ozgur1034.github.io/Knight-Puzzle](https://ozgur1034.github.io/Knight-Puzzle/)**

Tarayıcıdan direkt açabilir, telefonda ana ekrana ekleyebilir, arkadaşlarınla paylaşabilirsin.

## ✨ Özellikler

### 🎮 Oynanış
- **Günlük bulmaca** — Her gün yeni bir Lichess bulmacası
- **3 zorluk seviyesi** — Kolay, Orta, Zor
- **Tema filtresi** — 8 popüler taktik (mat, çatal, çivi vb.)
- **3 kademeli ipucu** — Taş → ok → tam hamle
- **Çözüm oynatma** — Bulmacayı izleyerek öğren
- **Çözüm açıklaması** — Bulmaca bitince Türkçe taktik izahı

### 📊 İlerleme Takibi
- **Elo rating sistemi** — Doğru çözüm yükseltir, yanlış hamle düşürür
- **Rating grafiği** — Son 50 çözümün görsel gelişimi
- **Seri (streak)** — Üst üste doğru çözüm sayacı
- **10 başarım** — Seri, toplam ve hız hedefleri
- **Günlük görevler** — Her gün 3 görev + ödül puanları
- **İsabet oranı** — Doğru/yanlış hamle yüzdesi
- **Aktivite haritası** — Son 12 haftalık ısı haritası
- **En iyi süreler** — Mod bazlı rekorlar

### 📜 Geçmiş & Antrenman
- **Bulmaca geçmişi** — Son 50 çözüm kaydedilir
- **Tekrar oyna** — Antrenman modunda yeniden çöz (istatistikleri etkilemez)
- **PGN indirme** — Bulmacayı başka uygulamada incele
- **FEN kopyalama** — Pozisyonu panoya kopyala

### 🎨 Kişiselleştirme
- **Açık/Koyu tema** — Sistem tercihine göre manuel seçim
- **5 tahta rengi** — Yeşil, kahverengi, mavi, mor, gri
- **4 taş seti** — Cburnett, Merida, Cardinal, Maestro
- **3 ses profili** — Klasik, Yumuşak, Kapalı
- **Taş bazlı sesler** — Her taşın kendi frekansı

### 💾 Veri Yedekleme
- **📤 Dışa aktar** — Tüm istatistikler JSON dosyasına
- **📥 İçe aktar** — Başka cihazdan geri yükle
- **Uyarı sistemi** — Veri kaybı durumları hakkında bilgi

## 🚀 Nasıl Kullanılır?

### Yöntem 1: Canlı Site (En Kolay)

1. 👉 **[ozgur1034.github.io/Knight-Puzzle](https://ozgur1034.github.io/Knight-Puzzle/)** adresini aç
2. Bulmacayı çöz
3. Hazır! 🎉

### Yöntem 2: Yerel Kullanım

1. `index.html` dosyasını indir
2. Çift tıkla → tarayıcıda aç
3. İnternet bağlantısı gerekli (Lichess API + CDN kütüphaneleri)

### Yöntem 3: Fork'la ve Geliştir

```bash
git clone https://github.com/ozgur1034/Knight-Puzzle.git
cd Knight-Puzzle
# index.html'i herhangi bir tarayıcıda aç
