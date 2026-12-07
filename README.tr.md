# App Ideas — Uygulama Fikirleri

[English](README.md)

![Uygulama Fikirleri, mevcut uygulamalar için yeni özellikler ve sıfırdan uygulama fikirleri önerir.](./App-Ideas-TR.jpg)

App Ideas, ChatGPT, Claude ve Codex için bir beceridir. Mevcut uygulamana özellik önerir veya sıfırdan geliştirebileceğin uygulama fikirleri üretir. Varsayılan olarak üç öneri verir ve yazdığın dilde yanıtlar.

## İlk deneme

| Ne istiyorsun? | Beceriyi seçtikten sonra ne yazabilirsin? |
| --- | --- |
| Mevcut uygulamana özellik | `Notmod` veya `Not uygulamamdaki hızlı not ekranını incele ve iki özellik öner.` |
| Yeni bir uygulama fikri | `Sıfırdan` veya `Sıfırdan, gezginler için internetsiz çalışan uygulama fikirleri bul.` |

Mevcut bir uygulama için projeye erişim verebilir, ekran görüntüsü paylaşabilir veya bir ekranı kısaca tarif edebilirsin. Yalnızca adını yazarsan tanınan uygulamalar için resmî kaynakları inceleyebilir. Özel uygulamanı tanıyamazsa ne işe yaradığını sorar. Projeye erişimi varsa öneri vermeden önce ilgili dosyaları inceler.

Yeni bir uygulama fikri için `Sıfırdan` veya `From scratch` yazman yeterli. Her öneride uygulamayı kimin, ne zaman kullanacağını ve ilk sürümde ne yapabileceğini açıklar.

## Kurulum ve kullanım

- **Claude** için GitHub’da [SKILL.md](.agents/skills/app-ideas/SKILL.md) dosyasını aç ve **Download raw file** düğmesiyle indir. Claude’da **Eklentiler → Skills → Ekle → Eklenti yükle** yolunu izleyip dosyayı seç. Ardından **Sohbette dene** düğmesine bas veya sohbete `/app-ideas` yaz.
- **ChatGPT**’de beceriyi ekledikten sonra **Eklentiler → Beceriler → App Ideas → Sohbette dene** yolunu kullan. Mesaj kutusuna `@App Ideas` yazıp listede görünüyorsa da seçebilirsin.
- **Codex** için [.agents/skills/app-ideas](.agents/skills/app-ideas) klasörünü projenin aynı konumuna kopyala. Proje oturumunda `$app-ideas` seçip isteğini yaz.

İki modu da önceki Türkçe adlı sürümle Claude Free’de denedik. Beceri mevcut sohbetinde çalışır. Ayrı bir sunucu veya API anahtarı gerektirmez. Kullandığın asistanın kullanım sınırları geçerlidir.
