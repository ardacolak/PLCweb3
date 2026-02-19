# Sayfa Bölümleri – Tasarım Rehberi

Her bölüm kendi **section** (kutu) içinde. Bölüm bazında farklı tasarım yapmak için aşağıdaki ID ve yapıyı kullanabilirsiniz.

---

## 1. Hero
- **ID:** `#hero`
- **İçerik:** Başlık, açıklama, CTA butonları (sol); istatistik kartı + “Entegre Teknolojiler” marquee (sağ). Arka planda full-bleed görsel.
- **Arka plan:** `bg-zinc-950` + bir div ile arka plan görseli (Unsplash, mask’li).

---

## 2. About (Indust.One Nedir?)
- **ID:** `#about`
- **İçerik:** Sol: “Endüstriyel IoT'nin Yapay Zeka Gücü” + paragraf + 4 özellik kutusu (PLC, LLM, ThingsBoard, Uzaktan Erişim). Sağ: endüstri paneli fotoğrafı + yüzen ikonlar.
- **Arka plan:** `bg-zinc-950` + hafif blur orblar.

---

## 3. Projects (Gerçek Zamanlı İzleme Paneli)
- **ID:** `#projects`
- **İçerik:** Başlık “Gerçek Zamanlı İzleme Paneli”. Sol: laptop/slider mockup. Sağ: dairesel sistem akış diyagramı (Fabrika, PLC, Cloud, Panel, AI, Kontrol).
- **Arka plan:** Gradient `from-black via-gray-900 to-cta/20` + blur orblar.

---

## 4. Video (Üretiminizi Dijitalleştirin)
- **ID:** `#video`
- **İçerik:** Üstte başlık + kısa metin + “Detaylı Bilgi” butonu. Altta video thumbnail (tıklanınca modal’da oynar).
- **Arka plan (videolu kısım için):**
  - **Section arka planı:** Tam genişlik, section yüksekliği (`py-24` ≈ 6rem üst/alt). Şu an: `bg-gradient-to-r from-black via-black to-gray-900/50` + `bg-black/40` + sol/sağ ve ortada blur orblar. Partiküller gizli.
  - **Video “kutusu”:** Thumbnail + oynatıcı `max-w-5xl` (≈ 1024px) ortada; kendi çerçevesi (rounded-2xl, gölge). Section arka planı bu kutunun **dışında** kalan alanı doldurur.
- **Tasarım notu:** Videolu kısım için tasarım derken:
  - Sadece **section arka planını** değiştirirseniz: gradient, renk, desen, hafif görsel vb. tüm #video alanını kaplar; video kutusu ortada kalır.
  - Sadece **video kutusunun etrafını** (çerçeve, gölge, kenar boşluğu) değiştirirseniz: `max-w-5xl` içindeki div’e class ekleyip orayı tasarlayabilirsiniz.
  - İkisini birlikte kullanabilirsiniz: section’a genel atmosfer, video kutusuna özel çerçeve/arka plan.

---

## 5. Features (Akıllı Fabrika Yönetimi)
- **ID:** `#features`
- **İçerik:** Başlık + alt başlık. 6 adet özellik kartı (2x3 grid): Gerçek Zamanlı İzleme, Tahminsel Bakım, Uzaktan Kontrol, Akıllı Alarm, Detaylı Raporlama, Özelleştirilebilir Dashboard. Her kart kendi “kutu” (rounded, border, gölge).
- **Arka plan:** `bg-black` + kenarlarda hafif cta blur.

---

## 6. FAQ
- **ID:** `#faq`
- **İçerik:** “Merak Ettikleriniz” + accordion sorular.
- **Arka plan:** `bg-gradient-to-b from-black to-gray-900` + blur orblar.

---

## 7. Contact (Demo / İletişim)
- **ID:** `#contact`
- **İçerik:** Demo metni + iletişim bilgileri + form.
- **Arka plan:** `bg-gradient-to-br from-black via-gray-900 to-cta/10`.

---

## Özet: “6 bölüm” derken

- **Ana sayfa bölümleri** 7 tane: Hero, About, Projects, Video, Features, FAQ, Contact. Her biri kendi `<section id="...">` kutusu; her bölüm için ayrı tasarım yapabilirsiniz.
- **Sadece “kart” anlamında 6 kutu** derseniz: bunlar **#features** içindeki 6 özellik kartıdır; her birine ayrı tasarım uygulanabilir.

**Videolu kısım (#video) için:** Section’ın arka planı tam genişlik ve section boyunca. Video oynatıcı ortada `max-w-5xl`. Arka plan tasarımını section’daki div’lere (gradient, blur, renk) göre yaparsanız, videonun “etrafındaki” alanı tam kontrol edersiniz.
