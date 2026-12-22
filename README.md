<img src="docs/banner.png" alt="X17C — a gores client built on DDNet and TClient" width="100%">

<p align="center"><a href="#türkçe">Türkçe</a> · <a href="#english">English</a></p>

## Türkçe

X17C, gores oyuncuları için DDNet ve TClient üzerine kurulmuş bir oyun istemcisidir.

**[X17C'yi indir (Windows 10 ve 11, 64 bit)](../../releases/latest/download/X17C-Setup.exe)**

<img src="docs/screenshots/launcher-tr.png" alt="X17C launcher: oyun sayfası" width="49%"> <img src="docs/screenshots/assets-tr.png" alt="X17C launcher: assets düzenleyicisi" width="49%">

Kurulum dosyası yalnız launcher'ı kurar, yönetici izni istemez. Oyunu launcher'daki **Kur** düğmesi indirir. Eski bir X17C klasörün varsa launcher ayarlarını oradan alabilir, eski klasör değişmez. DDNet kullanıyorsan oyun ilk açılışta tuşlarını, adını ve skinini oradan alır.

**Windows uyarı gösterirse:** Dosyanın ücretli bir yayımcı sertifikası yok. Bu yüzden Windows ilk açılışta "Windows kişisel bilgisayarınızı korudu" diyebilir. Dosyayı bu sayfadan indirdiysen **Ek bilgi**'ye, sonra **Yine de çalıştır**'a basabilirsin. Başka bir yerden gelen kurulum dosyasını çalıştırma.

**Güncellemeler:** Launcher yeni sürümü gösterir, istersen kurar. İndirdiği her dosyayı bizim imzamızla karşılaştırır, tutmayanı kurmaz. Ayarların güncellemede değişmez, oyun her yeni sürümde ayrıca yedeğini alır.

**Kaldırma:** Windows'un "Yüklü uygulamalar" sayfasından kaldırabilirsin. Ayarların her durumda `%LOCALAPPDATA%\X17C` içinde kalır.

**Gizlilik:** Launcher yalnız güncellemelere bakmak ve dosya indirmek için bağlanır, hakkında bilgi göndermez. Penceresi Microsoft'un WebView2 parçasıyla çizilir. O parça Windows'undur ve kendi güncellemeleri için ayrıca bağlanabilir.

**Online bölüm:** Baştan kapalıdır, oyun bir kez sorar. Açarsan KoG adın, dummy'nin adı, oyunda kazandıkların (bitirdiğin haritalar, seviyen, görevlerin, başarımların), oyun istatistiklerin, antrenmanların ve takılı title'ın bizim sunucumuza gider. Seviyen orada saklanır ve KoG'un doğruladığı bitirişlerinle sıralamaya girersin. Başkaları profilini ve sıradaki yerini görebilir, istersen gizlersin. Adın senin olduğunu anlamak için KoG'da bayrağın birkaç dakikalığına değişir. Şifren ve ayarların gönderilmez, internet adresin sunucuda yazılı tutulmaz. Ayarlar'dan istediğin an kapatır, profilini gizler ya da sunucudaki hesabını silersin; yedeklerdeki kopyası da yaklaşık iki hafta içinde silinir.

**Online bölüm sunucuya ulaşamıyorsa:** Oyun yine normal çalışır, kazandıkların bilgisayarında durur ve bağlantı gelince gönderilir. Bilgisayarında Tailscale ile GoodbyeDPI birlikte çalışıyorsa PowerShell'de bir kez `tailscale set --accept-dns=false` yaz. Geri almak için `true` yaz.

## English

X17C is a game client for gores players, built on DDNet and TClient.

**[Download X17C (Windows 10 and 11, 64 bit)](../../releases/latest/download/X17C-Setup.exe)**

<img src="docs/screenshots/launcher-en.png" alt="X17C launcher: game page" width="49%"> <img src="docs/screenshots/assets-en.png" alt="X17C launcher: assets editor" width="49%">

The setup program installs only the launcher and needs no administrator. The **Install** button of the launcher gets the game. If you have an old X17C folder, the launcher can take your settings from it and leaves the old folder as it is. If you play DDNet, the game takes your keys, name and skin from there at its first start.

**If Windows warns you:** the file has no paid publisher certificate, so Windows may say "Windows protected your PC" at the first start. If you got the file from this page you can press **More info**, then **Run anyway**. Do not run a setup program that came from somewhere else.

**Updates:** the launcher shows a new version and installs it if you want. It compares every file it fetches with our signature and installs nothing that does not match. An update does not touch your settings, and the game backs them up at every new version.

**Removing it:** use "Installed apps" in Windows. Your settings always stay in `%LOCALAPPDATA%\X17C`.

**Privacy:** the launcher connects only to look for updates and fetch files. It sends nothing about you. Its window is drawn by Microsoft's WebView2, which belongs to Windows and may connect for its own updates.

**The online part:** it is off at first and the game asks once. If you turn it on, your KoG name, your dummy's name, what you win in the game (finished maps, level, quests, achievements), your play statistics, your training and the title you wear go to our server. Your level is kept there, and the finishes KoG confirms put you in the ranking. Others can see your profile and your place, and you can hide them. To know that the name is yours, your flag on KoG changes for a few minutes. Your password and settings are not sent, and your internet address is not written down on the server. In the settings you can turn it off, hide your profile or delete your account at any time; its copy in the backups is gone within about two weeks.

**If the online part does not reach the server:** the game works as ever, what you win stays on your computer and is sent once there is a connection. If Tailscale and GoodbyeDPI run together on your computer, type `tailscale set --accept-dns=false` once in PowerShell. `true` undoes it.

## Licences

X17C is an altered version of DDNet and TClient, and not an official release of either. It comes as it is, without any warranty. The licences are in [license.txt](license.txt) and [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt), and beside the game after installing. Those of the launcher's parts lie beside the launcher, in `%LOCALAPPDATA%\X17C Launcher\LICENSES.txt`.
