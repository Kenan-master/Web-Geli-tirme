# TaskFlow Web

Ekip görevlerini takip etmek için yazılmış küçük bir görev panosu. React, Vite ve Tailwind CSS ile hazırlandı. Veriler tarayıcının LocalStorage alanında saklanır, sunucu gerekmez.

## Neler yapabiliyor

- Görev ekleme
- Görevleri durumuna göre üç sütunda listeleme (Bekliyor, Devam ediyor, Tamamlandı)
- Görevi düzenleme ve durumunu değiştirme
- Görev silme (silmeden önce onay sorar)
- Başlık/açıklamada arama, önceliğe ve kişiye göre filtreleme
- Kullanıcılar sayfası: ad, soyad, e-posta, telefon numarası ve ülke ile kullanıcı ekleme, düzenleme, silme
- Ad ve soyadın baş harfi otomatik büyük yazılır (ör. Aslı Bilgin)
- Görevler listeden seçilen kullanıcıya atanır
- Özet sayfasında duruma, önceliğe ve kişiye göre sayılar
- Çok dilli arayüz: Türkçe, English, Deutsch, Français, Español, العربية (seçim tarayıcıda hatırlanır)

## Kullanılan teknolojiler

- React 18
- Vite
- Tailwind CSS 4
- LocalStorage

## Kurulum

```bash
git clone <repo-adresi>
cd taskflow-web
npm install
npm run dev
```

Terminalde yazan adresi (genelde `http://localhost:5173`) tarayıcıda aç.

Yayına hazır dosyaları üretmek için:

```bash
npm run build
```

## Klasör yapısı

```
taskflow-web
├── public
├── screenshots
└── src
    ├── Components
    ├── Interfaces
    ├── Pages
    ├── hooks
    ├── i18n
    ├── App.jsx
    ├── index.css
    └── main.jsx
```

- `Components`: Header, LanguageSwitcher, FilterBar, TaskColumn, TaskCard, TaskForm, UserCard, UserForm
- `Pages`: BoardPage (pano), UsersPage (kullanıcılar) ve SummaryPage (özet)
- `Interfaces`: görev ve kullanıcı alanları, ülke listesi, form doğrulaması
- `hooks`: LocalStorage ile çalışan `useTasks` ve `useUsers`
- `i18n`: çeviri dosyası ve dil seçimini tutan context

## Netlify ile yayına alma

1. Projeyi GitHub'a yükle.
2. Netlify'da **Add new site → Import an existing project** de ve GitHub reposunu seç.
3. Build command `npm run build`, publish directory `dist` olmalı (`netlify.toml` bunları zaten içeriyor).
4. **Deploy** de. Çıkan adres proje teslim linkindir.

## Ekran görüntüsü

Uygulamanın ekran görüntüsü `screenshots` klasöründedir.
