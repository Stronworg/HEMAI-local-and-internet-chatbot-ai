# HemAI - Yapay Zeka Asistanı

HemAI – Human Empowered Machine Intelligence
👉 İnsan tarafından güçlendirilmiş makine zekâsı

HemAI, yerel bilgi tabanı, internet araştırması ve üretken yapay zeka (OpenAI) yeteneklerini birleştiren modern bir sohbet robotudur.

## 🚀 Özellikler

*   **Akıllı Yerel Hafıza:** Sık sorulan sorulara `knowledge_base.json` dosyasından anında ve internetsiz cevap verir.
*   **İnternet Araştırması:** Yerel hafızada bulamadığı bilgiler için Google araması yapar (Serper.dev veya Google Custom Search API).
*   **Yapay Zeka Entegrasyonu:** Araştırma sonuçlarını ve kullanıcı sorularını OpenAI (GPT-3.5/4) ile harmanlayarak doğal cevaplar üretir.
*   **Modern Arayüz:** Estetik, duyarlı ve animasyonlu bir web arayüzü sunar.

## 🛠️ Kurulum

1.  **Gereksinimler:**
    *   [Node.js](https://nodejs.org/) yüklü olmalıdır.

2.  **Bağımlılıkları Yükle:**
    Proje klasöründe terminali açın ve şu komutu çalıştırın:
    ```bash
    npm install
    ```

3.  **Çevresel Değişkenleri Ayarla (.env):**
    `.env` dosyasını oluşturun ve aşağıdaki anahtarları ekleyin:
    ```env
    OPENAI_API_KEY=sk-...
    SERPER_API_KEY=... (veya GOOGLE_API_KEY ve GOOGLE_CX)
    ```

## ▶️ Çalıştırma

Sunucuyu başlatmak için:

```bash
node server.js
```

Ardından tarayıcınızda [http://localhost:3000](http://localhost:3000) adresine gidin.

## 📂 Proje Yapısı

*   `server.js`: Backend sunucusu. İstemciden gelen mesajları işler, önce yerel JSON'a, sonra internete ve en son OpenAI'a sorar.
*   `knowledge_base.json`: Botun "beyni". Sık sorulan sorular ve cevaplar burada tutulur.
*   `index.html`: Kullanıcı arayüzü. Chat ekranı ve giriş sayfalarını içerir.
*   `package.json`: Proje bağımlılıkları ve makroları.

## 📂 Yama HAKKINDA
   `knowledge_base.json`: Botun "beyni". ilerleyen sürede güncelenecek ve insanların kendi kodunda kulanılabilir bir kütüphaneye donuşecek.
## 👨‍💻 Geliştirici

Bu proje **Kadir Efe YILMAZ** tarafından geliştirilmiştir.
