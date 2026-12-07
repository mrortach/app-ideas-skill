# Uygulama Fikirleri

ChatGPT, Claude ve Codex için bir beceri. Mevcut uygulamana yeni özellikler önerir veya sıfırdan geliştirebileceğin uygulama fikirleri üretir. Her iki kullanımda da varsayılan olarak üç öneri verir.

## İlk deneme

ChatGPT’nin web sürümünde beceriyi ekledikten sonra mesaj kutusuna `@Uygulama` yazıp **Uygulama Fikirleri**’ni seç. **Eklentiler → Beceriler → Uygulama Fikirleri → Sohbette dene** yoluyla da açabilirsin.

Claude’da ilk kurulum için GitHub’da [SKILL.md](.agents/skills/uygulama-fikirleri/SKILL.md) dosyasını aç ve **Download raw file** düğmesiyle indir. Claude’da **Eklentiler → Skills → Ekle → Eklenti yükle** yolunu izleyip indirdiğin dosyayı seç. Kurulumdan sonra **Sohbette dene** düğmesine basabilir veya mesaj kutusuna `/uygulama-fikirleri` yazabilirsin.

| Ne istiyorsun? | Beceri seçiliyken yazabileceğin mesaj | Ne alırsın? |
| --- | --- | --- |
| Mevcut uygulamana özellik | `Notmod` veya `Not uygulamamdaki hızlı not ekranına iki özellik öner.` | Uygulamanın özelliklerine uygun eklemeler ve bunları deneyebileceğin ilk sürüm. |
| Sıfırdan uygulama fikri | `Sıfırdan` veya `Sıfırdan, gezginler için internetsiz çalışan uygulama fikirleri bul.` | Her biri için kimin hangi durumda kullanacağı ve en küçük ilk sürümü anlatılan ayrı uygulama fikirleri. |

Mevcut uygulama için projeni, bir ekranı veya kısa bir açıklamayı paylaşabilirsin. Yalnızca adını yazdığında tanınan uygulamalar için resmî kaynaklardan yararlanabilir. Özel bir uygulamanın adını tanıyamazsa ne işe yaradığını sorar. Sıfırdan fikir almak için proje veya uygulama adı gerekmez.

Kendi projenin içinden çağırmak için buradaki `.agents/skills/uygulama-fikirleri` klasörünü projenin aynı konumuna kopyalayabilirsin. Alternatif olarak Codex'e bu klasördeki `SKILL.md` dosyasını ve inceleyeceği projeyi gösterebilirsin.

## Nasıl çalışır?

Beceri, kullandığın ChatGPT, Claude veya Codex oturumunda çalışır. Ek bir sunucuya veya geliştiriciye ait API anahtarına ihtiyaç duymaz. Kullanım, o oturumun model erişimine ve limitlerine bağlıdır.
