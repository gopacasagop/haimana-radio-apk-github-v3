# Haimana Radio • DJ GOP Ovidiu Studio (Web + Android APK)

Această arhivă conține proiectul **Capacitor** pregătit pentru a construi automat un fișier **APK Android** direct pe **GitHub** (fără Android Studio instalat local), precum și fișierul `www/index.html` adaptat pentru **desktop, mobil și HTTPS**.

## Structura proiectului
- `www/index.html` — aplicația web adaptată (poți urca acest fișier și direct pe serverul tău HTTPS).
- `www/manifest.json` — manifest PWA pentru instalare ca aplicație pe telefon din browser.
- `capacitor.config.json` — configurare Android cu `androidScheme: "https"` și `cleartext: false`.
- `.github/workflows/build-apk.yml` — script automat GitHub Actions care compilează APK-ul.

## Cum generezi APK-ul pe GitHub (3 pași)
1. Creează un repository nou pe **GitHub** (poate fi Public sau Private).
2. Dezarhivează acest ZIP și încarcă **toate fișierele** (inclusiv folderul ascuns `.github`) în repository-ul tău, pe branch-ul `main`.
3. Intră în tab-ul **Actions** al repository-ului -> selectează **Build Android APK (Haimana Radio)** -> apasă **Run workflow** (sau așteaptă să termine rularea automată).
   - După ~3-4 minute, intră pe rularea verde (✅) și descarcă arhiva **Haimana-Radio-APK** din secțiunea **Artifacts**. Înăuntru găsești `app-debug.apk`.

## Notă importantă despre CORS pe serverul HTTPS
Pentru ca **orga de lumini (FFT)** să reacționeze la sunetul live în browser și în APK, serverul tău HTTPS (`https://haimanaradio.go.ro`) trebuie să trimită antetul:
```
Access-Control-Allow-Origin: *
```
pe rutele `/live`, `/api/status` și `/video/api/status`. Dacă antetul lipsește, aplicația are acum fallback automat și **va reda sunetul în continuare**, doar fără animația FFT.
