# SapAIGate

**EN** | [TR](#türkçe)

Desktop app that connects to your SAP systems (**SSO / SNC / Basic**) and starts an **aXet.code** (or Claude / Codex)
session in an embedded terminal, inside a dedicated project folder per system. The ADT session of the connected system
is handed to the AI tool automatically, so it can read, change and test ABAP objects.

![SapAIGate](docs/shots/C_main.png)

- Download: **[Releases](https://github.com/erdembirinci1/Sap-AI-Gate/releases/latest)**
- User guide (Turkish, with screenshots): **[docs/KULLANIM_REHBERI.md](docs/KULLANIM_REHBERI.md)**
- UI languages: Türkçe, English, Deutsch (**Settings → Language**)

---

## English

### Requirements

- Windows 10 / 11 (x64)
- SAP GUI / SAP Logon (the system list is read from it)
- WebView2 Runtime (the app's UI runs in it; already present on most Windows installations)
- `axet-code` (or `claude` / `codex`) executable, either on `PATH` or configured in Settings
- For SNC: SAP Secure Login Client and VPN / corporate network access

### Installation

1. Open the **[latest release](https://github.com/erdembirinci1/Sap-AI-Gate/releases/latest)**.
2. Download **`SapAIGate-<version>-win-x64.zip`**.
3. *(Optional)* Verify the download with the matching `.sha256` file:
   ```powershell
   Get-FileHash .\SapAIGate-<version>-win-x64.zip -Algorithm SHA256
   ```
4. Extract the zip to a folder you can write to (for example `%LOCALAPPDATA%\Programs\SapAIGate`; not `Program Files`,
   because in-app updates replace the files in that folder) and run `SapAIGate.exe`. Create a shortcut if you like.
5. The app is **not code-signed**, so Windows SmartScreen may warn you: click **More info → Run anyway**.

No .NET installation is needed; the host is bundled (self-contained). There is no installer.

### First run

1. Open **Settings** (gear icon, bottom left):
   - **Systems root folder** - where one project folder per system (`<root>\<SID_CLIENT>`) is created (default `C:\SapAIGate_Systems`).
   - **axet-code / Claude / Codex executable** - full path if the tool is not on `PATH`.
   - **Updates** - enter `erdembirinci1/Sap-AI-Gate` to get update notifications.
2. Pick a system in the left rail (read from SAP Logon), or add one manually with **+**.
3. Choose the authentication method of the system: **SNC**, **SSO** or **Basic**.
   - **SSO**: click **Configuration**, sign in in the window that opens, then click **Save session**.
   - **SNC / Basic**: no extra step (Basic needs username and password).
4. Select the tool (**aXet.code**, **aXet.code yolo**, **Claude**, **Codex**) and click **+Gate**.
   The terminal opens in the system's project folder with the SAP session available to the tool.
   Skills are installed in the selected tool's own directory: `.axet-code/skills` (aXet.code), `.claude/skills` (Claude),
   `.agents/skills` (Codex) or `.omp/skills` (Oh My Pi).

Shortcuts: `Ctrl+K` command palette, double-click a tab to rename it, middle-click to close it.

### Troubleshooting

Connection problems are logged to **`connection.log`**, next to `SapAIGate.exe`: environment, network adapters / VPN,
proxy, SSO cookies (names and expiry only, never values), SNC bridge output and DNS / TCP / TLS probes of the SAP
system. Attach this file when you report a problem. Secrets (cookie values, tokens, passwords) are never written to it.

### Updating

When a new version is published, a notice appears with **Update now**: it downloads the release zip, verifies its
SHA-256 checksum, restarts the app and replaces the files; your settings and sessions are kept.
In-app update works from the extracted folder and requires version **2.0.1 or newer**.

---

## Türkçe

SAP sistemlerinize **SSO / SNC / Basic** ile bağlanıp her sistem için kendi proje klasöründe **aXet.code**
(veya Claude / Codex) oturumunu gömülü bir terminalde başlatan masaüstü uygulaması. Bağlandığınız sistemin ADT oturumu
yapay zekâ aracına otomatik aktarılır; ABAP nesnelerini okuyabilir, değiştirebilir ve test edebilirsiniz.

- İndir: **[Releases](https://github.com/erdembirinci1/Sap-AI-Gate/releases/latest)**
- Ekran görüntülü kullanım rehberi: **[docs/KULLANIM_REHBERI.md](docs/KULLANIM_REHBERI.md)**

### Gereksinimler

- Windows 10 / 11 (x64)
- SAP GUI / SAP Logon (sistem listesi buradan okunur)
- WebView2 Runtime (arayüz içinde çalışır; çoğu Windows sürümünde hazır gelir)
- `axet-code` (veya `claude` / `codex`) çalıştırılabilir dosyası: `PATH`'te olmalı ya da Ayarlar'dan tam yolu verilmeli
- SNC için: SAP Secure Login Client ve VPN / kurumsal ağ erişimi

### Kurulum

1. **[Son sürüm](https://github.com/erdembirinci1/Sap-AI-Gate/releases/latest)** sayfasını açın.
2. **`SapAIGate-<sürüm>-win-x64.zip`** dosyasını indirin.
3. *(İsteğe bağlı)* İndirmeyi ilgili `.sha256` dosyasıyla doğrulayın:
   ```powershell
   Get-FileHash .\SapAIGate-<sürüm>-win-x64.zip -Algorithm SHA256
   ```
4. Zip'i yazma izniniz olan bir klasöre açın (örneğin `%LOCALAPPDATA%\Programs\SapAIGate`; `Program Files` olmaz, çünkü
   uygulama içi güncelleme o klasördeki dosyaları değiştirir) ve `SapAIGate.exe` çalıştırın. İsterseniz kısayol oluşturun.
5. Uygulama **kod imzalı değildir**; Windows SmartScreen uyarırsa **Daha fazla bilgi → Yine de çalıştır** seçeneğini kullanın.

.NET kurulumu gerekmez; host uygulamanın içinde gömülü gelir. Installer yoktur.

### İlk kullanım

1. Sol alttaki dişli ile **Ayarlar**'ı açın:
   - **Sistemler kök klasörü** - her sistem için `<kök>\<SID_CLIENT>` proje klasörünün oluşturulacağı yer (varsayılan `C:\SapAIGate_Systems`).
   - **axet-code / Claude / Codex çalıştırılabilir yolu** - araç PATH'te değilse tam yol.
   - **Güncellemeler** - güncelleme bildirimi için `erdembirinci1/Sap-AI-Gate` yazın.
2. Sol şeritten bir sistem seçin (SAP Logon'dan okunur) veya **+** ile manuel ekleyin.
3. Sistemin kimlik doğrulama yöntemini seçin: **SNC**, **SSO** veya **Basic**.
   - **SSO**: **Yapılandırma**'ya tıklayın, açılan pencerede giriş yapın, ardından **Oturumu kaydet**.
   - **SNC / Basic**: ek adım yok (Basic için kullanıcı adı ve parola gerekir).
4. Aracı seçin (**aXet.code**, **aXet.code yolo**, **Claude**, **Codex**) ve **+Gate**'e tıklayın.
   Terminal, sistemin proje klasöründe SAP oturumu araca açık olarak başlar.
   Skill'ler seçilen aracın kendi klasörüne kurulur: `.axet-code/skills` (aXet.code), `.claude/skills` (Claude),
   `.agents/skills` (Codex) veya `.omp/skills` (Oh My Pi).

Kısayollar: `Ctrl+K` komut paleti, sekmeye çift tık = yeniden adlandır, orta tuş = kapat.

### Sorun giderme

Bağlantı sorunları `SapAIGate.exe` ile aynı klasördeki **`connection.log`** dosyasına yazılır: ortam bilgileri, ağ
adaptörleri / VPN, proxy, SSO çerezleri (yalnızca ad ve süre, değer asla), SNC köprü çıktısı ve SAP sistemine DNS / TCP /
TLS testleri. Sorun bildirirken bu dosyayı ekleyin. Çerez değeri, token ve parola dosyaya yazılmaz.

### Güncelleme

Yeni sürüm yayımlandığında bildirimde **Şimdi güncelle** düğmesi çıkar: sürüm zip'i indirilir, SHA-256 sağlaması
doğrulanır, uygulama yeniden başlatılıp dosyalar değiştirilir; ayarlarınız ve oturumlarınız korunur.
Uygulama içi güncelleme açılan klasörden çalışır ve **2.0.1 veya üstü** gerektirir.

---

## License

Copyright (c) 2026 Erdem Birinci. All rights reserved. This repository distributes the compiled application only;
the source code is not published.

## Privacy policy

This program will not transfer any information to other networked systems unless specifically requested by the user or the
person installing or operating it. Network access is limited to the SAP systems the user configures, and to the GitHub
Releases API when the user checks for updates.
