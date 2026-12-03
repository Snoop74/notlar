# Notlar

Blog tarzı kişisel not sitesi. Site public repoda (GitHub Pages) durur, notlar ayrı bir **private** repoda `.md` dosyası olarak saklanır.

## Nasıl çalışıyor?

- Site sadece HTML ve JS'den oluşur, sunucu yok.
- Tarayıcı, senin verdiğin **fine-grained token** ile GitHub API üzerinden private repoya bağlanır:
  - **Okuma:** GraphQL ile tek istekte `notes/` klasöründeki tüm dosyalar ve içerikleri çekilir.
  - **Yazma / düzenleme / silme:** REST Contents API kullanılır (her işlem bir commit olur).
- Token sadece kendi tarayıcının `localStorage`'ında durur, repoya hiçbir zaman yazılmaz.
- Siteyi bulan biri boş bir sayfa görür. Token olmadan notlara erişemez.

## Kurulum

1. **Data reposu:** GitHub'da `notlar-data` adında **Private** bir repo oluştur. "Add a README" kutusunu işaretle, çünkü repo boş olmamalı.
2. **Site reposu:** `notlar` adında **Public** bir repo oluştur ve bu klasördeki dosyaları yükle (`index.html`, `manifest.webmanifest`, `icon.svg`, `README.md`).
3. **Pages'i aç:** Repo → Settings → Pages → Source: *Deploy from a branch* → `main` / `(root)`. Birkaç dakika sonra site `https://snoop74.github.io/notlar/` adresinde yayında olur.
4. **Token oluştur:** GitHub → Settings → Developer settings → Personal access tokens → **Fine-grained tokens** → Generate new token. Ayarlar:
   - Repository access: **Only select repositories** → `notlar-data`
   - Permissions → Repository → **Contents: Read and write** (başka izin verme)
   - Expiration: istediğin süre (dolunca yeni token oluşturup ayarlara girmen yeterli)
5. Siteyi aç → ⚙ → kullanıcı adı, `notlar-data`, `main` ve token'ı gir. Bu adımı her cihazda bir kez yap.
6. Telefonda tarayıcı menüsünden **Ana ekrana ekle** seçeneğiyle uygulama gibi kullanabilirsin.

## Özellikler

- **Etiketler:** Not içinde `#atölye` ya da `#fikir` yazman yeterli (Obsidian ile aynı mantık). Üstte görünen etiketlere tıklayınca notlar filtrelenir.
- **Hızlı not modu (⚡):** Başlık ve tarih alanları gizlenir, sadece yazma alanı kalır. Ana ekrana eklenen ikon bu modda açılır (`?quick`).
- **Isı haritası:** Hangi günler not aldığını gösterir. Ayrıca seri, bu ay ve toplam not sayısını görürsün. Bir güne tıklayınca o günün notları listelenir.
- Arama, düzenleme, silme ve markdown desteği.

## Not formatı

`notes/2026-12-03-193012.md`:

```markdown
---
title: "Başlık"
date: 2026-12-03T19:30:12+03:00
---
Markdown içerik…
```

Bunlar düz markdown dosyaları. İleride data reposunu Obsidian vault'una klonlayıp okuyabilirsin.
