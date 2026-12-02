# MAVUŞ — Yöresel Sofra Planlayıcı

Kars ve Ardahan yöresel lezzetlerini odağına alan, alışveriş listesi oluşturma ve takip etme amaçlı **React + Vite** web uygulaması. MAVUŞ kurgusal bir eğitim markasıdır.

## Özellikler
- Ürün ekleme, düzenleme, silme
- Kategori ve miktar seçimi
- Tamamlandı işaretleme
- Arama ve durum filtreleme
- İlerleme göstergesi ve özet kartları
- `localStorage` ile tarayıcıda kalıcı kayıt
- Telefon ve masaüstüne uyumlu tasarım

## Teknolojiler
- React 18, Vite 6, JavaScript (ES6+), HTML5, CSS3
- Tarayıcı LocalStorage API'si

## Kurulum
```bash
npm install
npm run dev
```
Tarayıcıda terminalde verilen yerel adresi açın. Üretim sürümü için `npm run build` komutu `dist/` klasörünü üretir.

## Netlify dağıtımı
1. Bu klasörü GitHub'da **public** depoya yükleyin.
2. Netlify'da **Add new site → Import an existing project → GitHub** yolunu izleyin.
3. Build command: `npm run build`; publish directory: `dist`.
4. Oluşan canlı adresi ve public GitHub repo bağlantısını proje teslim formuna girin.

## Veri modeli
Her kayıt: `{id, name, category, quantity, unit, checked}`. Liste `mavus_items` anahtarıyla saklanır. Sunucu/veritabanı kullanılmaz.

## Yapay zekâ desteği
ChatGPT, problem tanımı, ekran akışı, React bileşenleri, LocalStorage işlevleri, responsive CSS, hata riskleri ve README taslağı için kullanılmıştır. Kodların son kontrolü ve canlı dağıtım kullanıcı tarafından yapılmalıdır.

## Proje ekran görüntüsü
`MAVUS_Web_Proje_Ekran_Goruntusu.png` dosyası teslim paketinde bulunur.

## Etik not
Bu bir ders projesidir; gerçek ürün satışı, organik sertifikası veya menşe garantisi iddiası içermez. Marka ismi bir aile hatırasına ithaf edilmiştir.
