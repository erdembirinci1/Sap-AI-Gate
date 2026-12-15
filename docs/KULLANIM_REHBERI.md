# SapAIGate Kullanım Rehberi

SapAIGate, SAP sistemlerinize **SSO / SNC / Basic** ile bağlanıp her sistem için kendi proje klasöründe
**aXet.code** (veya Claude / Codex) oturumunu gömülü bir terminalde başlatan bir masaüstü uygulamasıdır.
Bağlandığınız sistemin oturumu (ADT) yapay zekâ aracına otomatik olarak aktarılır; böylece ABAP nesnelerini
okuyabilir, değiştirebilir ve test edebilirsiniz.

> Arayüz Türkçe, English ve Deutsch dillerinde kullanılabilir (**Ayarlar → Dil**).

## İçindekiler

1. [Gereksinimler](#1-gereksinimler)
2. [Kurulum ve çalıştırma](#2-kurulum-ve-çalıştırma)
3. [Arayüze genel bakış](#3-arayüze-genel-bakış)
4. [İlk kurulum: Ayarlar](#4-ilk-kurulum-ayarlar)
5. [Sistem ekleme ve düzenleme](#5-sistem-ekleme-ve-düzenleme)
6. [Kimlik doğrulama yöntemleri](#6-kimlik-doğrulama-yöntemleri)
7. [SSO oturumu açma (Yapılandırma)](#7-sso-oturumu-açma-yapılandırma)
8. [+Gate: terminali başlatma](#8-gate-terminali-başlatma)
9. [Komut paleti (Ctrl+K)](#9-komut-paleti-ctrlk)
10. [Çoklu oturum ve sekmeler](#10-çoklu-oturum-ve-sekmeler)
11. [Oturum süresi dolunca otomatik yenileme](#11-oturum-süresi-dolunca-otomatik-yenileme)
12. [Güncellemeler](#12-güncellemeler)
13. [Sorun giderme](#13-sorun-giderme)

---

## 1. Gereksinimler

- Windows 10/11
- SAP GUI / SAP Logon (sistem listesi buradan okunur)
- WebView2 Runtime (çoğu Windows sürümünde hazır gelir)
- `axet-code` (veya `claude` / `codex`) çalıştırılabilir dosyası; PATH'te olmalı ya da Ayarlar'dan tam yolu verilmeli
- SNC kullanılacaksa SAP Secure Login Client ve VPN/kurumsal ağ erişimi
- Kaynak koddan çalıştırmak için: .NET 9 SDK ve Node.js

## 2. Kurulum ve çalıştırma

**Hazır paket (önerilen):** GitHub **Releases** sayfasından `SapAIGate-x.y.z-win-x64.zip` dosyasını indirip yazma izniniz olan
bir klasöre açın (örneğin `%LOCALAPPDATA%\Programs\SapAIGate`) ve `SapAIGate.exe` çalıştırın. Installer yoktur.
Uygulama imzalı değilse Windows SmartScreen uyarısında *Yine de çalıştır* seçeneğini kullanın.

**Kaynak koddan:**

```bash
dotnet restore
dotnet build
cd ui
npm install
npm run host:build   # .NET host'u derler
npm start            # arayüzü derler ve masaüstü kabuğunu (WPF + WebView2) açar
```

Sürüm paketi üretmek için: `npm run dist` (çıktı `release-shell/` altındadır).

## 3. Arayüze genel bakış

Uygulama ilk açıldığında sol şeritte SAP Logon'dan okunan sistemler listelenir. Henüz bir sistem seçilmediyse
ana alan boştur.

![Ana ekran - sistem seçilmedi](shots/C_empty.png)

| Bölge | Açıklama |
|---|---|
| **Üst arama çubuğu** | Sistem ara veya komut çalıştır (`Ctrl+K`) |
| **Sol şerit (Rail)** | Sistem simgeleri (SID kısaltması + durum noktası), `+` manuel sistem ekle, yenile ikonu SAP Logon'dan listeyi yeniler, en altta Ayarlar |
| **Sistem çubuğu** | Seçili sistemin adı, durum rozeti, kimlik doğrulama rozeti, araç seçimi, **Yapılandırma** ve **+Gate** düğmeleri |
| **Sekmeler** | Aynı anda açık terminal oturumları |
| **Terminal** | Gömülü, tam renderlı aXet.code / Claude / Codex ekranı |

Sistem çubuğunun sağ ucundaki ok düğmesiyle çubuğu gizleyip (ince bir şeride indirip) tekrar açabilirsiniz; soldan
bir sistem seçtiğinizde çubuk otomatik olarak yeniden açılır.

**Durum noktaları:** yeşil = bağlı, sarı = bağlanıyor, mavi = hazır (yapılandırılmış veya daha önce en az bir kez başarıyla bağlanılmış), gri = yapılandırılmamış.

## 4. İlk kurulum: Ayarlar

Sol alttaki dişli simgesine tıklayarak **Ayarlar** penceresini açın.

![Ayarlar](shots/C_settings.png)

| Alan | Açıklama |
|---|---|
| **Sistemler kök klasörü** | Her sistem için `<kök>\<SID_CLIENT>` klasörü burada oluşturulur. Varsayılan: `C:\SapAIGate_Systems` |
| **axet-code / Claude / Codex çalıştırılabilir yolu** | PATH'te değilse tam yolu girin |
| **SAP Landscape dosyası** | `SAPUILandscape.xml` veya `saplogon.ini`. Boş bırakılırsa varsayılan SAP GUI konumları ve kayıt defteri taranır |
| **Oturum süresi dolunca otomatik yenile** | Arka planda sessiz yeniden giriş dener (bkz. [Bölüm 11](#11-oturum-süresi-dolunca-otomatik-yenileme)) |
| **Tüm sistem konfigürasyonlarını sıfırla** | Kayıtlı oturumları, parolaları, düzenlemeleri, favorileri ve manuel sistemleri siler. Proje klasörleri diskte kalır |
| **Güncellemeler** | GitHub `sahip/depo` adresi ve açılışta güncelleme denetimi |
| **Hakkında** | Sürüm ve geliştirici bilgisi |

Değişiklikleri **Kaydet** ile uygulayın.

## 5. Sistem ekleme ve düzenleme

- **SAP Logon'dan:** Sistemler otomatik listelenir. Liste değiştiyse sol şeritteki yenile ikonuna tıklayın.
- **Manuel:** Sol şeritteki `+` düğmesiyle SAP Logon'da olmayan bir sistem ekleyebilirsiniz.
- **Düzenleme:** Sistem çubuğundaki `...` menüsünden **Ayrıntıları düzenle**.
- **Silme:** Aynı menüden **Sistemi sil**. Kayıtlı oturum silinir; proje klasörü ve skill'ler diskte kalır.
- **Favori:** Sistem adının yanındaki yıldız ile favorilere ekleyin; paletten yalnızca favoriler filtrelenebilir.
- **Renk:** Sistem çubuğundaki palet düğmesiyle proje rengi atayın (üretim/test ayrımı için kullanışlıdır).

![Sistem ayrıntılarını düzenle](shots/C_edit.png)

| Alan | Açıklama |
|---|---|
| **Görünen ad** | Listede ve sekmelerde görünen ad |
| **Sistem ID / Client / Dil** | Örn. `BSD` / `100` / `TR` |
| **Sistem numarası, SAP sunucusu, SAP Router** | SAP Logon'dan gelir |
| **SNC adı, SNC için SAP kullanıcısı** | SNC yönteminde kullanılır; kullanıcı yalnızca SNC adı birden fazla SAP kullanıcısına eşleniyorsa gerekir |
| **SSO URL** | Tam Fiori Launchpad bağlantısı, örn. `https://host:44300/sap/bc/ui2/flp?sap-client=100&sap-language=TR` |
| **Kimlik doğrulama yöntemi** | SNC, SSO veya Basic |

## 6. Kimlik doğrulama yöntemleri

| Yöntem | Ne zaman | Gerekenler |
|---|---|---|
| **SNC (Eclipse ADT gibi)** | Kurumsal tek oturum açma; Eclipse ADT ile aynı mantık | SAP Logon'daki SNC adı, SAP Secure Login Client, VPN/kurumsal ağ. SSO URL ve parola gerekmez |
| **SSO** | Tarayıcı tabanlı kurumsal giriş (Kerberos/NTLM/SAML) | SSO URL. **Yapılandırma** ile oturum çerezi yakalanır |
| **Basic** | Kullanıcı adı / parola | Kullanıcı adı ve parola; parola şifreli (DPAPI) saklanır |

Seçilen yöntem sistem çubuğunda adın yanında rozet olarak görünür.

## 7. SSO oturumu açma (Yapılandırma)

SSO yönteminde sistem çubuğundaki **Yapılandırma** düğmesine tıklayın. Uygulama sistemin Fiori Launchpad
adresini bir giriş penceresinde açar.

![SSO bağlantısı ve konfigürasyon](shots/C_config.png)

1. Açılan pencerede kurumsal oturum açma adımlarını tamamlayın.
2. Pencerenin altındaki durum satırı `SAP_SESSIONID_<SID>_<client>` çerezini bekler; çerez bulunduğunda
   *"SAP oturum çerezi bulundu. Bağlantıyı kaydedebilirsiniz."* mesajı görünür.
3. **Oturumu kaydet** düğmesine tıklayın. Çerezler kullanıcı profilinize **DPAPI ile şifreli** kaydedilir.
4. Sayfa takılırsa **Yeniden yükle**, vazgeçmek için **İptal**.

> SNC ve Basic yöntemlerinde bu adım gerekmez.

## 8. +Gate: terminali başlatma

Sistem seçili iken sistem çubuğundan:

1. Araç seçin: **aXet.code**, **aXet.code yolo**, **Claude** veya **Codex**.
   - *yolo*: aXet.code izin isteklerini otomatik kabul eder (`-y`). Dikkatli kullanın; özellikle
     üretim sistemlerinde önerilmez.
2. **+Gate** düğmesine tıklayın.

Bunun ardından uygulama:

- `<kök>\<SID_CLIENT>` proje klasörünü oluşturur/günceller (`system-info.json`, `AGENTS.md`, `CLAUDE.md`),
- skill'leri **seçilen aracın kendi klasörüne** kopyalar; skill'ler de bu klasörde aranır:

  | Araç | Skill klasörü |
  |---|---|
  | aXet.code | `.axet-code\skills` (+ `.axet-code\axet-code.json`) |
  | Claude | `.claude\skills` |
  | Codex | `.agents\skills` |
  | Oh My Pi | `.omp\skills` |
  | Manual (CMD) | skill klasörü oluşturulmaz |

  Aynı sisteme başka bir araçla bağlanırsanız önceki aracın klasörü silinmez, yanına yenisi eklenir.
- uygulamanın kendi skill'i **`sapgate-adt`**'yi bu klasöre kurar (her bağlanışta güncellenir). Kaynak
  okuma/yazma, sözdizimi kontrolü, aktivasyon, where-used, SQL önizleme ve transport listesi için SNC, SSO ve
  Basic girişlerinin üçüyle çalışır; aracınız SAP kullanıcı adı/parola istemez, oturum zaten açıktır,
- oturum çerezini `AXET_SAP_COOKIE_FILE` ortam değişkeniyle aracın erişimine açar,
- o klasörde seçilen aracı başlatıp terminalde gösterir.

![Çalışan aXet.code terminali](shots/C_main.png)

Üstteki alt başlıkta `BSD · Client 100 · TR · ADT oturumu aktif · son kontrol 14:32` gibi bağlantı durumu görünür.
Terminal içinde istemi doğal dilde yazabilirsiniz; örneğin:

```text
ZCL_SALES_ORDER sınıfının unit testlerini çalıştır
```

## 9. Komut paleti (Ctrl+K)

`Ctrl+K` ile (veya üstteki arama çubuğuna tıklayarak) komut paletini açın. Sistem adı, SID, client yazarak
sistem arayın; **Enter** ile seçin.

![Komut paleti](shots/C_palette.png)

Paletteki komutlar:

- Ayarları aç
- SAP Logon listesini yenile
- Manuel sistem ekle
- Tüm sistemleri göster / yalnızca favorileri göster

Sistem sayısı çok fazlaysa ilk sonuçlar gösterilir; aramayı daraltın.

## 10. Çoklu oturum ve sekmeler

- Her sistem kendi sekmesinde açılır; **birden fazla sistem eş zamanlı** çalışabilir.
- Sekmeye **çift tıklayarak** yeniden adlandırabilirsiniz (örn. `JIRA-123`).
- **Orta fare tuşu** sekmeyi kapatır.
- Aynı sistem için birden fazla terminal sekmesi açabilirsiniz.

## 11. Oturum süresi dolunca otomatik yenileme

Arka planda 3 dakikada bir ADT discovery uç noktası denetlenir. `401/403` alınırsa:

- SSO: aynı kullanıcı profiliyle gizli bir pencere açılıp sessizce yeniden giriş denenir; başarılı olursa
  çerez dosyası güncellenir.
- Kimlik sağlayıcı MFA/etkileşimli giriş isterse sessiz yenileme başarısız olur ve sistem çubuğundaki
  **Yapılandırma** ile elle giriş yapmanız gerekir.

Özelliği **Ayarlar → Oturum süresi dolunca arka planda otomatik yenile** ile açıp kapatabilirsiniz.

## 12. Güncellemeler

**Ayarlar → Güncellemeler** alanına `sahip/depo` bilgisini girin (örn. `erdembirinci1/Sap-AI-Gate`). Uygulama açılışta
(kapatılmadıysa) GitHub Releases üzerinden yeni sürüm olup olmadığını denetler. Yeni sürüm varsa üstte bir bildirim ve
Ayarlar'ta **Şimdi güncelle** düğmesi çıkar.

- **Şimdi güncelle**: yeni sürüm zip dosyasını indirir, SHA-256 sağlamasını doğrular, uygulamayı kapatır, dosyaları
  değiştirir ve uygulamayı otomatik yeniden açar. Ayarlarınız ve kayıtlı oturumlarınız korunur.
- **Sürümü aç**: Releases sayfasını tarayıcıda açar; installer'ı elle indirmek isterseniz kullanın.
- Uygulama içi güncelleme yalnızca **kurulu** sürümde çalışır (kaynak koddan geliştirme modunda çalışmaz).
- 2.0.0 ve öncesi sürümlerde bu düğme yoktur; 2.0.1 veya üstünü bir kez installer ile elle kurmanız gerekir.

## 13. Sorun giderme

| Belirti | Çözüm |
|---|---|
| Sistemler listelenmiyor | Ayarlar'dan landscape dosyasını (`SAPUILandscape.xml`/`saplogon.ini`) gösterin, ardından yenile ikonuna tıklayın veya manuel sistem ekleyin |
| **+Gate** sonrası araç açılmıyor | `axet-code` / `claude` / `codex` yolunu Ayarlar'da doğrulayın |
| SSO çerezi bulunamadı | **Yeniden yükle** ile girişi tekrarlayın; SSO URL'nin tam ve doğru olduğunu kontrol edin |
| 401/403 hataları | Oturum süresi dolmuş olabilir; otomatik yenilemeyi açın veya **Yapılandırma**'dan yeniden giriş yapın |
| SNC bağlanamıyor | SAP Secure Login Client'ın çalıştığını ve VPN/kurumsal ağa bağlı olduğunuzu kontrol edin |
| "Host süreci beklenmedik şekilde kapandı" | Uygulamayı yeniden başlatın |
| Her şeyi sıfırlamak istiyorum | Ayarlar → **Tüm sistem konfigürasyonlarını sıfırla** |

Ayarlar ve oturum verileri `%AppData%\SapAIGate` altında tutulur.

---

*SapAIGate*
