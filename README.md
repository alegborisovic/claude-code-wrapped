# Claude Code Wrapped 2026 🎁

Spotify Wrapped gibi, ama Claude Code için. Tek bir prompt ile bu yıl Claude Code'u nasıl kullandığının özetini çıkar: kaç token yaktın, kaç saat çalıştın, en çok neyle uğraştın, Claude Code kişiliğin ne. Sonunda story'de paylaşabileceğin 3 farklı tasarımda kart alırsın.

Hazırlayan: [@emreileai](https://instagram.com/emreileai)

## Nasıl kullanılır?

1. Bilgisayarında **Claude Code**'u boş bir klasörde aç. Terminal kullanmıyorsan Claude masaüstü uygulamasının **Code** sekmesi de olur.
2. Aşağıdaki prompt'u kopyala (kod bloğunun sağ üstündeki kopyala butonu) ve yapıştır. İstersen ilk satıra kendi Instagram kullanıcı adını yaz.
3. Claude Code izin sorduğunda **Yes** de. Hiçbir dosyanı değiştirmiyor, sadece kayıtlarını okuyup görsel üretiyor.
4. Bitince masaüstünde `claude-code-wrapped-2026` klasörü açılır. Story'ni izle, en sonda paylaşmak istediğin kartı seç.

> ⚠️ claude.ai sohbetinde veya telefondaki Claude uygulamasında **çalışmaz**. Veriler senin bilgisayarında, onları sadece bilgisayarındaki Claude Code okuyabilir.

## Prompt

```text
Instagram kullanıcı adım (isteğe bağlı, boş bırakabilirsin): @

Benim için "Claude Code Wrapped 2026" hazırla: Spotify Wrapped tarzında, Instagram story formatında yıllık kullanım özetim. Sonunda story'de paylaşabileceğim 3 farklı tasarımda paylaşım kartı olsun. Soru sorma.

KURALLAR
- Sadece oku. Hiçbir dosyayı değiştirme, silme veya taşıma. Hiçbir veriyi internete gönderme.
- Her sayıyı kodla hesapla, tahmin yok. Hesaplanamayan metriğin kartını atla.
- Gizlilik: Hiçbir yerde tam dosya yolu, bilgisayar kullanıcı adı, API anahtarı, .env içeriği, e-posta veya şifre olmasın. Promptlarımdan alıntı yapma, sadece temalarını özetle. Paylaşım kartlarında proje adı ve dosya adı da olmasın (dosyalar sadece uzantı olarak geçebilir).

ORTAM
Kullanıcıdan hiçbir kurulum isteme. Python 3 varsa onu kullan (sadece standart kütüphane). Yoksa Node.js, o da yoksa PowerShell (Windows) ile hesapla. Script'leri geçici bir klasöre yaz. Yüklü bir Chrome/Edge/Brave varsa onu kullan (Mac'te /Applications altına bak). Hiçbiri yoksa Playwright kur.

VERİ KAYNAKLARI (~/.claude içinde, Windows'ta %USERPROFILE%\.claude)
1. projects/**/*.jsonl → oturum kayıtları (alt klasörlerdeki subagents dosyaları dahil, recursive tara)
2. history.jsonl → yazdığım promptların geçmişi (varsa)
3. stats-cache.json → Claude Code'un kendi istatistik önbelleği (varsa)
Önce her kaynağın kapsadığı en eski ve en yeni tarihi bul. 2026 kayıtlarını filtrele, saatleri yerel saat dilimime çevir.

HESAPLANACAKLAR
- Token: Assistant satırlarındaki message.usage alanı (input, output, cache_creation, cache_read). Her message.id'yi bir kez say, modeli "<synthetic>" olanları atla. cache_read'in toplam içindeki yüzdesini de hesapla.
- Benim mesajlarım: type "user" olan, elle yazılmış metinler. tool_result, isMeta, isSidechain, isCompactSummary olanları, "<command-", "<system-reminder", "Caveat:", "[Request interrupted" ile başlayanları ve subagents dosyalarını hariç tut.
- Aktif saat: Her oturumdaki zaman damgalarını sırala, ardışık iki kayıt arasındaki boşluk 15 dakikadan kısaysa o süreyi topla.
- Oturum sayısı, aktif gün sayısı, en uzun seri (art arda gün), en yoğun gün, en uzun oturum.
- En aktif saat ve haftanın en yoğun günü. Gece kuşu oranı: 00:00–05:59 arasında yazdığım mesajların yüzdesi.
- En çok çalışılan projeler: cwd alanına göre, aktif saate göre ilk 5 (sadece klasörün kısa adı).
- En çok dokunulan dosyalar: Edit/Write/MultiEdit çağrılarındaki input.file_path alanına göre ilk 5 (sadece dosya adı). Favori uzantıyı da bul.
- Yazılan satır: Write aracındaki content, Edit aracındaki new_string ve MultiEdit'teki her edits[].new_string alanının satır sayısı. tool_use id başına bir kez say.
- En çok kullanılan araçlar ve en sık çalıştırılan ilk 5 terminal komutu (sadece ilk kelime: npm, git, python...). Alt ajan sayısı: subagents klasörlerindeki .jsonl dosyaları.
- Model payları: Tekil yanıt sayısına göre. Adları sadeleştir ("claude-opus-4-8-…" → "Opus 4.8").
- Duygu sayaçları (büyük/küçük harf duyarsız, sadece benim mesajlarım): "teşekkür|sağol|eyvallah|thanks" geçen mesaj sayısı ve "çalışmıyor|olmadı|hala|neden|not working" geçen mesaj sayısı.
- Promptlarımın temaları: Promptlarımı oku, en çok ne için kullandığımı 4-6 kategoride yüzdelerle özetle (örn. "bug avı %30, yeni özellik %25").
- Claude Code kişiliğim: Verilere dayanan eğlenceli bir arketip adı (örn. "Gece Yarısı Refactorcısı") ve iki cümlelik açıklama.

KARTLARDAKİ CÜMLELER (Spotify gibi)
Her kartta rakamın yanında, benim verime özel tek bir kısa cümle olsun. Kurallar: Bana "sen" diye hitap et. Esprili ve samimi ol ama zorlama olmasın. En fazla 12 kelime kullan. Sadece gerçek veriye dayan. Klişe tekrar etme, her kartın cümlesi farklı bir yapıda olsun.
Ton örnekleri (bunları kopyalama, kendi cümlelerini yaz):
- "Herkes uyurken sen saat 02:00'de deploy ediyordun."
- "36 gün boyunca bir gün bile ara vermedin. Saygı."
- "Claude'a 48 kez teşekkür ettin. O da seni unutmayacak."

İMZA (her paylaşım kartında ve story'nin kapanış kartında, değiştirmeden)
- En alt ortada, y=1600–1650 arasında, tek satır: "Kendi Wrapped'ını yap → @emreileai"
- Hemen altında, daha küçük ve soluk: "fan yapımı · resmi değil"
- Okunaklı olsun (en az 30px, zemine göre yeterli kontrast) ama rakamlarla yarışmasın. Tasarımın kendi fontunu ve renklerini kullansın.
- En üstte kullanıcı adımı yazdıysam, paylaşım kartlarının sol üst köşesinde (y≈230) küçük harflerle onu göster. Boşsa bu alanı tamamen boş bırak.

ÇIKTI
Masaüstünde "claude-code-wrapped-2026" klasörü:
- wrapped.html → story deneyimi
- paylas-1-terminal.jpg, paylas-2-wrapped.jpg, paylas-3-fis.jpg → 1080x1920 paylaşım kartları

A) STORY DENEYİMİ (wrapped.html, tek dosya, kendi içinde bağımsız)
- 9:16 dikey kartlar, her kart tam ekran. Ok tuşları, tıklama ve dokunma ile geçiş olsun, story'deki gibi üstte ilerleme çubukları bulunsun.
- Spotify Wrapped estetiği: Cesur ve büyük tipografi, her kartta farklı canlı renkler, büyük geometrik şekiller, rakamlar ekrana gelirken sayarak artsın, hafif animasyonlar. Hiçbir şirket logosu kullanma.
- Kart sırası: 1) Kapak ("2026'da Claude Code ile…") 2) Toplam aktif saat 3) Toplam token ("≈ N roman" karşılaştırması, 1 roman ≈ 120.000 token, altında "%X'i önbellekten") 4) Oturum + aktif gün + en uzun seri 5) En aktif saat ve gün 6) Top 5 proje 7) Top 5 dosya + yazılan satır 8) Favori araçlar ve komutlar 9) Favori model 10) Sen ve Claude (teşekkür ve "çalışmıyor" sayacı) 11) Ne için kullandım (tema yüzdeleri) 12) Claude Code kişiliğim 13) Kapanış: Tek karede en önemli 6 rakam + imza 14) "Hangisini paylaşmak istersin?"
- 14. kart: Üç paylaşım kartının küçük önizlemesi yan yana dursun. Birine dokununca tam ekran açılsın, altında "İndir" butonu olsun. Görselleri HTML'in içine base64 olarak göm, böylece indirme her tarayıcıda çalışır.
- Veri 2026'nın tamamını kapsamıyorsa kapakta küçük bir notla kaç günlük veriye dayandığını yaz (örn. "Son 34 günün verisiyle").

B) PAYLAŞIM KARTLARI (her biri 1080x1920, içerik y=220–1650 arasında, kenarlardan 90px boşluk)
Üçünde de aynı veri olsun: toplam token, aktif saat, en uzun seri, yazılan satır, favori model, kişilik unvanı, veri aralığı. Üçünde de İMZA bölümündeki imza olsun.

1) TERMİNAL: Ekranın tamamı koyu bir terminal oturumu (#0E0F12, hafif tarama çizgileri). Pencere çerçevesi yok. Font JetBrains Mono, metin krem #EDEAE0, ikincil metin gri #7D7A73, vurgu neon lime #C6F432. Her bölüm "$" ile başlayan bir komutun çıktısı olsun: "$ claude-wrapped --year 2026", "$ tokens" (piksel bloklardan dev lime rakam), "$ activity" (her günün bir kare olduğu GitHub tarzı ısı haritası), "$ stats" (noktalarla hizalı anahtar…değer satırları), "$ models" (████░░ çubuklar), "$ whoami" (büyük lime renkte unvan). İmzanın hemen üstünde yanıp sönen imleç bloğu ▌ olsun.

2) WRAPPED: Spotify Wrapped'ın paylaşım özet kartı havasında. Canlı iki renkli zemin ve büyük geometrik şekiller. Üstte büyük bir kişilik unvanı. Ortada iki sütun: "Top Modeller" ve "Top Araçlar" (numaralı, kalın). Altta iki büyük rakam bloğu: "Token" ve "Aktif Saat". Font Archivo Black + Inter.

3) FİŞ: Koyu zemin üzerinde, kenarları tırtıklı (kesilmiş kağıt gibi), hafif eğik krem bir termal yazıcı fişi. Font Space Mono. Fişin üstünde "CLAUDE CODE · 2026 YIL SONU FİŞİ", tarih aralığı, "Kasiyer: [favori model]" yazsın. Kalemler noktalarla hizalı adet/değer satırları olsun: aktif saat, oturum, mesaj, yazılan satır, dokunulan dosya, terminal komutu, alt ajan, teşekkür, "çalışmıyor". Altında çift çizgi ve kalın büyük harflerle "TOPLAM: X milyar token". Sonra "Ödeme: Sabır ile", kişilik unvanı, dekoratif bir barkod ve "Yine bekleriz ♥". İmza fişin altında, koyu zeminin üzerinde dursun.

Paylaşım kartlarını HTML/CSS ile yaz. Headless tarayıcıyla ekran görüntüsünü al (--window-size=1080,1920 --virtual-time-budget=8000) ve JPEG'e çevir (Mac'te sips, diğerlerinde Pillow). Sonra her görsele kendin bak: Taşan, kesilen ya da üst üste binen yazı varsa ya da imza eksik veya okunaksızsa düzeltip yeniden üret. Metinler Türkçe olsun. Sayılarda Türk biçimi kullan (1.234.567 ve 4,2).

BİTİŞ
wrapped.html dosyasını varsayılan tarayıcıda aç. Sonra bu sohbete kutu çizgileriyle (╭─╮ │ ╰─╯) derli toplu bir özet yaz: en önemli rakamlar, kişilik unvanı ve klasörün yeri.
```

## Sık sorulanlar

**Rakamlarım neden düşük çıktı?**
Claude Code, oturum kayıtlarını varsayılan olarak 30 gün sonra siliyor. Bu yüzden çoğu kişide sadece son bir ayın verisi bulunuyor. Gelecek yılın Wrapped'ı tam olsun istiyorsan `~/.claude/settings.json` dosyasına şu satırı ekle:

```json
"cleanupPeriodDays": 3650
```

(Değeri `0` yapma, o zaman kayıtlar hiç tutulmaz.)

**Token sayım neden milyarlarca?**
Claude Code aynı bağlamı tekrar tekrar önbellekten okuyor ve bu okumalar da token olarak sayılıyor. Story'de bunun yüzde kaçının önbellekten geldiğini görebilirsin.

**Görseli telefona nasıl atarım?**
Mac'te AirDrop ile gönderebilirsin. Diğer cihazlarda görseli kendine WhatsApp ya da Telegram'dan atman yeterli.

**Verilerim bir yere gönderiliyor mu?**
Hayır. Prompt sadece bilgisayarındaki dosyaları okuyor ve sonuçları yine bilgisayarına kaydediyor. Paylaşım kartlarında proje adı, dosya adı ya da mesaj içeriği yer almıyor. Yine de paylaşmadan önce bir göz at.

---

Fan yapımıdır, Anthropic ile bağlantısı yoktur. Beğendiysen paylaştığın story'de [@emreileai](https://instagram.com/emreileai)'yi etiketle 🧡
