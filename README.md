<p align="center"><img src="assets/pnevma-package-manager-256.png" width="128" alt="Pnevma Package Manager logo"></p>

# Pnevma Package Manager

Design box-with-lid packaging and send it straight to LightBurn. The pieces arrive at their real size, already on their
own layers. Put a logo or a repeating pattern on the lid, and see how many boxes fit on the board you buy.

- Windows 10 (version 1809) or Windows 11, 64-bit.
- Closed source. This repository holds only the downloads, the license agreement, the order terms and the notices.

## Download

**[Latest release](https://github.com/pan7266/Pnevma-Package-Generator/releases/latest)**

Click any heading on the left to fold or expand that section. The app remembers your choices.
Use **View → Details beside the preview** to make more room for the drawing. The **LightBurn**, **License**,
**Updates** and **About** pages are in Settings. **Settings → MCP** provides optional access for AI clients.

## Install

**Setup (simplest)**

1. Download [Pnevma-Package-Manager-Setup-0.9.12.exe](https://github.com/pan7266/Pnevma-Package-Generator/releases/download/v0.9.12/Pnevma-Package-Manager-Setup-0.9.12.exe) and [check the download](#check-the-download-optional).
2. Open Setup. Windows asks for administrator approval and may show **Unknown publisher** because this release is unsigned.
3. Choose English or Greek, accept the agreement and click **Install**. The app is in the Start menu afterwards.

To remove it: **Windows Settings → Apps → Pnevma Package Manager → Uninstall**. Your settings, logos and licence stay.

**Or without installing: the single exe**

1. Download [Pnevma-Package-Manager-0.9.12-win-x64.exe](https://github.com/pan7266/Pnevma-Package-Generator/releases/download/v0.9.12/Pnevma-Package-Manager-0.9.12-win-x64.exe).
2. Move it to a folder you keep, such as `Documents`, and run it. The first start takes a little longer, because it
   unpacks itself.

**Or the zip**

1. Download [Pnevma-Package-Manager-0.9.12-win-x64.zip](https://github.com/pan7266/Pnevma-Package-Generator/releases/download/v0.9.12/Pnevma-Package-Manager-0.9.12-win-x64.zip), right-click it, choose **Extract All…**, and pick a folder you
   keep. Don't run the app from inside the zip.
2. Open the `Pnevma Package Manager` folder and run `Pnevma.PackageGenerator.exe`.

All three are the same app and use the same settings, logos and licence, so you can move from one to another. There is
nothing else to install: the app brings its own .NET and Windows App SDK.

## Updates

Click **Settings → Updates → Check for updates** to look for a newer version on this page. **Update now** downloads it,
checks it against the release's `SHA256SUMS.txt`, puts it in place of your copy and restarts. For the installed app it runs
the new Setup, so Windows asks for an administrator's approval. Your boxes, sheets, logos, settings and licence stay as they
are. The app doesn't look for updates by itself; only 0.5.0 and 0.5.1 also do when they start. A single exe or a folder copy
in a place that needs an administrator, such as Program Files, can't update itself; download the new version here instead.

## Join the coordinated free month

1. Read and accept the **End User License Agreement**. **Διαβάστε στα Ελληνικά** shows it in Greek.
2. Click **Continue with email** or **Create an account** and follow the steps on the Pnevma Tools page in your browser.
3. While the coordinated free month is open, eligible accounts gain access automatically. Use the same Pnevma account
   on one Windows PC across Package Manager, Art Library, Ornament Studio and both plug-ins. Free access ends at the
   shared UTC deadline. Your boxes, sheets, logos and settings stay on your computer.

The standalone licence includes Package Generator in Art Library on the same account and computer while your
Art Library licence is active. The embedded editor requires Art Library 1.1.2 with Package Generator plug-in 0.9.3.
Good to know:
- A licence works on **one computer**. To move it to a new computer, write to us and we free the seat.
- The app keeps working **offline for up to 7 days** after it last reached the licence server.
- Your settings and logos are in `%LOCALAPPDATA%\Pnevma\PackageGenerator`. To remove the app, uninstall it, or delete the
  exe or the extracted folder; delete that settings folder too if you want your settings gone.

## Backups, drawings and logos

Open **Import/Export** in the bottom bar. Under **Export**, choose **Backup…** to save your sheets, logos and settings,
or choose **SVG**, **AI** or **DXF** to export the drawing at its actual size. DXF contains lines only.
Under **Import**, **Backup…** restores the parts you select. Sign-in, licence, LightBurn pairing and MCP connections
stay out of the backup.

To add artwork, choose **Logo** or **Pattern** under **On the lid**, then **Manage… → Add file…**.

## Connect an AI client

AI access is off by default. In **Settings → MCP**, name a connection and choose the fields the client can read
and edit. Prices and costs can only be read. Enable the connection, choose **Codex**, **Claude Code** or **MCP JSON**,
then select **Save and copy setup** and follow the instructions on the page.

Keep the copied setup private. It contains a credential. Your AI client may share the fields you allow with its
provider. Keep Package Manager open while using the connection. You can revoke one connection or choose **Turn off all**.
The client cannot send a drawing to LightBurn or export files.

## Future price

The Package Generator plug-in is **€4.90**. Package Manager standalone is **€6.90** and includes the plug-in.
With an active paid Package Generator plug-in licence, the upgrade to standalone is **€2.00**.
Open **Settings → License → Manage license** to see the future price that applies to your account.

## Check the download (optional)

Compare the file's fingerprint with `SHA256SUMS.txt` in the release. In PowerShell, in the folder with the download:

```powershell
Get-FileHash .\Pnevma-Package-Manager-Setup-0.9.12.exe -Algorithm SHA256
```

## Support

Anastasia Pnevmatikou (Pnevma), Kountouriotou 7, 18756 Keratsini, Greece. info@pnevmagifts.gr

## License agreement and privacy

Proprietary. The [End User License Agreement](LICENSE.txt), in English and Greek, sets the terms of use. Its Part B
explains what personal data the license service keeps (your account e-mail, name and computer code, never your designs
or logos), where it is stored (the EU), what GitHub sees when the app checks for updates (your IP address and the app's
version) and your rights. Copying, redistributing, reverse engineering and using the
software for AI training are not allowed. The app includes Microsoft and other components under their own licenses:
see [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

---

## Ελληνικά

Το **Pnevma Package Manager** σχεδιάζει κουτιά με καπάκι και τα στέλνει κατευθείαν στο LightBurn, σε πραγματικό
μέγεθος και σε έτοιμα layers.

1. Κατεβάστε το `Pnevma-Package-Manager-Setup-0.9.12.exe` από την
   **[τελευταία έκδοση](https://github.com/pan7266/Pnevma-Package-Generator/releases/latest)** και ελέγξτε το με το
   `SHA256SUMS.txt`. Όταν ανοίξετε το αρχείο, τα Windows ζητούν έγκριση διαχειριστή και ενδέχεται να εμφανίσουν
   «Άγνωστος εκδότης», επειδή η εφαρμογή δεν έχει ακόμη ψηφιακή υπογραφή.
2. Διαλέξτε Ελληνικά, αποδεχθείτε τη σύμβαση και πατήστε **Εγκατάσταση**. Μετά θα βρείτε την εφαρμογή στο μενού Έναρξη.
   (Χωρίς εγκατάσταση, το `Pnevma-Package-Manager-0.9.12-win-x64.exe` τρέχει από όποιον φάκελο το βάλετε. Για το ZIP κάντε
   δεξί κλικ → **Εξαγωγή όλων…** και ανοίξτε το `Pnevma.PackageGenerator.exe` από τον φάκελο.)
3. Η πρώτη οθόνη της εφαρμογής είναι η Σύμβαση Άδειας Χρήσης Τελικού Χρήστη· το **Διαβάστε στα Ελληνικά** τη δείχνει στα Ελληνικά.
   Τσεκάρετε **I have read and accept…** και πατήστε **Accept and continue**.
4. Η επόμενη οθόνη είναι στα αγγλικά. Πατήστε **Continue with email** (ή **Create an account** την πρώτη φορά) και
   συνδεθείτε στον browser.
5. Κατά τον κοινό δωρεάν μήνα, η πρώτη επιλέξιμη σύνδεση ενεργοποιεί αυτόματα το Package Manager.
   Χρησιμοποιήστε τον ίδιο λογαριασμό σε έναν υπολογιστή Windows για τις τρεις εφαρμογές και τα πρόσθετα.
   Η δωρεάν πρόσβαση λήγει την ίδια στιγμή για όλους. Τα αρχεία και οι ρυθμίσεις σας παραμένουν στον υπολογιστή.
   Από **Settings → Display** επιλέξτε Ελληνικά.

Η αυτόνομη άδεια περιλαμβάνει το πρόσθετο Package Generator στο Art Library για τον ίδιο λογαριασμό και υπολογιστή.
Το πρόσθετο Package Generator 0.9.3 περιλαμβάνεται στο Art Library 1.1.2. Η μελλοντική τιμή είναι **4,90 €** για το
πρόσθετο και **6,90 €** για την αυτόνομη εφαρμογή μαζί με το πρόσθετο. Με ενεργή πληρωμένη άδεια του πρόσθετου,
η μελλοντική τιμή αναβάθμισης στην αυτόνομη εφαρμογή είναι **2,00 €**. Δείτε τη στις
**Ρυθμίσεις → Άδεια → Διαχείριση άδειας**.
Για νεότερη έκδοση: **Ρυθμίσεις → Ενημερώσεις → Έλεγχος για ενημερώσεις** και μετά **Ενημέρωση τώρα**. Δεν χάνονται
κουτιά, φύλλα, λογότυπα, ρυθμίσεις ή η άδεια. Στην εγκατεστημένη εφαρμογή τα Windows ζητούν έγκριση διαχειριστή. Με έκδοση
παλαιότερη από την 0.5.0, κατεβάστε την εγκατάσταση μία φορά· οι επόμενες εγκαθίστανται μέσα από την εφαρμογή. Ελέγχει για
ενημερώσεις μόνο όταν το ζητήσετε.

Πατήστε τον τίτλο κάθε ενότητας στα αριστερά για να την ανοίξετε ή να την κλείσετε.
Η εφαρμογή θυμάται τις επιλογές σας. Στις Ρυθμίσεις θα βρείτε τις σελίδες **LightBurn**, **Άδεια**, **Ενημερώσεις** και **Σχετικά**.

Στην **Εισαγωγή/Εξαγωγή** μπορείτε να εξαγάγετε το σχέδιο σε SVG, AI ή DXF και να αποθηκεύσετε αντίγραφο ασφαλείας.
Η **Εισαγωγή** επαναφέρει μόνο αντίγραφα ασφαλείας. Για λογότυπα ή μοτίβα επιλέξτε **Στο καπάκι → Διαχείριση… → Προσθήκη αρχείου…**.

Η πρόσβαση AI είναι αρχικά απενεργοποιημένη. Στις **Ρυθμίσεις → MCP** επιλέγετε ποια πεδία μπορεί να διαβάζει και
να αλλάζει κάθε εφαρμογή AI. Η εφαρμογή AI μπορεί να διαβιβάσει τα επιλεγμένα στοιχεία στον πάροχό της.
Κρατήστε ιδιωτικά τα στοιχεία σύνδεσης που αντιγράφετε. Μπορείτε να ανακαλέσετε την πρόσβαση ανά πάσα στιγμή.

Για απεγκατάσταση ανοίξτε **Ρυθμίσεις των Windows → Εφαρμογές**. Οι ρυθμίσεις, τα λογότυπα και η άδειά σας μένουν.

Μία άδεια = ένας υπολογιστής. Οι όροι χρήσης και η ενημέρωση για τα προσωπικά δεδομένα βρίσκονται στο
[LICENSE.txt](LICENSE.txt) και οι όροι αγοράς στο [ORDER-TERMS.txt](ORDER-TERMS.txt). Πνευματικού Αναστασία (Pnevma),
Κουντουριώτου 7, 18756 Κερατσίνι. Επικοινωνία: info@pnevmagifts.gr
