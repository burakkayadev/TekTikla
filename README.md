<p align="center"><img src="assets/cover.gif" alt="TekTıkla: linki yapıştır, kaliteyi seç, indir. Pencerede uygulamanın gerçek kaydı: bir video linki analiz ediliyor, 4K seçiliyor ve indirme başlıyor. / TekTıkla: paste a link, pick a quality, download. A real recording of the app: a video link is analyzed, 4K is selected and the download starts." width="100%"></p>

# TekTıkla — Medya ve yapay zekâ stüdyosu

**Türkçe** · [English](#english)

> ## Veda notu: TekTıkla artık güncelleme almayacak
>
> Merhaba,
>
> Açık ve net söyleyeyim: **TekTıkla'ya bundan sonra yeni sürüm ve güncelleme gelmeyecek.** Bu proje burada tamamlandı. Yanlış anlaşılmasın: ben yazılım geliştirmeyi bırakmıyorum, yeni uygulamalar yapmaya devam ediyorum. Sadece TekTıkla'nın hikâyesinin son sayfası bu.
>
> **Nasıl başladı?** Her şey küçük bir fikirdi: "Bir linki yapıştırayım, tek tıkla insin." İlk günlerde yalnızca bir video indiriciydi. Sonra kullandıkça yeni ihtiyaçlar doğdu; özet çıkaran yapay zekâ, uzun videodan Reels kliplerini seçen kurgu, dublaj, kapak ve görsel üretimi, dosya dönüştürücü, izleme listesi, telefondan kullanım, Android uygulaması ve bir görsel düzenleyici geldi. Birkaç satırlık bir araç, 13 dilde konuşan küçük bir stüdyoya dönüştü. Bunun her satırı büyük bir keyifle, çoğu zaman da gece geç saatlere kadar yazıldı.
>
> **Son sürüm:** [v3.0.0](https://github.com/burakkayadev/TekTikla/releases/tag/v3.0.0). Kurulum dosyası, taşınabilir zip ve Android uygulaması bu sayfada duruyor ve indirilmeye devam edebilir.
>
> **Bundan sonra ne olacak? (Açık konuşayım)**
> - Yeni özellik ve hata düzeltmesi gelmeyecek.
> - İndirme motoru (yt-dlp) siteler değiştikçe eskir. Uygulamada **Ayarlar › İndirme motorunu güncelle** düğmesi bunu çoğu zaman yeni sürüm gerekmeden düzeltir; ama bir noktada bazı siteler çalışmayabilir.
> - Uygulamadaki "güncelleme var" bildirimi artık yeni bir sürüm getirmeyecek.
> - GitHub ve e-posta ile hesap girişi tamamlanmadı; yalnızca Google girişi çalışıyor. Hesap zaten isteğe bağlıydı, uygulama hesapsız tüm özellikleriyle çalışır.
> - Telefondan kullanım ve Android uygulaması aynı Wi-Fi'da, bilgisayardaki TekTıkla açıkken çalışır. Android uygulamasını gerçek bir telefonda deneme fırsatım olmadı; sorun çıkarsa şaşırmayın.
>
> **Kaynak kod açık ve MIT lisanslı.** Fikri beğenen, devam ettirmek ya da kendi sürümünü yapmak isteyen herkes depoyu çatallayabilir (fork) ve istediği gibi geliştirebilir.
>
> **Teşekkür.** TekTıkla'yı indiren, deneyen, hata bildiren, yıldız veren ve bana kahve ısmarlayan herkese kalpten teşekkür ederim. Bir yazılımın en güzel yanı, birinin gününü biraz kolaylaştırmış olmak. TekTıkla sizin için bir videoyu, bir kliği ya da bir dakikayı kolaylaştırdıysa, bu emek yerini bulmuş demektir. Yeni projelerde görüşmek üzere.
>
> **Küçük bir hatırlatma:** Telif hakkı olan içerikleri yalnızca kişisel kullanım için ve sitelerin kurallarına uygun şekilde indirin.
>
> Hoşça kalın, bol üretimli günler dilerim. ☕
>
> **Burak** ([@burakkayadev](https://github.com/burakkayadev)) · [burakkayadev.com](https://burakkayadev.com) · [X](https://x.com/burakkayadev) · [Instagram](https://www.instagram.com/burakkayadev/) · İsterseniz bir kahve: [buymeacoffee.com/burakkayadev](https://buymeacoffee.com/burakkayadev)

---

**İndir · Üret · Kurgula.**

Link yapıştır (ya da sadece kopyala), TekTıkla videoyu algılasın; istediğin kalitede, MP3 olarak veya altyazılı indir. Yapay zekâ ile videoyu izlemeden özetini al, uzun videodan kurgulanmış Reels/TikTok klipleri çıkar, kapak görseli üret ve düzenle, videoyu başka dile dublajla, dosyaları başka biçime dönüştür. Hepsini telefonundan da kullanabilirsin. Arayüz 13 dilde.

## İndir

**[En son sürümü indir (Windows 10/11)](https://github.com/burakkayadev/TekTikla/releases/latest)** — sayfadaki `TekTikla-Setup-<sürüm>.exe` dosyasını indirip çalıştırın.

**Android uygulaması (isteğe bağlı):** aynı sayfadaki `TekTikla-Android.apk`. Bilgisayardaki TekTıkla'yı telefondan kullanmaya yarar: QR kodu okutup bağlanır, YouTube/Instagram/TikTok'tan *Paylaş* ile link gönderilir, sonuçlar doğrudan Galeri'ye kaydedilir. Bilgisayarda TekTıkla açık olmalı ve iki cihaz aynı Wi-Fi'da olmalı (Android 10 ve üzeri). Uygulama kurmadan, telefonun tarayıcısından da kullanılabilir.

## Kurulum (kullanıcılar için)

`TekTikla-Setup-<sürüm>.exe` dosyasını çalıştırıp **Kur**'a basmak yeterli:

- Yönetici izni gerekmez; `%LOCALAPPDATA%\Programs\TekTıkla` klasörüne kurulur, Başlat menüsüne ve masaüstüne eklenir.
- İlk açılışta FFmpeg ve (bilgisayarda Node.js yoksa) YouTube için Deno **otomatik** indirilir; kullanıcının bir şeye basması gerekmez.
- Kaldırmak: *Ayarlar > Uygulamalar > TekTıkla > Kaldır*.
- Exe imzasız olduğu için Windows SmartScreen "Bilinmeyen yayımcı" diyebilir: **Ek bilgi > Yine de çalıştır**.
- Arayüz Windows'un WebView2 bileşenini kullanır (Windows 10/11'de hazır gelir; yoksa kurulum uyarır).

## Özellikler

| Sekme | Ne yapar |
|---|---|
| **İndir** | Linki analiz eder: tüm kaliteler (144p–8K, tahmini boyutlarıyla), MP4/MKV/WEBM, MP3/M4A/OPUS/FLAC/WAV, sitedeki altyazılar veya kendi .srt/.vtt/.ass dosyan (gömülü / videoya yakılmış / ayrı .srt), kesit indirme, en yüksek çözünürlükte kapak fotoğrafı indirme, benzer videoları listeleme. **Oynatma listesi / kanal:** bütün videolar listelenir; arayıp istediklerini seçerek ya da **Hepsini indir** ile indir. ⚡ Hızlı İndir ve Hızlı MP3 analiz beklemeden indirir. |
| **İndirmeler** | Kuyruk: canlı ilerleme, hız, kalan süre, iptal, tekrar dene, dosyayı aç / klasörde göster. Aynı anda 1–4 iş. Reels ve dublaj işleri de burada görünür. |
| **İzleme listesi** | Sonra izleyeceğin videolar sırayla durur, uygulama kapansa da kaybolmaz. Oynatma listesi linki her videoyu ayrı ekler; izlenecek / izlenenler, kendi sıran ya da önce kısa olanlar. Google ile giriş yaptıysan YouTube'daki *Daha sonra izle* ve *Beğendiklerim* listelerini tek tıkla çeker. |
| **Reels** | **Videodan Reels:** yapay zekâ konuşmayı okuyup en çok izlenecek anları puanlarıyla bulur (anahtarsız da çalışır); her klip dikey 9:16'ya çevrilir: yüz takibiyle akıllı kırpma, bulanık arka plan ya da ortadan kırpma, kelime kelime vurgulanan animasyonlu altyazı (Pop / Karaoke / Kutu / Sade), ilk 3 saniyede kanca başlığı, sessizlik kesme, dinamik zoom, ilerleme çubuğu, kullanıcı adı filigranı, konuşmada otomatik kısılan arka plan müziği, sosyal medya ses seviyesi (-14 LUFS). Her klip için kapak görseli ve hazır açıklama + etiket dosyası çıkar. **Fikirden Reels:** fikri yaz (ya da kendi metnini yapıştır), yapay zekâ senaryoyu yazsın, ücretsiz Edge sesiyle seslendirsin, sahnelere stok video (Pexels, ücretsiz anahtar), AI görsel ya da AI video (Higgsfield, ücretli) koysun. |
| **Görsel** | Fikirden **kapak (thumbnail)** ya da serbest **görsel** üretme: 16:9 YouTube, 9:16 Reels, 1:1, 4:5. Başlık görselin üstüne her zaman net ve kalın yazılır (Türkçe büyük harf doğru), yazı sonradan tek tıkla değiştirilebilir. Arka plan yapay zekâyla üretilebilir ya da analiz edilen videonun kapağı / kendi görselin kullanılabilir. Servisler ücretsizden ücretliye: Pollinations (anahtarsız), Cloudflare (günde ~95 ücretsiz), Gemini Nano Banana (ücretli), Higgsfield SOUL (ücretli). **Görseli düzenle:** kırp (hazır oranlar), döndür, çevir, eğikliği düzelt; pozlama, parlaklık, kontrast, açık tonlar/gölgeler, sıcaklık, doygunluk, canlılık, netlik, vinyet, gren ve otomatik iyileştirme; 12 filtre; yazı (15 yazı tipi, kontur, gölge, kutulu etiket, Türkçe büyük harf), dikdörtgen, daire, ok, çizgi, emoji, kalem/fosforlu; yüz, plaka ya da adresi pikselleştir veya bulanıklaştır; katmanlar, geri al/yinele, önce/sonra. JPG, PNG, WEBP veya AVIF olarak kaydedilir. |
| **Dönüştür** | Resim (WEBP, PNG, JPG, AVIF, GIF, BMP, TIFF, ICO, PDF; iPhone HEIC fotoğrafları da açılır), video (MP4, WEBM, MKV, MOV, GIF ya da yalnız ses) ve ses (MP3, M4A, WAV, FLAC, OGG, OPUS) dönüştürme. Hazır ayarlar (Instagram, WhatsApp, e-postaya sığdır…), kalite ve ölçü (Full HD, 2K, 4K, özel), döndürme, kesme, kare hızı, sesi kaldırma/dengeleme (-14 LUFS), mono, konum ve cihaz bilgilerini silme, resimleri tek PDF'te birleştirme, klasörün tamamını ekleme, önce/sonra karşılaştırma. Dosyaları pencereye sürükleyip bırakmak yeter. |
| **Telefondan kullan** | Bilgisayardaki TekTıkla'yı aynı Wi-Fi'daki telefonun tarayıcısından ya da Android uygulamasından kullan: QR kodu okut; indirme, Reels, dublaj, dönüştürme ve görsel düzenleme işlerini bilgisayar yapar, sonuç telefona iner. Yalnızca ev ağındaki ve bağlanma kodunu bilen cihazlar bağlanabilir; varsayılan olarak kapalıdır (kenar çubuğu › *Telefondan kullan*). |
| **Dublaj** | Videoyu başka dile çevirip seslendirir: Edge sesleri (ücretsiz, anahtarsız) ya da Gemini TTS (ücretsiz katman); her cümle zamanında okunur, orijinal ses arka planda kısılır, orijinal ses ikinci iz ve hedef dilde altyazı olarak saklanır. **ElevenLabs** ile konuşmacının kendi sesini koruyarak dublaj (ücretsiz planda aylık sınırlı ve filigranlı). |
| **AI Stüdyo** | **Video özeti:** altyazı dökümünü (yoksa, X/Twitter gibi, sesi bilgisayarda yazıya döküp) okutarak tek cümlelik özet, genel özet, önemli noktalar ve konu etiketleri. **Yorum özeti:** en çok beğenilen 300 yorumdan beğenilenler, eleştiriler, bildirilen sorunlar ve yorumlardaki çözümleri, sık sorulan sorular. **Video fikirleri:** bir linkten benzer (kopya olmayan) ya da yazdığın konudan başlık, açılış cümlesi ve akışıyla 6 içerik fikri. |
| **AI Altyazı** | İndirirken *Yapay zekâ ile altyazı* açılırsa videonun konuşması seçilen dile (Türkçe, İngilizce, Almanca… 15 dil) çevrilip altyazı olarak eklenir: gömülü, videoya yakılmış ya da ayrı .srt. Videoda altyazı yoksa konuşma bilgisayarda Whisper ile ücretsiz yazıya dökülür (ilk kullanımda ~190 MB model iner). |
| **Geçmiş** | Aranabilir indirme geçmişi. |
| **Ayarlar** | İsteğe bağlı hesap (e-posta, Google ya da GitHub; kayıt olmadan da her şey çalışır), arayüz dili (13 dil; ilk açılışta da sorulur), kayıt klasörü, temalar ve yazı tipleri, daraltılabilir kenar çubuğu (Ctrl+B), pano izleme, paralel indirme, hız sınırı, varsayılan biçimler, kapak/bilgi gömme, SponsorBlock, tarayıcı çerezleri, **Servisler** (Pollinations, Cloudflare, Pexels, ElevenLabs, Higgsfield anahtarları; hangisi ücretsiz hangisi ücretli etiketli), yt-dlp ve uygulama güncellemesi. |

## Yeni sürüm yayınlama

1. `tektikla/__init__.py` içindeki `APP_VERSION`'ı artırın (örn. `3.1.0`). Güncelleme kaynağı aynı dosyadaki `GITHUB_REPO`'dur.
2. **`kurulum_olustur.bat`** (ya da `build_release.py`) ile `Kurulum\TekTikla-Setup-3.1.0.exe` ve `Kurulum\TekTikla-3.1.0-win64.zip`'i üretin.
3. İsteğe bağlı: `build_apk.py` ile `Kurulum\TekTikla-Android.apk` (JDK 21 ve Android SDK gerekir; imza anahtarı depoda değil, `D:\Android\keys` içinde durur ve yedeklenmelidir).
4. Değişiklikleri commit'leyip gönderin; GitHub'da **Releases > Draft a new release** (ya da `gh release create v3.1.0 …`): etiket `v3.1.0`, üç dosyayı ekleyip yayınlayın. APK'nın adı tam olarak `TekTikla-Android.apk` olmalı; uygulamadaki QR kodu `releases/latest/download/TekTikla-Android.apk` adresini gösterir.

Kurulu TekTıkla'lar açılışta en son Release'i kontrol eder; yeni sürüm varsa kenar çubuğunda "Güncelleme var" çıkar, tek tıkla indirir (SHA-256 ile doğrular), sessizce kurar ve yeniden açılır. Siteler değiştiğinde yalnızca indirme motorunu güncellemek için Ayarlar > yt-dlp > Güncelle yeterlidir; yeni sürüm yayınlamak gerekmez.

## Geliştirme

```bash
kurulum.bat                 # .venv oluşturur, bağımlılıkları kurar
TekTıkla.bat                     # kaynak koddan çalıştırır
kurulum_olustur.bat         # Kurulum\TekTikla-Setup-<sürüm>.exe üretir
```

Tanılama: `TekTikla.exe --selftest <link> <klasör>` bileşen kurulumu, analiz, altyazılı video ve MP3 indirmeyi dener; sonucu `<klasör>\selftest.txt`'ye yazar.

```
tektikla.py              giriş noktası
tektikla/app.py          pencere (pywebview + WebView2)
tektikla/api.py          arayüz ↔ Python köprüsü, indirme kuyruğu, pano izleme
tektikla/web/            arayüz (index.html, style.css, app.js; studio.js, convert.js, watch.js, editor.js…)
tektikla/web/editor.js   görsel düzenleyici (WebGL renk ayarları, katmanlar, dışa aktarma)
tektikla/web/remote.js   telefon sitesi: pywebview köprüsünün yerine geçen HTTP katmanı
tektikla/engine.py       indirme motoru (yt-dlp + FFmpeg: kalite, MP3, altyazı gömme/yakma, kesit)
tektikla/ai.py           AI video özeti, yorum özeti, video fikirleri
tektikla/llm.py          yapay zekâ servisleri (Gemini, Claude Haiku)
tektikla/subtitles.py    zamanlı altyazı okuma, birleştirme, .srt, AI çeviri
tektikla/transcribe.py   konuşmayı yazıya dökme (whisper.cpp)
tektikla/tools.py        FFmpeg/Deno otomatik kurulum, yt-dlp güncelleme
tektikla/updater.py      GitHub Releases üzerinden uygulama güncellemesi
tektikla/config.py       ayarlar, geçmiş, DPAPI ile şifreli API anahtarı
tektikla/studio_api.py   Reels / Görsel / Dublaj sekmelerinin köprüsü, servis anahtarları, önizleme sunucusu
tektikla/reels.py        en iyi anları bulma, klip kurgusu, fikirden Reels
tektikla/captions.py     kelime kelime animasyonlu altyazı (ASS)
tektikla/words.py        kelime zamanlı döküm (YouTube altyazısı / Whisper), sessizlik kesme
tektikla/vision.py       akıllı kırpma için yüz takibi (OpenCV ilk kullanımda iner)
tektikla/imagegen.py     görsel üretme ve kapak tasarımı
tektikla/tts.py          seslendirme (Edge, Gemini TTS, ElevenLabs)
tektikla/dublaj.py       dublaj (çeviri + zamanlı seslendirme / ElevenLabs)
tektikla/services.py     dış servis istemcileri (Pollinations, Cloudflare, Pexels, Gemini, ElevenLabs, Higgsfield)
tektikla/media.py        FFmpeg yardımcıları ve kuyruk işlerinin temeli
tektikla/convert.py      dosya dönüştürücü (Pillow + FFmpeg)
tektikla/watchlist.py    izleme listesi
tektikla/account.py      isteğe bağlı hesap (Firebase Authentication)
tektikla/remote.py       telefondan kullanım: yerel ağ sunucusu, bağlanma kodu, dosya gönderme/alma
tektikla/qr.py           QR kodları (destek, telefon bağlantısı)
tektikla/i18n.py         arayüz dili; çeviriler tektikla/web/i18n/*.json
dev/i18n_extract.py      çevrilecek metinleri toplar; dev/i18n/*.txt -> dev/i18n_build.py -> JSON
installer/setup.py  kurulum/kaldırma programı
build_release.py    uygulama + kurulum exe'sini derler
build_apk.py        Android uygulamasını (android/) derler ve imzalar
server/welcome/     hoş geldin e-postası (Google Apps Script, 13 dil)
```

## Bilinmesi gerekenler

- DRM korumalı servisler (Netflix, Disney+, Spotify vb.) teknik olarak indirilemez.
- Giriş isteyen siteler (ör. Vimeo, yaş sınırlı videolar) için tarayıcıda giriş yapıp Ayarlar > Tarayıcı çerezleri'nden o tarayıcıyı seçin.
- AI özet ve altyazı çevirisi için Ayarlar > Yapay Zekâ'dan servis seçilir:
  - **Google Gemini (ücretsiz):** [aistudio.google.com/apikey](https://aistudio.google.com/apikey) adresinden kredi kartı olmadan anahtar alınır. Ücretsiz katmanda Google gönderilen metni ürünlerini geliştirmek için kullanabilir.
  - **Claude Haiku 5.5:** ücretli ama çok ucuz; ücret anahtar sahibinin Anthropic hesabından düşer.
- Konuşmayı yazıya dökme (Whisper) tamamen bilgisayarda çalışır; ses hiçbir yere gönderilmez.
- Stüdyo servisleri (Ayarlar > Servisler), ücretsizden ücretliye:
  - **Pollinations:** anahtarsız ücretsiz görsel (yavaş, köşede küçük logo); ücretsiz hesapla logosuz.
  - **Cloudflare Workers AI:** ücretsiz hesapla günde ~95 FLUX görseli.
  - **Pexels:** ücretsiz anahtarla dikey stok videolar (Fikirden Reels).
  - **Edge sesleri:** tamamen ücretsiz, anahtarsız seslendirme (Microsoft Edge'in çevrim içi ses servisi).
  - **Gemini:** TTS ücretsiz katmanda; görsel üretimi (Nano Banana) ücretli.
  - **ElevenLabs:** ücretsiz planda ayda ~10.000 karakter / ~5 dk filigranlı dublaj, ticari kullanım yok; sonrası ücretli.
  - **Higgsfield:** yalnızca ücretli (kullandıkça öde) AI görsel ve video.
- Akıllı kırpma (yüz takibi) ilk kullanımda OpenCV'yi (~44 MB) PyPI'den indirir.
- Telefondan kullanım yalnızca yerel ağda çalışır, internet üzerinden erişilemez. Telefon bağlanamıyorsa: Windows izin sorarsa "Özel ağlar"a izin verin; Wi-Fi ağınız "Ortak" görünüyorsa Windows Ayarlar › Ağ'dan "Özel" yapın.
- Görsel düzenleyici her şeyi bilgisayarda yapar; görseller hiçbir servise gönderilmez.
- Telif hakkı olan içerikleri yalnızca kişisel kullanım için ve sitenin kurallarına uygun şekilde indirin.

## Lisans
Bu proje MIT Lisansı altında lisanslanmıştır. Ayrıntılar için `LICENSE` dosyasına bakın.

Free code signing provided by SignPath.io, certificate by SignPath Foundation.

---

## English

[Türkçe](#tektıkla--medya-ve-yapay-zekâ-stüdyosu) · **English**

**TekTıkla — Media and AI studio**

> ### Farewell note: TekTıkla will no longer be updated
>
> Hello,
>
> Let me say it plainly: **TekTıkla will not get any new versions or updates from now on.** The project ends here. Please don't get me wrong: I'm not giving up software development, and I keep making new apps. This is just the last page of TekTıkla's story.
>
> **How did it start?** It all began with a small idea: "Let me paste a link and have it download in one click." In the first days it was only a video downloader. Then, the more I used it, the more new needs came up: an AI that writes summaries, editing that picks Reels clips from a long video, dubbing, thumbnail and image generation, a file converter, a watchlist, use from a phone, an Android app and an image editor. A tool of a few lines turned into a small studio that speaks 13 languages. Every line of it was written with great joy, and often late into the night.
>
> **Last version:** [v3.0.0](https://github.com/burakkayadev/TekTikla/releases/tag/v3.0.0). The installer, the portable zip and the Android app stay on that page and can still be downloaded.
>
> **What happens from now on? (To be honest)**
> - There will be no new features or bug fixes.
> - The download engine (yt-dlp) gets outdated as sites change. In the app, the **Settings › Update the download engine** button usually fixes this without a new version, but at some point some sites may stop working.
> - The "update available" notice in the app will no longer bring a new version.
> - Signing in with GitHub and e-mail was not finished; only Google sign-in works. The account was optional anyway: the app works with all its features without one.
> - Phone use and the Android app work on the same Wi-Fi while TekTıkla is open on the computer. I never had the chance to try the Android app on a real phone, so don't be surprised if something goes wrong.
>
> **The source code is open and MIT-licensed.** Anyone who likes the idea and wants to carry it on or make their own version can fork the repository and develop it as they wish.
>
> **Thank you.** Heartfelt thanks to everyone who downloaded TekTıkla, tried it, reported bugs, gave it a star and bought me a coffee. The best thing about software is making someone's day a little easier. If TekTıkla made a video, a clip or a minute easier for you, then this work was worth it. See you in new projects.
>
> **A small reminder:** Download copyrighted content only for personal use and in line with the sites' rules.
>
> Goodbye, and I wish you many productive days.
>
> **Burak** ([@burakkayadev](https://github.com/burakkayadev)) · [burakkayadev.com](https://burakkayadev.com) · [X](https://x.com/burakkayadev) · [Instagram](https://www.instagram.com/burakkayadev/) · If you'd like to buy me a coffee: [buymeacoffee.com/burakkayadev](https://buymeacoffee.com/burakkayadev)

**Download · Create · Edit.**

Paste a link (or just copy it) and TekTıkla detects the video; download it in the quality you want, as MP3 or with subtitles. With AI, get a summary of a video without watching it, cut edited Reels/TikTok clips from a long video, generate and edit a thumbnail, dub a video into another language and convert files to other formats. You can use all of it from your phone too. The interface is available in 13 languages.

### Download

**[Download the latest version (Windows 10/11)](https://github.com/burakkayadev/TekTikla/releases/latest)** — download and run the `TekTikla-Setup-<version>.exe` file on that page.

**Android app (optional):** `TekTikla-Android.apk` on the same page. It lets you use TekTıkla on your computer from your phone: scan the QR code to connect, send links from YouTube/Instagram/TikTok with *Share*, and results are saved straight to the Gallery. TekTıkla must be open on the computer and both devices must be on the same Wi-Fi (Android 10 or later). It can also be used without installing the app, from the phone's browser.

### Installation (for users)

Run `TekTikla-Setup-<version>.exe` and press **Install**; that's all:

- No administrator rights are needed; it installs to the `%LOCALAPPDATA%\Programs\TekTıkla` folder and is added to the Start menu and the desktop.
- On first launch, FFmpeg and (if Node.js is not on the computer) Deno for YouTube are downloaded **automatically**; the user doesn't have to press anything.
- To uninstall: *Settings > Apps > TekTıkla > Uninstall*.
- Because the exe is unsigned, Windows SmartScreen may say "Unknown publisher": **More info > Run anyway**.
- The interface uses Windows' WebView2 component (it comes with Windows 10/11; if it is missing, the installer warns you).

### Features

| Tab | What it does |
|---|---|
| **Download** | Analyzes the link: every quality (144p–8K, with estimated sizes), MP4/MKV/WEBM, MP3/M4A/OPUS/FLAC/WAV, the site's subtitles or your own .srt/.vtt/.ass file (embedded / burned into the video / separate .srt), downloading a section, downloading the thumbnail at the highest resolution, listing similar videos. **Playlist / channel:** every video is listed; search and pick the ones you want, or get them all with **Download all**. Quick Download and Quick MP3 download without waiting for the analysis. |
| **Downloads** | Queue: live progress, speed, time left, cancel, try again, open the file / show in folder. 1–4 jobs at a time. Reels and dubbing jobs appear here too. |
| **Watchlist** | Videos you'll watch later wait in order and aren't lost even when the app closes. A playlist link adds each video separately; to watch / watched, your own order or shortest first. If you signed in with Google, it pulls your YouTube *Watch later* and *Liked videos* lists in one click. |
| **Reels** | **Reels from video:** AI reads the speech and finds the moments most likely to be watched, with their scores (also works without a key); each clip is turned into vertical 9:16: smart crop with face tracking, blurred background or center crop, animated captions highlighted word by word (Pop / Karaoke / Box / Clean), a hook title in the first 3 seconds, silence cutting, dynamic zoom, a progress bar, a username watermark, background music that is lowered automatically during speech, social media loudness (-14 LUFS). Each clip gets a cover image and a ready description + tags file. **Reels from idea:** write the idea (or paste your own text), and AI writes the script, voices it with a free Edge voice and fills the scenes with stock video (Pexels, free key), AI images or AI video (Higgsfield, paid). |
| **Image** | Generate a **thumbnail** or a free-form **image** from an idea: 16:9 YouTube, 9:16 Reels, 1:1, 4:5. The title is always written sharp and bold on top of the image (with correct Turkish capitals), and the text can be changed later in one click. The background can be generated with AI, or you can use the analyzed video's thumbnail or your own image. Services from free to paid: Pollinations (no key), Cloudflare (~95 free per day), Gemini Nano Banana (paid), Higgsfield SOUL (paid). **Edit image:** crop (preset ratios), rotate, flip, straighten; exposure, brightness, contrast, highlights/shadows, temperature, saturation, vibrance, clarity, vignette, grain and auto enhance; 12 filters; text (15 fonts, outline, shadow, boxed label, Turkish capitals), rectangle, circle, arrow, line, emoji, pen/highlighter; pixelate or blur faces, license plates or addresses; layers, undo/redo, before/after. Saves as JPG, PNG, WEBP or AVIF. |
| **Convert** | Converts images (WEBP, PNG, JPG, AVIF, GIF, BMP, TIFF, ICO, PDF; iPhone HEIC photos open too), video (MP4, WEBM, MKV, MOV, GIF or audio only) and audio (MP3, M4A, WAV, FLAC, OGG, OPUS). Presets (Instagram, WhatsApp, fit for e-mail…), quality and size (Full HD, 2K, 4K, custom), rotate, trim, frame rate, remove/normalize audio (-14 LUFS), mono, remove location and device info, combine images into a single PDF, add a whole folder, before/after comparison. Just drag and drop files onto the window. |
| **Use from phone** | Use TekTıkla on your computer from your phone's browser on the same Wi-Fi or from the Android app: scan the QR code; the computer does the downloading, Reels, dubbing, converting and image editing, and the result lands on your phone. Only devices on your home network that know the pairing code can connect; it is off by default (sidebar › *Use from phone*). |
| **Dubbing** | Translates a video into another language and voices it: Edge voices (free, no key) or Gemini TTS (free tier); every sentence is read on time, the original audio is lowered in the background, and the original audio is kept as a second track along with subtitles in the target language. With **ElevenLabs**, dubbing that keeps the speaker's own voice (limited per month and watermarked on the free plan). |
| **AI Studio** | **Video summary:** by reading the subtitle transcript (or, if there is none, as with X/Twitter, by transcribing the audio on your computer): a one-sentence summary, a general summary, key points and topic tags. **Comment summary:** from the 300 most-liked comments: what people liked, criticism, reported problems and the solutions in the comments, frequently asked questions. **Video ideas:** 6 content ideas with a title, an opening line and a flow, either similar to (not a copy of) a link or from a topic you type. |
| **AI Subtitles** | If *AI subtitles* is turned on while downloading, the video's speech is translated into the chosen language (Turkish, English, German… 15 languages) and added as subtitles: embedded, burned into the video or as a separate .srt. If the video has no subtitles, the speech is transcribed for free on your computer with Whisper (a ~190 MB model downloads on first use). |
| **History** | Searchable download history. |
| **Settings** | Optional account (e-mail, Google or GitHub; everything works without signing up), interface language (13 languages; also asked on first launch), download folder, themes and fonts, collapsible sidebar (Ctrl+B), clipboard watching, parallel downloads, speed limit, default formats, embedding thumbnail/info, SponsorBlock, browser cookies, **Services** (Pollinations, Cloudflare, Pexels, ElevenLabs, Higgsfield keys; each labeled free or paid), yt-dlp and app updates. |

### Publishing a new release

1. Bump `APP_VERSION` in `tektikla/__init__.py` (e.g. `3.1.0`). The update source is `GITHUB_REPO` in the same file.
2. Build `Kurulum\TekTikla-Setup-3.1.0.exe` and `Kurulum\TekTikla-3.1.0-win64.zip` with **`kurulum_olustur.bat`** (or `build_release.py`).
3. Optional: build `Kurulum\TekTikla-Android.apk` with `build_apk.py` (requires JDK 21 and the Android SDK; the signing key is not in the repository, it is kept in `D:\Android\keys` and must be backed up).
4. Commit and push the changes; on GitHub use **Releases > Draft a new release** (or `gh release create v3.1.0 …`): tag `v3.1.0`, attach the three files and publish. The APK must be named exactly `TekTikla-Android.apk`; the QR code in the app points to `releases/latest/download/TekTikla-Android.apk`.

Installed copies of TekTıkla check the latest Release at startup; if there is a new version, "Update available" appears in the sidebar, and the app downloads it in one click (verifying it with SHA-256), installs it silently and restarts. When sites change, Settings > yt-dlp > Update is enough to update just the download engine; there is no need to publish a new version.

### Development

```bash
kurulum.bat                 # creates .venv and installs the dependencies
TekTıkla.bat                # runs from source
kurulum_olustur.bat         # builds Kurulum\TekTikla-Setup-<version>.exe
```

Diagnostics: `TekTikla.exe --selftest <link> <folder>` tries component setup, analysis, a video download with subtitles and an MP3 download, and writes the result to `<folder>\selftest.txt`.

```
tektikla.py              entry point
tektikla/app.py          window (pywebview + WebView2)
tektikla/api.py          UI ↔ Python bridge, download queue, clipboard watching
tektikla/web/            UI (index.html, style.css, app.js; studio.js, convert.js, watch.js, editor.js…)
tektikla/web/editor.js   image editor (WebGL color adjustments, layers, export)
tektikla/web/remote.js   phone site: HTTP layer that replaces the pywebview bridge
tektikla/engine.py       download engine (yt-dlp + FFmpeg: quality, MP3, embedding/burning subtitles, sections)
tektikla/ai.py           AI video summary, comment summary, video ideas
tektikla/llm.py          AI services (Gemini, Claude Haiku)
tektikla/subtitles.py    reading, merging and AI translation of timed subtitles, .srt
tektikla/transcribe.py   speech to text (whisper.cpp)
tektikla/tools.py        automatic FFmpeg/Deno setup, yt-dlp updates
tektikla/updater.py      app updates through GitHub Releases
tektikla/config.py       settings, history, API keys encrypted with DPAPI
tektikla/studio_api.py   bridge for the Reels / Image / Dubbing tabs, service keys, preview server
tektikla/reels.py        finding the best moments, clip editing, Reels from idea
tektikla/captions.py     animated word-by-word captions (ASS)
tektikla/words.py        word-timed transcript (YouTube subtitles / Whisper), silence cutting
tektikla/vision.py       face tracking for smart crop (OpenCV downloads on first use)
tektikla/imagegen.py     image generation and thumbnail design
tektikla/tts.py          voice-over (Edge, Gemini TTS, ElevenLabs)
tektikla/dublaj.py       dubbing (translation + timed voice-over / ElevenLabs)
tektikla/services.py     external service clients (Pollinations, Cloudflare, Pexels, Gemini, ElevenLabs, Higgsfield)
tektikla/media.py        FFmpeg helpers and the base of queue jobs
tektikla/convert.py      file converter (Pillow + FFmpeg)
tektikla/watchlist.py    watchlist
tektikla/account.py      optional account (Firebase Authentication)
tektikla/remote.py       use from phone: local network server, pairing code, sending/receiving files
tektikla/qr.py           QR codes (support, phone connection)
tektikla/i18n.py         interface language; translations in tektikla/web/i18n/*.json
dev/i18n_extract.py      collects the strings to translate; dev/i18n/*.txt -> dev/i18n_build.py -> JSON
installer/setup.py  installer/uninstaller
build_release.py    builds the app + installer exe
build_apk.py        builds and signs the Android app (android/)
server/welcome/     welcome e-mail (Google Apps Script, 13 languages)
```

### Good to know

- DRM-protected services (Netflix, Disney+, Spotify, etc.) technically cannot be downloaded.
- For sites that require signing in (e.g. Vimeo, age-restricted videos), sign in in your browser and choose that browser in Settings > Browser cookies.
- For AI summaries and subtitle translation, choose a service in Settings > Artificial Intelligence:
  - **Google Gemini (free):** get a key without a credit card at [aistudio.google.com/apikey](https://aistudio.google.com/apikey). On the free tier, Google may use the text you send to improve its products.
  - **Claude Haiku 5.5:** paid but very cheap; the cost is charged to the key owner's Anthropic account.
- Speech to text (Whisper) runs entirely on your computer; the audio is not sent anywhere.
- Studio services (Settings > Services), from free to paid:
  - **Pollinations:** free images without a key (slow, small logo in the corner); no logo with a free account.
  - **Cloudflare Workers AI:** ~95 FLUX images per day with a free account.
  - **Pexels:** vertical stock videos with a free key (Reels from idea).
  - **Edge voices:** completely free voice-over without a key (Microsoft Edge's online voice service).
  - **Gemini:** TTS on the free tier; image generation (Nano Banana) is paid.
  - **ElevenLabs:** on the free plan ~10,000 characters / ~5 min of watermarked dubbing per month, no commercial use; paid after that.
  - **Higgsfield:** paid only (pay as you go) AI images and video.
- Smart crop (face tracking) downloads OpenCV (~44 MB) from PyPI on first use.
- Use from phone works only on the local network; it cannot be reached over the internet. If the phone cannot connect: if Windows asks for permission, allow "Private networks"; if your Wi-Fi network shows as "Public", set it to "Private" in Windows Settings › Network & internet.
- The image editor does everything on your computer; images are not sent to any service.
- Download copyrighted content only for personal use and in line with the site's rules.

### License
This project is licensed under the MIT License. See the `LICENSE` file for details.
