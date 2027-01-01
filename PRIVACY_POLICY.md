# Privacy Policy / Politika privatnosti za Txtura

[English](#english) | [Srpski](#srpski)

**Last updated / Poslednje ažuriranje:** January 1, 2027 / 1. januar 2027.  
**Document Version / Verzija dokumenta:** 3.0  
**Application / Aplikacija:** Txtura (Package: `com.txtura`)  
**Copyright Holder / Developer / Programer:** Arpad Vengrin  
**Contact / Kontakt:** vengrinarpad@gmail.com

---

<a id="english"></a>
# Privacy Policy — English

## 1. Introduction

This Privacy Policy explains in detail how the mobile application **Txtura** (hereinafter: "Application", "we", "us") accesses, uses, processes, and protects your data.

Txtura is built around **Privacy by Design**. It operates as a Default SMS and MMS messaging application for Android. **By default, all user data is processed and stored exclusively locally on your device.** The Application operates no developer servers and does not transmit, sell, rent, or share your personal data, messages, contacts, SIM metadata, or media with any third parties. Optional local Wi-Fi Phone ↔ Tablet pairing communicates strictly directly between your own two devices on your local network with end-to-end encryption, and optional cloud backup to your own private Google Drive (`appDataFolder`) is strictly opt-in and end-to-end encrypted on your device before upload.

---

## 2. Data We Process and Permissions Used

To provide reliable SMS/MMS messaging and companion features, Txtura requests specific system permissions on your device.

### 2.1. Permissions Requested on First Launch

1. **SMS and MMS Messages (`READ_SMS`, `SEND_SMS`, `RECEIVE_SMS`, `RECEIVE_MMS`, `RECEIVE_WAP_PUSH`):**
   - **Purpose:** Core functionality of a Default SMS/MMS handler—reading existing message history, receiving incoming messages in real time, composing and sending SMS/MMS messages (including optional carrier MMS read reports when enabled), performing 100% on-device verification code (OTP) recognition and malicious link checks, and updating home screen widgets.
   - **Processing:** Performed 100% locally on your device via Android's official Telephony provider and an encrypted local database. Messages are never uploaded to external servers.

2. **Contacts (`READ_CONTACTS`):**
   - **Purpose:** Displaying contact names, initials, and profile photos instead of raw phone numbers in conversations, contact search, and the Single Contact home screen widget.
   - **Processing:** Read-only local access on your device by default. Your address book is never uploaded to developer servers or shared with third parties. Only if you explicitly enable optional end-to-end encrypted (E2EE) features are limited contact fields transferred under your control: (a) optional **Local Wi-Fi Phone ↔ Tablet Pairing** syncs up to 500 contact entries (display name and phone number) directly to your own paired tablet over your local LAN with AES-256-GCM encryption; and (b) optional **Google Drive Cloud Backup** (`appDataFolder`) stores conversation display labels (`contactName`) inside your client-side AES-256-GCM password-encrypted backup archive.

3. **Notifications (`POST_NOTIFICATIONS` on Android 13+):**
   - **Purpose:** Showing local system notifications for incoming SMS/MMS messages, quick replies, and delivery statuses.
   - **Processing:** Local Android `NotificationManager`.

4. **Default SMS App Role (`ROLE_SMS`):**
   - **Purpose:** Required by the Android operating system so Txtura can reliably send, receive, mark read, and manage SMS/MMS messages.

---

### 2.2. On-Demand Permissions (Requested Only When You Trigger the Feature)

1. **Dual SIM / Multi-SIM Support (`READ_PHONE_STATE`):**
   - **Purpose:** Detecting active SIM cards (`SIM 1` / `SIM 2`), displaying SIM badges inside message bubbles, allowing instant 1-tap `SIM 1 ↔ SIM 2` switching in the conversation composer, and choosing a default sending SIM in Settings.
   - **When requested:** Never requested on first launch; requested strictly on-demand if you tap the SIM selector or enable Dual SIM in *Messaging & Network* settings.
   - **Processing:** Read locally via `SubscriptionManager` / `TelephonyManager`. No SIM identifiers, phone numbers, or carrier metadata ever leave your device.

2. **Camera (No `CAMERA` Permission Required):**
   - **Purpose:** Capturing a photo for MMS delegates directly to the system camera app (`ACTION_IMAGE_CAPTURE`), flash alerts use the system torch API (`setTorchMode`), and optional Phone ↔ Tablet QR code scanning uses the zero-permission Google Play Services Code Scanner. Txtura **does not declare or request** the `CAMERA` permission.
   - **Processing:** Captured photos are temporarily cached locally for compression and EXIF metadata removal before MMS sending; scanned pairing QR payloads are processed strictly locally in memory.

3. **Microphone & Voice Recording (`RECORD_AUDIO`):**
   - **Purpose:** Recording voice messages to send as MMS audio attachments.
   - **When requested:** Requested explicitly only when you start recording a voice message. On Android 13+, if Android automatically grants this permission due to `ROLE_SMS`, Txtura proactively revokes it (`revokeSelfPermissionOnKill`) until you explicitly use voice recording.
   - **Processing:** Audio is encoded strictly locally on-device for MMS delivery.

4. **Calendar (`READ_CALENDAR`):**
   - **Purpose:** Selecting and sharing calendar event details inside a message.
   - **When requested:** Only when you explicitly tap "Calendar event" in the attachment menu.

5. **Location (`ACCESS_COARSE_LOCATION`, `ACCESS_FINE_LOCATION`):**
   - **Purpose:** Inserting a shareable Google Maps or OpenStreetMap link with your current coordinates into an SMS draft when you tap *Share location*.
   - **When requested:** Never requested on first launch and never used in the background (`ACCESS_BACKGROUND_LOCATION` is not declared). Triggered strictly on-demand in the foreground after displaying a **Prominent In-App Disclosure** dialog explaining how location data is used.
   - **Processing:** Coordinates are fetched 100% locally on your device via Android `LocationManager` with zero location history, zero telemetry, and zero developer servers. The generated map URL is only sent to a recipient through your mobile carrier if you explicitly choose to send the SMS.

---

### 2.3. Home Screen Widgets, On-Device Link Safety, Optional Local Wi-Fi Pairing, Optional Google Drive Backup & Network Permissions

- **Home Screen Widgets (`Txtura Messages`, `Txtura Unread Messages`, `Txtura Contact`, `Txtura Contacts Grid`) & Selectable App Icons:** Widgets display local conversation summaries, unread counts, and optional downsampled contact photos strictly on your device (excluding locked Hidden Chats threads), adapting transparency via `WallpaperManager.getWallpaperColors(FLAG_SYSTEM)` with **no storage permissions**. Users can optionally disable contact photos on widgets in *Appearance & Display*, switching widgets to initials. Switching between Txtura's 12 selectable home screen app icons updates only local Android launcher component preferences (`<activity-alias>`) when you leave the app, with zero extra permissions and zero off-device communication.
- **On-Device Malicious Link Inspection & Optional Online Verification:** By default, links inside messages are checked **100% locally on your device** using heuristic rules (suspicious TLDs, phishing/typosquatting patterns, punycode, shorteners) with zero network requests. You may optionally enable *"Identify malicious websites in messages"* (disabled by default, requiring explicit consent in an in-app Prominent Disclosure dialog) to verify extracted URLs over HTTPS: extracted hostnames are queried against Cloudflare Security DNS (`security.cloudflare-dns.com`), and untrusted or shortened links undergo redirect, TLS certificate, and bounded landing-page checks directly against the destination server. Before contacting destination servers, Txtura automatically **strips URL `userInfo`, query parameters (`?…`), and fragments (`#…`)** so sensitive tokens or parameters inside SMS links are not transmitted; sender phone numbers, contacts, and surrounding message text are never sent. Restoring a backup **never silently re-enables** this feature—renewed explicit consent is always required. Verified safe links become clickable hyperlinks that prompt you to either open in your default browser or copy to clipboard.
- **Serbian Emergency Alerts ("Pronađi me" / AMBER Alert):** Incoming SMS bulletins from the official Serbian "Pronađi me" missing child alert system (`PRONADJI ME`, `pronadjime.mup.gov.rs`) are detected 100% locally on-device and escalated to high-priority emergency notifications with a dedicated alert tone and lock-screen visibility, without transmitting alert or recipient data off-device.
- **Optional Local Wi-Fi Companion Pairing (Phone ↔ Tablet):** You may optionally pair a SIM-less tablet with your phone over your local Wi-Fi network or mobile hotspot to sync conversations and send SMS, MMS, and voice messages through your phone.
  - **Zero Cloud Servers:** All communication stays strictly within your private local network (enforced by private LAN IP validation) using Android Network Service Discovery (`_txtura._tcp.`), `ACCESS_WIFI_STATE`, and a visible foreground service (`FOREGROUND_SERVICE_REMOTE_MESSAGING`) while active.
  - **Authenticated End-to-End Encryption:** Pairing uses an out-of-band 256-bit pre-shared key exchanged only via QR code (or manual paste), ephemeral ECDH P-256 + HKDF-SHA256 forward-secret session keys, mutual HMAC-SHA256 handshake confirmation, directional **AES-256-GCM** encryption with monotonic packet sequence numbers, single-tablet pinning, and local Android Keystore storage.
- **Optional Google Drive Cloud Backup (`drive.appdata`):** You may optionally connect your own Google account inside *Settings → Data & Storage* via Android's official Google Play Services `AuthorizationClient` (with explicit OAuth 2.0 user consent) to back up and restore your messages and app settings.
  - **Restricted Scope:** Txtura requests only the non-sensitive `https://www.googleapis.com/auth/drive.appdata` scope, which grants access exclusively to a hidden, app-specific folder on your Google Drive. Txtura cannot view, read, modify, or delete any of your other Google Drive files.
  - **End-to-End Encryption:** Every backup uploaded to Google Drive is encrypted client-side on your device using **AES-256-GCM** with salted **PBKDF2-HMAC-SHA256** (100,000 iterations) derived from a backup password you choose. Neither the developer nor Google can decrypt your backup without your password.
  - **Optional Automatic Schedule:** If you enable Daily or Weekly automatic backups (with optional Wi-Fi-only and while-charging constraints via Android `WorkManager`), your chosen backup password is stored strictly locally on your device in `noBackupFilesDir`, encrypted by an **Android Keystore AES-256-GCM** hardware-backed key.
  - **Google API Services User Data Policy (Limited Use):** Txtura's use and transfer of information received from Google APIs strictly adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements. Google Drive access is used solely to store, restore, or delete your own encrypted Txtura backup file upon your explicit request.
- **Chat Media Hub:** Tapping a conversation name filters photos, links, documents, and highlighted messages from the conversation's already available local message history. No new permission or server is used. A link is handed to the external browser only when you tap it; attachment files open only in an app you choose.
- **Protected local export:** Before each local encrypted backup export and each readable TXT or PDF conversation export, Android asks you to confirm with biometrics or your device PIN/pattern/password. If no secure device credential or enrolled biometric is available, the export does not start. After confirmation, Android's system file picker lets you choose the destination. Backup and conversation data are processed locally; conversation exports use no new permission, and readable TXT/PDF files are not encrypted by Txtura. The backup remains encrypted with the password you choose; storage and sharing are under your control.
- **Android Conversation Bubbles:** Eligible personal conversation notifications can include Android's native bubble metadata using the existing local conversation shortcut. The Android system and your notification settings control whether a bubble appears. Bubbles are omitted when Metadata Minimization is enabled; no new permission or SDK is used.
- **100% Offline On-Device AI (`ML Kit GenAI Prompt API` / Gemini Nano via Android AICore):** On supported devices, optional **Summarize**, **Suggest reply**, **Translate last message**, and **Shorter / More formal draft rewrite** actions can be disabled in *Settings → Chat & Gestures* and run entirely locally on your phone using Android's system AICore runtime and Gemini Nano. Message text is never uploaded to the developer or cloud AI servers. If you tap **Report AI output**, the flagged response is removed locally and your own email app is opened only if you explicitly choose to send anonymous feedback voluntarily (nothing is sent automatically). If you request the feature before the on-device model is installed, Android AICore handles the model download on demand; on unsupported devices, the feature is hidden automatically.
- **Pay Parking by SMS, Smart Parking Timer, Offline Package Tracker, Archive Conversations, MMS Storage Saver, Android Auto (Tier 2), NBS IPS Payment QR (Serbian), Message Reminders, Emoji Reaction Order & Shareable Profile Cards:** Saved license plates, city parking zones, active **Smart Parking Timer** sessions (including manual duration, configurable reminder lead time before expiry, boot restoration, and silent ongoing countdown notification), per-message reminders, archived thread flags and auto-unarchive setting (**Archive Conversations** keeps threads out of your main inbox without deleting them), manual parcel delivered/active overrides, custom emoji reaction bar order, Offline AI preference, monthly MMS auto-cleanup toggle, split-pane ratio, and local sender/safety overrides are stored strictly locally on your device (and included in encrypted Local and optional Google Drive backups). Sending a parking SMS, tapping **Extend** (after confirmation), or sending an SMS emoji reaction always transmits a standard SMS solely through your mobile carrier. **Offline Package & Parcel Tracker** analyzes courier and postal SMS updates 100% locally on-device with zero external courier API calls. **MMS Storage Saver** scans and—only after your explicit confirmation, or once a month via local `WorkManager` if you explicitly enable **Auto-clean monthly**—deletes old cached/system MMS media attachment parts (filtered by Images, Voice, Cache, or All) while strictly keeping all SMS/MMS text messages, SMIL layouts, databases, backups, and wallpapers intact. **Android Auto** notification-powered messaging (Tier 2) uses standard local `MessagingStyle` notifications and a dedicated background service (`AutoMessagingActionService`) for Direct Reply and Mark-as-Read with zero extra permissions and zero developer servers. When using Txtura in Serbian, NBS IPS QR detection and QR image generation run 100% locally with zero network or banking API calls. Shareable *My Txtura Profile* cards are rendered locally and include only user-selected aggregate counts—never contact names, phone numbers, or message text.
- **Themes, Live Txturas, Bubble Styles & 50-Language Localization:** All built-in themes, 44 animated and static Txturas (including GPU-accelerated AGSL shaders on Android 13+), 8 message bubble styles, and all 50 supported interface languages are bundled and rendered 100% locally on your device with zero network requests.
- **Optional One-Time In-App Purchases (`com.android.vending.BILLING`):** Txtura uses the official Google Play Billing Library solely to display localized pricing, process optional one-time non-consumable purchases (individual premium themes, background Txturas, launcher icons, message bubble styles, thematic packs, and the All-Access Pass), and restore previously bought items via Google Play. **No subscriptions are offered.** All payment methods, invoices, and financial data are handled exclusively by Google Play under Google's Privacy Policy; Txtura and the developer never receive, process, or store your payment card numbers, billing address, or financial details. Owned product identifiers (SKUs) are verified locally on-device (including offline RSA purchase signature and app integrity verification) and cached strictly locally in **Android Keystore AES-256-GCM** encrypted, integrity-sealed storage so unlocked visual styles continue working 100% offline without developer servers.
- **Google Play review and update services:** The official Play In-App Review SDK may offer its Google Play-managed review dialog after at least 14 distinct days of active use and a quiet foreground session; the threshold is stored locally. Google Play controls whether the dialog is shown and collects any review directly; Txtura does not receive the review text or rating. Flexible In-App Updates and periodic update checks continue to use the existing Play SDK. These services use the existing network permission. Txtura contains **no analytics, no telemetry, and no ad SDKs**.
- **Backup Contents & Local-Only Device Signals:** Optional encrypted backups (local file or user's Google Drive `appDataFolder`) include app settings, conversations, `contactName` labels, embedded custom wallpapers, and attachment *metadata* (`uri`, `mimeType`, `caption`/filename, `durationMs`)—never raw voice audio bytes, `.ics` calendar payloads, or Play Billing purchase tokens. On-device sensors (`TYPE_GRAVITY` / `TYPE_ACCELEROMETER`) are read ephemerally in memory solely for the decorative glass specular tilt effect. `TelephonyManager` reads only carrier operator, roaming flag, and ISO country code locally (never IMEI, IMSI, MAC address, or Advertising ID). Self-package version checks (`getPackageInfo`) and the fixed `<queries>`-scoped root-manager check run strictly locally on-device.

---

## 3. Sharing Data with Third Parties

Txtura **does NOT share, sell, or rent** your personal data to any third parties, advertisers, or analytics providers.

- **Mobile Carriers:** When you send an SMS or MMS, message content and recipient phone numbers are transmitted through your mobile carrier's infrastructure as part of standard telecom service under your carrier agreement.
- **Optional Third-Party URL Safety Inspection:** Only if you explicitly opt in to *"Identify malicious websites in messages"*, extracted hostnames are queried ephemerally via Cloudflare Security DNS (`security.cloudflare-dns.com`), and sanitized URLs (scheme, host, port, and path only—query parameters, fragments, and `userInfo` stripped) are checked via HTTPS against destination/redirect servers for malware and phishing protection. No sender numbers, contacts, or message text are shared.
- **Google Play Billing and In-App Review:** Optional purchases are processed by Google Play. If the Play review dialog is offered, Google Play manages it and receives the rating or review directly; Txtura does not receive that feedback. Txtura never sends messages, contacts, or personal content as part of either feature.
- **External Browser:** If you explicitly tap a verified hyperlink and choose *"Open in default browser"*, Android hands that URL to your chosen web browser app.
- **Zero Tracking SDKs:** Txtura does not include Google Analytics, Firebase Analytics, Facebook SDK, ad networks, or any user-tracking libraries.

---

## 4. Data Security & Protection

1. **Encrypted Local Storage:** Local application data is protected with **SQLCipher (AES-256)** encryption.
2. **Hardened Manifest (`allowBackup="false"`):** Prevents unencrypted ADB or system cloud extraction of sensitive SMS/MMS messages.
3. **Encrypted Local & Google Drive Backups:** Both local backups and optional Google Drive (`appDataFolder`) backups are encrypted client-side with **AES-256-GCM** using salted **PBKDF2-HMAC-SHA256** (100,000 iterations) key derivation from your password. When scheduled automatic Google Drive backups are enabled, the backup password is protected locally with an Android Keystore AES-256-GCM key.
4. **EXIF Metadata Minimization:** Photos sent via MMS automatically have sensitive EXIF metadata (such as GPS coordinates and camera model) stripped before transmission.
5. **Sensitive Clipboard & Biometric Lock:** Copied OTP verification codes are flagged as sensitive (`EXTRA_IS_SENSITIVE` on Android 13+), and optional biometric/PIN lock, salted PBKDF2 Hidden Chats PIN hashing, plus screenshot blocking (`FLAG_SECURE`) protect physical access.

---

## 5. Data Retention & Deletion

- **Full User Control:** Deleting any message or conversation permanently removes it from local app storage once emptied from Trash (with configurable auto-delete retention, default 30 days, plus optional 24-hour OTP auto-cleanup).
- **Local Wi-Fi Pairing Removal:** Unpairing a phone or tablet in *Settings → Pair Phone & Tablet* immediately stops the local foreground service, revokes the pairing keys, and clears synced companion conversations stored on the tablet.
- **Google Drive Backup Deletion:** If you use optional Google Drive Cloud Backup, you can permanently delete your remote encrypted backup file or disconnect Google Drive at any time in *Settings → Data & Storage* (which also cancels scheduled backups and deletes the local Keystore-wrapped password).
- **Uninstallation & Purchase Restoration:** Uninstalling Txtura erases all internal databases, widget bindings, preferences, local purchase entitlement cache, Keystore-wrapped secrets, and cached files from your device. Your optional Google Play one-time purchase records remain safely associated with your Google account so you can restore unlocked themes, Txturas, bubble styles, and icons anytime after reinstalling.

---

## 6. Children's Privacy

Txtura is not directed to children under 13 (or the minimum age required in your jurisdiction). Because the Application does not collect personal data on servers, we do not knowingly collect or process children's personal data.

---

## 7. Your Rights (GDPR & Privacy Laws)

Under the GDPR and applicable data protection laws, you have the right to access, modify, delete, and export your data. Because Txtura stores all data exclusively on your device and never on central servers, you exercise all of these rights directly inside the Application (including encrypted local backup export and message deletion).

---

## 8. Changes to This Privacy Policy

We may update this Privacy Policy when new features are introduced or to reflect legal requirements. Updates take effect upon publication in the repository or application with an updated revision date.

---

## 9. Contact

If you have any questions or concerns regarding this Privacy Policy:
- **Email:** vengrinarpad@gmail.com
- **Author:** Arpad Vengrin

---

<a id="srpski"></a>
# Politika privatnosti (Privacy Policy) — Srpski

## 1. Uvod

Ova Politika privatnosti detaljno opisuje kako mobilna aplikacija **Txtura** (u daljem tekstu: „Aplikacija“, „mi“, „nas“) pristupa, koristi, obrađuje i štiti korisničke podatke.

Txtura je dizajnirana sa osnovnim principom privatnosti na prvom mestu. Aplikacija funkcioniše kao podrazumevana aplikacija za obradu tekstualnih (SMS) i multimedijalnih (MMS) poruka na Android operativnom sistemu. **Podrazumevano se svi podaci korisnika obrađuju i čuvaju isključivo lokalno na korisnikovom uređaju.** Aplikacija ne koristi servere programera i ne prenosi, ne prodaje niti deli vaše lične podatke, poruke, kontakte, podatke o SIM karticama ili medije sa trećim stranama. Opciono lokalno povezivanje telefona i tableta preko Wi-Fi mreže odvija se isključivo direktno između vaša dva uređaja uz potpuno šifrovanje, a opciona rezervna kopija na vašem sopstvenom Google Drive nalogu (`appDataFolder`) potpuno je izborna i šifrovana na samom uređaju pre slanja.

---

## 2. Podaci koje obrađujemo i dozvole koje aplikacija koristi

Da bi pružila pouzdanu funkcionalnost slanja i prijema poruka i pratećih opcija, Txtura zahteva pristup određenim sistemskim dozvolama na vašem uređaju.

### 2.1. Dozvole koje se traže pri prvom pokretanju aplikacije

1. **SMS i MMS poruke (`READ_SMS`, `SEND_SMS`, `RECEIVE_SMS`, `RECEIVE_MMS`, `RECEIVE_WAP_PUSH`):**
   - **Svrha:** Osnovna funkcionalnost aplikacije kao podrazumevanog SMS/MMS klijenta – čitanje postojećih razgovora, prijem dolaznih poruka u realnom vremenu, sastavljanje i slanje poruka (uključujući opcione potvrde čitanja za MMS kada su uključene), 100% lokalno prepoznavanje jednokratnih sigurnosnih kodova, lokalna provera bezbednosti internet adresa i prikaz u vidžetima.
   - **Način obrade:** Obrada se vrši 100% lokalno na vašem uređaju preko zvaničnog Android Telephony provajdera i šifrovane lokalne baze. Podaci se nikada ne šalju na spoljne servere.

2. **Kontakti (`READ_CONTACTS`):**
   - **Svrha:** Prikaz imena kontakta, profilne fotografije i inicijala umesto samog broja telefona u listi razgovora, pretrazi kontakata i na vidžetu za pojedinačni kontakt.
   - **Način obrade:** Podrazumevano se pristupa imeniku isključivo u režimu čitanja lokalno na uređaju. Imenik se nikada ne šalje serverima programera niti trećim stranama. Samo ako izričito uključite opcione end-to-end šifrovane (E2EE) funkcije, ograničeni podaci se prenose pod vašom kontrolom: (a) opciono **Lokalno Wi-Fi povezivanje telefona i tableta** sinhronizuje do 500 unosa kontakata (ime i broj telefona) direktno na vaš upareni tablet preko lokalne mreže uz AES-256-GCM šifrovanje; i (b) opciona **Google Drive rezervna kopija** (`appDataFolder`) čuva oznake imena razgovora (`contactName`) u vašoj lokalno šifrovanoj AES-256-GCM arhivi.

3. **Obaveštenja (`POST_NOTIFICATIONS` na Android 13+):**
   - **Svrha:** Prikaz lokalnih sistemskih obaveštenja o prispeću novih SMS/MMS poruka, brzih odgovora i statusa dostave.
   - **Način obrade:** Lokalni Android `NotificationManager`.

4. **Status podrazumevane SMS aplikacije (Default SMS App Role):**
   - **Svrha:** Sistemski zahtev Android platforme kako bi aplikacija mogla bezbedno i pouzdano slati, primati i upravljati SMS/MMS porukama.

---

### 2.2. Dozvole na zahtev (traže se isključivo ako korisnik samostalno pokrene radnju)

1. **Podrška za dve ili više SIM kartica (`READ_PHONE_STATE`):**
   - **Svrha:** Detekcija aktivnih SIM kartica (`SIM 1` / `SIM 2`), prikaz SIM oznake na oblačićima poruka, trenutno prebacivanje `SIM 1 ↔ SIM 2` jednim dodirom u polju za unos i izbor podrazumevane kartice za slanje u podešavanjima.
   - **Kada se traži:** Nikada se ne traži pri prvom pokretanju; traži se isključivo na zahtev kada korisnik dodirne SIM selektor ili aktivira Dual SIM u podešavanjima *SMS i MMS mreže*.
   - **Način obrade:** Čita se lokalno preko `SubscriptionManager` / `TelephonyManager`. Nikakvi identifikatori SIM kartice niti podaci operatera ne napuštaju uređaj.

2. **Kamera (bez posebne `CAMERA` dozvole):**
   - **Svrha:** Snimanje fotografije za MMS oslanja se direktno na sistemsku aplikaciju kamere (`ACTION_IMAGE_CAPTURE`), svetlosni odziv koristi sistemsku funkciju za blic (`setTorchMode`), a opciono skeniranje QR koda za povezivanje telefona i tableta koristi ugrađeni skener Google Play usluga bez potrebe za dozvolom kamere. Aplikacija **ne zahteva i ne poseduje** `CAMERA` dozvolu u manifestu.
   - **Način obrade:** Fotografija se privremeno čuva u internoj memoriji aplikacije radi smanjenja veličine i uklanjanja podataka o lokaciji (EXIF) pre slanja kao MMS, dok se očitani QR kod obrađuje isključivo lokalno.

3. **Mikrofon i snimanje zvuka (`RECORD_AUDIO`):**
   - **Svrha:** Snimanje glasovnih poruka radi slanja u formi audio MMS priloga.
   - **Kada se traži:** Tek kada korisnik pokrene snimanje glasovne poruke. Na Android 13+ uređajima, ukoliko sistem automatski dodeli ovu dozvolu zbog uloge `ROLE_SMS`, Txtura je automatski opoziva (`revokeSelfPermissionOnKill`) dok korisnik samostalno ne pokrene snimanje.
   - **Način obrade:** Zvučni zapis se enkodira isključivo lokalno na uređaju.

4. **Kalendar (`READ_CALENDAR`):**
   - **Svrha:** Odabir i deljenje detalja o događaju iz kalendara u poruci.
   - **Kada se traži:** Isključivo na eksplicitni klik na opciju „Događaj iz kalendara“ u meniju priloga.

5. **Lokacija (`ACCESS_COARSE_LOCATION`, `ACCESS_FINE_LOCATION`):**
   - **Svrha:** Umetanje deljivog Google Maps ili OpenStreetMap linka sa vašim trenutnim koordinatama u nacrt SMS poruke kada dodirnete *Podeli lokaciju*.
   - **Kada se traži:** Nikada se ne traži pri prvom pokretanju i nikada se ne koristi u pozadini (`ACCESS_BACKGROUND_LOCATION` nije deklarisana). Traži se isključivo na zahtev u prvom planu tek nakon prikaza jasnog **obaveštenja i saglasnosti u aplikaciji (Prominent Disclosure)**.
   - **Način obrade:** Koordinate se preuzimaju 100% lokalno na uređaju putem Android `LocationManager`-a bez istorije kretanja, bez telemetrije i bez servera programera. Generisani link mape šalje se primaocu preko vašeg mobilnog operatera samo ako sami pošaljete SMS.

---

### 2.3. Vidžeti na početnom ekranu, lokalna provera linkova, opciono lokalno Wi-Fi povezivanje, opciona Google Drive kopija i mrežne dozvole

- **Vidžeti na početnom ekranu (*Txtura poruke*, *Txtura nepročitane poruke*, *Txtura kontakt*, *Txtura mreža kontakata*) i izborne ikonice aplikacije:** Vidžeti prikazuju sažetke razgovora, broj nepročitane pošte i fotografije kontakata isključivo lokalno na uređaju (automatski izostavljajući zaključane Sakrivene razgovore), a providnost automatski usklađuju sa pozadinom ekrana pomoću sistemske funkcije `WallpaperManager.getWallpaperColors(FLAG_SYSTEM)` **bez potrebe za dozvolom pristupa skladištu**. Korisnik u podešavanjima *Izgled i prilagođavanje* može isključiti prikaz slika na vidžetima, nakon čega se prikazuju uredni obojeni inicijali. Izbor jedne od 12 ikonica menja isključivo lokalnu postavku na početnom ekranu po izlasku iz aplikacije, bez dodatnih dozvola i bez ikakvog slanja podataka van uređaja.
- **Lokalna provera bezbednosti adresa i opciona provera preko interneta:** Podrazumevano se sve internet adrese u porukama proveravaju **100% lokalno na uređaju** (sumnjive adrese, obrasci prevara, skraćene veze) bez ikakvog mrežnog saobraćaja. Opciono možete uključiti *„Identifikacija zlonamernih veb-sajtova u porukama“* (podrazumevano isključeno, uz izričitu saglasnost u dijalogu u aplikaciji): izdvojeni hostovi se proveravaju putem HTTPS-a preko Cloudflare Security DNS-a (`security.cloudflare-dns.com`), dok se nepouzdani ili skraćeni linkovi proveravaju direktno kod odredišnog servera (preusmerenja, TLS sertifikati i ograničen uvid u stranicu radi otkrivanja fišinga). Pre slanja ka odredišnom serveru, Txtura automatski **uklanja `userInfo`, query parametre (`?…`) i fragmente (`#…`)** kako osetljivi tokeni iz SMS linkova ne bi napuštali uređaj; brojevi telefona, imenik i ostatak teksta poruke nikada se ne šalju. Vraćanje rezervne kopije **nikada tiho ne uključuje** ovu opciju bez ponovne izričite saglasnosti korisnika.
- **Hitna upozorenja sistema „Pronađi me“:** Dolazna SMS obaveštenja zvaničnog sistema za pronalaženje nestale dece „Pronađi me“ u Republici Srbiji prepoznaju se u potpunosti lokalno na uređaju i oglašavaju kao hitna obaveštenja najvišeg prioriteta uz poseban prepoznatljiv zvuk uzbune, bez ikakvog deljenja podataka van uređaja.
- **Opciono lokalno povezivanje telefona i tableta preko Wi-Fi mreže:** Opciono možete povezati tablet bez SIM kartice sa telefonom preko iste lokalne Wi-Fi mreže ili pristupne tačke radi pregleda razgovora i slanja SMS, MMS i glasovnih poruka preko telefona.
  - **Bez spoljnih servera:** Sva komunikacija ostaje isključivo unutar vaše privatne lokalne mreže (uz proveru privatnih lokalnih adresa), koristeći lokalno pronalaženje uređaja (`_txtura._tcp.`), dozvolu `ACCESS_WIFI_STATE` i vidljivo trajno obaveštenje aktivne usluge (`FOREGROUND_SERVICE_REMOTE_MESSAGING`) dok su uređaji povezani.
  - **Potpuno šifrovana veza:** Povezivanje koristi 256-bitni ključ razmenjen isključivo putem QR koda (ili ručnog unosa), privremenu razmenu ključeva ECDH P-256 i HKDF-SHA256, uzajamnu HMAC-SHA256 potvrdu, zasebne AES-256-GCM ključeve sa brojačima paketa, vezivanje za jedan tablet i čuvanje u sistemskom Android Keystore skladištu.
- **Opciona Google Drive rezervna kopija (`drive.appdata`):** Opciono možete povezati svoj Google nalog u *Podešavanja → Podaci i skladište* putem zvanične usluge Google Play Services `AuthorizationClient` (uz izričitu OAuth 2.0 saglasnost korisnika) radi čuvanja i vraćanja poruka i podešavanja.
  - **Ograničeni pristup:** Txtura traži isključivo neosetljivi opseg `https://www.googleapis.com/auth/drive.appdata`, koji daje pristup samo skrivenoj fascikli rezervisanoj za aplikaciju. Txtura ne može da vidi, čita, menja niti briše bilo koje druge datoteke na vašem Google Drive nalogu.
  - **Šifrovanje na samom uređaju:** Svaka kopija pre slanja na Google Drive šifruje se lokalno na vašem uređaju pomoću **AES-256-GCM** šifrovanja sa **PBKDF2-HMAC-SHA256** (100.000 iteracija) izvođenjem ključa iz lozinke koju sami odaberete. Ni programer ni Google ne mogu pročitati sadržaj kopije bez vaše lozinke.
  - **Opcioni automatski raspored:** Ako uključite dnevno ili nedeljno automatsko čuvanje (sa opcijama samo preko Wi-Fi mreže i samo dok se uređaj puni preko Android `WorkManager`-a), vaša lozinka kopije čuva se isključivo lokalno, šifrovana **Android Keystore AES-256-GCM** ključem.
  - **Pravila ograničene upotrebe Google API usluga:** Korišćenje informacija dobijenih putem Google API-ja u aplikaciji Txtura u potpunosti je usklađeno sa pravilima ograničene upotrebe (Limited Use requirements). Pristup Google Drive nalogu koristi se isključivo za čuvanje, vraćanje ili brisanje vaše šifrovane kopije na vaš izričit zahtev.
- **Pregled medija razgovora:** Dodirom na ime razgovora prikazuju se fotografije, linkovi, dokumenti i označene poruke iz već dostupne lokalne istorije razgovora. Ne traži se nova dozvola i ne koristi se server. Link se prosleđuje spoljašnjem pregledaču samo kada ga dodirnete; prilog se otvara samo u aplikaciji koju izaberete.
- **Zaštićeni lokalni izvoz:** Pre svakog izvoza šifrovane lokalne rezervne kopije i svakog čitljivog TXT ili PDF izvoza razgovora, Android traži potvrdu biometrijom ili PIN-om/šablonom/lozinkom uređaja. Ako nema bezbednih akreditiva uređaja niti podešene biometrije, izvoz se ne pokreće. Nakon potvrde, Androidov sistemski birač datoteka omogućava izbor odredišta. Podaci bekapa i razgovora obrađuju se lokalno; izvoz razgovora ne traži novu dozvolu, a čitljive TXT/PDF datoteke Txtura ne šifruje. Bekap ostaje šifrovan lozinkom koju izaberete; čuvanje i deljenje datoteka su pod vašom kontrolom.
- **Android mehurići razgovora:** Obaveštenja podobnih ličnih razgovora mogu sadržati Android metapodatke za plutajući mehurić uz postojeću lokalnu prečicu razgovora. Android sistem i podešavanja obaveštenja odlučuju da li će se mehurić prikazati. Mehurići se izostavljaju kada je uključeno skrivanje metapodataka; ne dodaje se dozvola niti SDK.
- **100% offline AI na uređaju (`ML Kit GenAI Prompt API` / Gemini Nano preko Android AICore):** Na podržanim uređajima, opcione radnje **Sažmi razgovor**, **Predloži odgovor**, **Prevedi poslednju poruku** i **Kraće / Formalnije preformuliši nacrt** mogu se isključiti u *Podešavanja → Ponašanje četa i interakcije* i izvršavaju se u potpunosti lokalno na telefonu preko Android AICore okruženja i modela Gemini Nano. Sadržaj poruka se nikada ne šalje programeru niti AI serverima u oblaku. Ako dodirnete **Prijavi AI odgovor**, označeni rezultat se uklanja lokalno, a vaša mejl aplikacija se otvara samo ako izričito odlučite da pošaljete anonimnu povratnu informaciju (ništa se ne šalje automatski). Ako model nije instaliran, Android AICore ga preuzima na zahtev; na nepodržanim uređajima opcija se automatski sakriva.
- **Plaćanje parkinga SMS-om i pametni tajmer, lokalno praćenje pošiljki, arhiviranje razgovora, Čuvar prostora (MMS), Android Auto (Tier 2), NBS IPS QR (srpski jezik), podsetnici, redosled reakcija i deljive kartice profila:** Sačuvane registarske tablice, gradske zone parkinga, aktivni **pametni tajmer za parking** (uključujući ručno trajanje, podesivo vreme podsetnika pre isteka, obnovu alarma nakon restarta uređaja i tiho aktivno obaveštenje sa odbrojavanjem), podsetnici za poruke, oznake arhiviranih razgovora i podešavanje automatskog vraćanja (**arhiviranje** sklanja razgovore iz glavne liste bez brisanja), ručne oznake isporučenih pošiljki, prilagođeni redosled emodžija u traci reakcija, podešavanje za Offline AI, prekidač mesečnog automatskog čišćenja MMS keša, odnos podeljenog ekrana i lokalni izuzeci pošiljalaca/bezbednosti čuvaju se isključivo lokalno na uređaju (i uključeni su u šifrovane lokalne i opcione Google Drive rezervne kopije). Slanje SMS-a za parking, dodir na **Produži** (uz prozor za potvrdu) ili slanje SMS emoji reakcije uvek se obavlja kao standardna SMS poruka isključivo preko vašeg mobilnog operatera. **Lokalno praćenje pošiljki i paketa** analizira SMS obaveštenja kurirskih službi i pošte 100% lokalno na uređaju bez spoljnih API poziva. **Čuvar prostora (MMS mediji)** skenira i — isključivo nakon vaše potvrde, ili jednom mesečno lokalno preko `WorkManager`-a ako izričito uključite **Automatsko mesečno čišćenje** — briše stare keširane i sistemske MMS medijske priloge (po kategorijama Slike, Glasovne, Keš ili Sve) uz potpuno očuvanje svih SMS/MMS tekstova, SMIL zapisa, baza podataka, rezervnih kopija i pozadina. **Android Auto** razmena poruka preko obaveštenja (Tier 2) koristi standardna lokalna `MessagingStyle` obaveštenja i namenski pozadinski servis (`AutoMessagingActionService`) za direktan odgovor i označavanje pročitanog bez dodatnih dozvola i bez servera programera. Na srpskom jeziku, prepoznavanje podataka računa i generisanje NBS IPS QR slike rade 100% lokalno, bez ikakve komunikacije sa bankama ili eksternim serverima. Deljive kartice *Moj Txtura profil* generišu se lokalno i sadrže samo zbirne brojeve koje korisnik odabere — nikada imena kontakata, brojeve telefona niti sadržaj poruka.
- **Teme, pokretne Txture, stilovi oblačića i lokalizacija na 50 jezika:** Sve ugrađene teme, 44 pokretne i statične Txture (uključujući GPU-ubrzane AGSL šejdere na Androidu 13+), 8 stilova oblačića poruka i svih 50 podržanih jezika interfejsa nalaze se i obrađuju 100% lokalno na uređaju bez ikakvih mrežnih zahteva.
- **Opcione jednokratne kupovine u aplikaciji (`com.android.vending.BILLING`):** Txtura koristi zvaničnu Google Play Billing biblioteku isključivo za prikaz lokalnih cena, obradu opcionih jednokratnih (non-consumable) kupovina (pojedinačnih premium tema, Txtura, ikonica aplikacije, stilova oblačića poruka, tematskih paketa i paketa *Otključaj sve zauvek*) i vraćanje ranije kupljenih stavki sa Google Play naloga. **Aplikacija ne nudi pretplate.** Sva plaćanja, platne kartice i finansijske podatke obrađuje isključivo Google Play u skladu sa Google politikom privatnosti; Txtura i programer nikada nemaju pristup brojevima kartica, adresi naplate niti finansijskim podacima korisnika. Identifikatori kupljenih stavki proveravaju se lokalno na uređaju (uključujući oflajn RSA proveru potpisa kupovine i integriteta aplikacije) i čuvaju isključivo lokalno u **Android Keystore AES-256-GCM** šifrovanom i zapečaćenom skladištu kako bi otključani stilovi radili 100% oflajn, bez servera programera.
- **Google Play recenzije i ažuriranja:** Zvanični Play In-App Review SDK može ponuditi Google Play dijalog za recenziju nakon najmanje 14 različitih dana aktivnog korišćenja i mirne sesije u prvom planu; prag se čuva lokalno. Google Play odlučuje da li će prikazati dijalog i neposredno prima eventualnu ocenu ili tekst recenzije; Txtura ih ne dobija. Fleksibilno ažuriranje i periodična provera novih verzija nastavljaju da koriste postojeći Play SDK. Ove usluge koriste postojeću mrežnu dozvolu. Aplikacija **ne sadrži analitiku, praćenje niti reklame**.
- **Sadržaj rezervnih kopija i isključivo lokalni signali uređaja:** Opcione šifrovane rezervne kopije (lokalni fajl ili korisnikov Google Drive `appDataFolder`) uključuju podešavanja, razgovore, oznake imena (`contactName`), ugrađene korisničke pozadine i samo *metapodatke* priloga (`uri`, `mimeType`, `caption`/naziv fajla, `durationMs`) — nikada sirove glasovne snimke, `.ics` kalendarske sadržaje niti Play Billing tokene. Senzori pokreta (`TYPE_GRAVITY` / `TYPE_ACCELEROMETER`) čitaju se privremeno u memoriji isključivo za dekorativni odsjaj stakla. `TelephonyManager` čita samo naziv operatera, roming status i ISO oznaku zemlje lokalno (nikada IMEI, IMSI, MAC adresu niti AD_ID). Provera verzije sopstvenog paketa (`getPackageInfo`) i ograničena lokalna provera `<queries>` liste korenskih aplikacija izvršavaju se isključivo na uređaju.

---

## 3. Deljenje podataka sa trećim stranama

Txtura **NE deli, NE prodaje i NE iznajmljuje** vaše lične podatke bilo kojim trećim licima, marketinškim agencijama ili analitičkim kompanijama.

- **Telekomunikacioni operateri:** Prilikom slanja SMS i MMS poruka, sadržaj poruke i broj primaoca prenose se putem infrastrukture vašeg mobilnog operatera u skladu sa vašim ugovorom sa operaterom.
- **Opciona provera bezbednosti URL-ova preko trećih strana:** Samo ako izričito uključite opciju *„Identifikacija zlonamernih veb-sajtova u porukama“*, izdvojeni hostovi se prolazno proveravaju preko Cloudflare Security DNS-a (`security.cloudflare-dns.com`), a očišćeni URL-ovi (šema, host, port i putanja — bez query parametara, fragmenata i `userInfo`) proveravaju se putem HTTPS-a kod odredišnih/redirect servera radi zaštite od zlonamernih sajtova i fišinga. Brojevi pošiljalaca, kontakti i tekst poruka se ne dele.
- **Google Play naplata i recenzije:** Opcionu kupovinu obrađuje Google Play. Ako Play prikaže dijalog za recenziju, Google Play ga vodi i direktno prima ocenu ili tekst; Txtura ne dobija te podatke. Txtura ne šalje poruke, kontakte niti lični sadržaj u okviru ovih funkcija.
- **Podrazumevani pregledač:** Ako eksplicitno dodirnete bezbedan hiperlink u poruci i izaberete *„Otvori u pregledaču“*, Android prosleđuje tu adresu vašem podrazumevanom veb pregledaču.
- **Bez SDK-ova za praćenje:** Aplikacija ne koristi Google Analytics, Firebase Analytics, Facebook SDK niti bilo koje alate za praćenje korisnika.

---

## 4. Zaštita i bezbednost podataka

1. **Šifrovana lokalna baza podataka:** Osetljivi lokalni podaci zaštićeni su pomoću **SQLCipher (AES-256)** enkripcije.
2. **Hardened manifest (`allowBackup="false"`):** Sprečava neovlašćeno izvlačenje SMS/MMS poruka preko ADB-a ili neenkriptovanih sistemskih rezervnih kopija.
3. **Kriptografska zaštita lokalnih i Google Drive rezervnih kopija:** I lokalne i opcione Google Drive (`appDataFolder`) rezervne kopije šifrovane su na samom uređaju pomoću **AES-256-GCM** enkripcije sa **PBKDF2-HMAC-SHA256** (100.000 iteracija) izvođenjem ključa iz vaše lozinke. Kada je uključen automatski Google Drive bekap, lozinka kopije se lokalno štiti Android Keystore AES-256-GCM ključem.
4. **Uklanjanje metapodataka (EXIF):** Prilikom slanja MMS fotografija automatski se uklanjaju osetljivi EXIF podaci (GPS koordinate, model kamere).
5. **Zaštita kopiranih kodova i biometrijsko zaključavanje:** Kopirani verifikacioni kodovi označavaju se kao osetljivi sadržaj (`EXTRA_IS_SENSITIVE` na Android 13+), a aplikacija podržava biometrijsko zaključavanje, PBKDF2 heširanje PIN-a za Skrivene razgovore i zaštitu od skrinšotovanja (`FLAG_SECURE`).

---

## 5. Zadržavanje i brisanje podataka

- **Potpuna kontrola korisnika:** Brisanjem poruke ili razgovora podaci se trajno uklanjaju iz lokalne baze nakon isteka perioda zadržavanja u korpi (podrazumevano 30 dana, uz opciono automatsko brisanje jednokratnih kodova posle 24 sata) ili odmah pražnjenjem korpe.
- **Prekid lokalnog Wi-Fi uparivanja:** Prekidanjem uparivanja u *Podešavanja → Povezivanje telefona i tableta* odmah se zaustavlja lokalna usluga, brišu ključevi povezivanja i uklanjaju sinhronizovani razgovori sa tableta.
- **Brisanje Google Drive kopije:** Ako koristite opcionu Google Drive rezervnu kopiju, u svakom trenutku možete trajno obrisati šifrovanu datoteku sa Google Drive naloga ili prekinuti vezu u *Podešavanja → Podaci i skladište* (čime se otkazuju i zakazane kopije i briše lokalno šifrovana lozinka).
- **Deinstalacija i vraćanje kupovina:** Deinstaliranjem aplikacije sa uređaja brišu se sve interne baze, podešavanja vidžeta, lokalni keš kupljenih stavki, konfiguracioni fajlovi, Keystore tajne i keš. Evidencija vaših opcionih jednokratnih kupovina ostaje trajno vezana za vaš Google Play nalog, pa kupljene teme, Txture, stilove oblačića i ikonice možete u svakom trenutku vratiti nakon ponovne instalacije.

---

## 6. Privatnost dece (Children's Privacy)

Aplikacija Txtura nije namenjena deci mlađoj od 13 godina (niti mlađoj od uzrasta propisanog u vašoj jurisdikciji). Pošto aplikacija ne prikuplja lične podatke na serverima, svesno ne prikupljamo niti obrađujemo podatke o maloletnim licima.

---

## 7. Prava korisnika (GDPR i zakoni o zaštiti podataka o ličnosti)

U skladu sa GDPR-om i važećim zakonima o zaštiti podataka o ličnosti, imate pravo na pristup, izmenu, brisanje i prenosivost svojih podataka. Pošto Txtura čuva podatke isključivo na vašem uređaju, sva ova prava ostvarujete direktno u samoj aplikaciji (uključujući šifrovani izvoz bekapa i brisanje poruka).

---

## 8. Izmene ove Politike privatnosti

Zadržavamo pravo ažuriranja ove Politike privatnosti pri dodavanju novih funkcionalnosti ili usklađivanju sa propisima. Svaka izmena stupa na snagu objavljivanjem sa ažuriranim datumom revizije.

---

## 9. Kontakt

Ukoliko imate pitanja ili sugestije u vezi sa ovom Politikom privatnosti:
- **E-pošta:** vengrinarpad@gmail.com
- **Autor:** Arpad Vengrin
