# Yeni Sürüm Yayınlama (Otomatik Güncelleme)

Kasalardaki ikinci ekran uygulaması güncellemeleri **bu reponun GitHub Releases** sayfasından alır:
<https://github.com/iaydogdu/easyrest-second-screen-clean/releases>

Kod ve yayın aynı repodadır (`iaydogdu/easyrest-second-screen-clean`). Repo açık olduğu için
kasalar güncellemeyi token olmadan indirir.

## Nasıl çalışır?

- `package.json` → `build.publish` ayarı, `npm run publish` ile oluşan kurulumu bu reponun Releases'ına yükler.
- `main.js` → `autoUpdater.setFeedURL` aynı reponun **Latest** sürümüne ve içindeki `latest.yml` dosyasına bakar.
- Kurulu uygulama açılıştan 5 sn sonra, sonra **5 dakikada bir** güncelleme kontrol eder.
- Yeni sürüm bulunca arka planda indirir. **Ekran boşa düşünce** kurar ve yeniden başlar:
  - açık sipariş yok **ve** 2 dk'dır POS'tan istek gelmemiş,
  - ya da 30 dk hiç istek gelmemiş (POS `/clear` göndermeden kapandıysa),
  - ya da uygulama kapanırken.
- Taslak (draft) sürümler kasalara **gitmez**; sadece yayına alınan "Latest" sürüm gider.

## Gerekenler (bir kere)

- Node.js + `npm install` yapılmış proje.
- GitHub CLI (`gh`) kurulu ve repoya yazma yetkisi olan hesapla giriş yapılmış:
  ```powershell
  gh auth status
  ```
  Giriş yoksa: `gh auth login`

## Adımlar

### 1. Kod hazır mı?

```powershell
git checkout main
git pull
git status
```

`git status` temiz olmalı. Değişiklikler commit'lenip `main`'e push'lanmış olmalı.

İstersen önce geliştirme modunda dene (ikinci monitörde tam ekran açılır, logoya 5 kez tıklayınca kapanır):

```powershell
npm start
```

### 2. Sürüm numarasını artır

Son sürümü gör:

```powershell
gh release list -R iaydogdu/easyrest-second-screen-clean -L 3
```

Bir sonraki numarayı ver (örnek 0.2.11 → 0.2.12):

```powershell
npm version 0.2.12 --no-git-tag-version
```

Bu komut `package.json` ve `package-lock.json` içindeki sürümü değiştirir. Ekranın sağ altındaki sürüm
etiketi de buradan gelir.

> Sürüm numarası her zaman bir öncekinden **büyük** olmalı; yoksa kasalar güncellemeyi görmez.

### 3. Sürüm değişikliğini commit + push et

```powershell
git add package.json package-lock.json
git commit -m "v0.2.12"
git push origin main
```

> **Önemli:** Bu adımı yayından **önce** yap. Yayın sırasında oluşan `v0.2.12` tag'i `main`'in o anki
> son commit'ine bağlanır. Push edilmezse tag bir önceki commit'i gösterir (v0.2.7–v0.2.9'da böyle oldu).

### 4. Derle ve taslak olarak yükle

```powershell
$env:GH_TOKEN = gh auth token; npm run publish
```

Birkaç dakika sürer. Sonunda GitHub'da **taslak** bir `v0.2.12` sürümü açılır; içinde 3 dosya olmalı:

- `easyRest-Second-Screen-Setup-0.2.12.exe`
- `easyRest-Second-Screen-Setup-0.2.12.exe.blockmap`
- `latest.yml`

Kontrol:

```powershell
gh release view v0.2.12 -R iaydogdu/easyrest-second-screen-clean
```

Kurulum dosyası yerelde de `dist\` klasöründe durur (elle kurulum için kullanılabilir).

### 5. Yayına al

> Yayına aldığın anda kasalar en geç 5 dakika içinde güncellemeyi görür ve ekran boşa düşünce
> yeniden başlar. Mümkünse yoğun olmayan bir saatte yayınla.

GitHub'da Releases sayfasından taslağı açıp **Publish release** de, ya da:

```powershell
gh release edit v0.2.12 -R iaydogdu/easyrest-second-screen-clean --draft=false --latest
```

Kontrol (yeni sürüm `Latest` görünmeli):

```powershell
gh release list -R iaydogdu/easyrest-second-screen-clean -L 3
```

## Sorun çıkarsa

- **`npm run publish` "GH_TOKEN" hatası veriyor:** `gh auth status` ile giriş yapılmış mı bak, 4. adımı aynı satırla tekrar çalıştır.
- **"release already exists" / dosya zaten var:** Aynı numarayla daha önce taslak açılmış. Ya o taslağı GitHub'dan sil, ya da sürüm numarasını bir artır.
- **Hatalı sürüm yayına çıktı:** Yayını geri almak kasaları eski sürüme döndürmez. Düzeltmeyi yapıp **daha yüksek** numarayla yeni sürüm yayınla.
- **Bir kasa güncellenmiyor:** Uygulamanın kasada açık olduğundan ve internete (github.com) erişebildiğinden emin ol. Sağ alttaki sürüm etiketine ya da tepsi simgesinin menüsüne bakarak hangi sürümde olduğunu gör.

## Sürüm geçmişi

| Sürüm | Değişiklik |
|-------|------------|
| 0.2.11 | Uygulama görev çubuğundan kalkıp gizli simgelere (tray) taşındı; Alt+F4 ile kapanma engellendi (IBY-1057). |
| 0.2.10 | Güncelleme kontrolü 5 dk; güncelleme ekran boştayken kurulur; sürüm etiketi gerçek sürümü gösterir; "Kasa Kapalıdır" ekranı (`POST /kasa-durumu`); arka plan resmi yerel önbelleği. |
