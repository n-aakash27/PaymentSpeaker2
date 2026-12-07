# Payment Speaker – free soundbox app

Speaks every payment you receive, like a Paytm/PhonePe soundbox:
**"Received 250 rupees"**, in English, Hindi, Tamil, Telugu, Kannada, Malayalam, Marathi, Bengali, Gujarati or Punjabi.

- Free, with no monthly fee, no ads and no login
- Works **offline**. The app has **no internet permission**, so it cannot steal data
- Listens to PhonePe Business, Google Pay for Business, Paytm for Business, PhonePe, Google Pay, Paytm and BHIM, plus bank SMS if you want
- Shows today's total and recent payments
- Ignores fake notifications from other apps, money you sent, failed payments, requests, cashback and settlements
- **Never reads OTPs:** notifications from any app you haven't ticked (WhatsApp, SMS, email…) are dropped before their text is read, and anything that looks like an OTP, PIN or verification code is always thrown away

Works on Android 8.0 and newer. iPhone can't do this, because Apple doesn't let apps read notifications.

**Version 1.2:** speaks the sender name and app ("Received 10 rupees, from Ravi Kumar, on Google Pay"), a separate voice language for each payment app, a volume slider, 11 languages, more UPI/bank apps, a new dark dashboard design, and a keep-alive system (keep-alive notification, 15-minute watchdog, restart after reboot, Vivo/iQOO settings buttons) so it keeps working for weeks.

---

## How it works

1. Android lets the app see notifications once you allow **Notification access**.
2. When a trusted payment app shows something like *"Ravi paid you ₹250"*, the app finds the amount.
3. The phone's built-in voice says it out loud.

Code files (in `app/src/main/java/com/paymentspeaker/app/`):

| File | What it does |
|---|---|
| `PaymentListenerService.java` | Receives notifications and decides whether to announce them |
| `PaymentParser.java` | Finds "received ₹X" in the text and rejects debits, fakes and ads |
| `Speaker.java` | Speaks the amount and raises the volume while speaking |
| `Lang.java` | The sentence for each language. Edit this to change the words |
| `Sources.java` | List of trusted payment apps |
| `Prefs.java` | Settings and history, saved on the phone only |
| `MainActivity.java` | The app screen |

---

## Get the APK: choose ONE way

### Way A: Build online with GitHub (no PC software needed, works even from a phone)

1. Make a free account at **github.com**.
2. Click **+** at the top right, then **New repository**. Name it `PaymentSpeaker` and click **Create repository**.
3. On the new page click **"uploading an existing file"**. Unzip `PaymentSpeaker.zip` on your computer and drag **everything inside the `PaymentSpeaker` folder** (including the `.github` folder) into the page. Click **Commit changes**.
   - If the `.github` folder didn't upload, click **Add file**, then **Create new file**, type the name `.github/workflows/build.yml`, paste in the contents of that file, and commit.
4. Open the **Actions** tab. A build named "Build APK" starts by itself. Wait about 5 minutes for a green ✓.
5. Open the **Releases** section on the right side of the repository's main page, then **Payment Speaker (latest build)**, and download **PaymentSpeaker.apk**.

Every time you change a file on GitHub, a new APK is built automatically.

### Way B: Android Studio on your PC

1. Install **Android Studio** (free) from developer.android.com/studio.
2. Unzip `PaymentSpeaker.zip`. In Android Studio choose **File → Open** and select the `PaymentSpeaker` folder. Wait for "Gradle sync" to finish. The first time it downloads files and can take 5 to 10 minutes.
3. To run it on your phone, turn on Developer options and USB debugging, connect with a cable, and press the green ▶ button.
4. To get an APK file, use **Build → Build App Bundle(s) / APK(s) → Build APK(s)**. Click **locate** to find `app-debug.apk`.

---

## Install and set up on a phone

1. Send the APK to the phone (WhatsApp, Drive or cable) and tap it. Allow **"Install unknown apps"** when asked. If Play Protect warns you, tap **More details → Install anyway**. It warns because the app isn't from the Play Store.
2. Open **Payment Speaker** and tap **Allow notification access**, then turn on Payment Speaker.
   - **Greyed out / "Restricted setting"?** (Android 13 and newer) Tap **Open app info**, tap **⋮** at the top right, choose **Allow restricted settings**, then try again.
3. Choose your **language** and tap **Test voice**.
   - If it speaks English instead of your language, tap **Install voice** and download that language in Google Text-to-Speech.
4. Tap **Open battery settings** and set Payment Speaker to **Unrestricted / No restrictions**. On Xiaomi, Redmi and POCO also turn on **Autostart** (Settings → Apps → Payment Speaker).
5. Make sure the payment app's notifications are **ON** (for example in PhonePe Business, notifications must be allowed).
6. Do a ₹1 test payment from another phone.

**Tip:** Use the **Business/Merchant** app (PhonePe Business, GPay for Business, Paytm for Business) on the shop phone. These send a clear notification for every payment.

---

## Sharing with other people

- **Small scale:** share the APK on WhatsApp. Each person follows "Install and set up" above.
- **Updates:** Android only installs an update over the old version if both are signed with the **same key**. With Way B, your PC keeps the same key, so that's fine. With Way A, set up a stable key once:
  1. On any PC with Java, run:
     `keytool -genkeypair -v -keystore release.keystore -alias speaker -keyalg RSA -keysize 2048 -validity 10000`
     Remember the password, and **keep this file safe forever**.
  2. Convert it to text: `base64 -w0 release.keystore > key.txt` (on Windows: `certutil -encode release.keystore key.txt`, then delete the BEGIN/END lines).
  3. On GitHub go to **Settings → Secrets and variables → Actions → New repository secret** and add `KEYSTORE_BASE64` (contents of key.txt), `KEYSTORE_PASSWORD`, `KEY_ALIAS` (`speaker`) and `KEY_PASSWORD` (same password).
  4. People who installed an older build signed with a different key must uninstall it once.

### Google Play Store (to reach many people)

1. Create a Google Play Console developer account. It costs a one-time **$25**.
2. Change `applicationId` in `app/build.gradle.kts` to something unique to you (for example `com.yourname.soundbox`). You can't change it after publishing.
3. In Android Studio choose **Build → Generate Signed App Bundle**, create an upload key, and upload the `.aab` file.
4. Host `PRIVACY_POLICY.md` somewhere public (a GitHub page works), put your email in it, and add the link in Play Console.
5. Play Console asks why the app uses **notification access**. Explain: *"The app's core feature is announcing incoming UPI payments aloud for shopkeepers. It reads only notifications from payment apps the user selects, processes them on the device, and has no internet permission."* Also record a short video showing this.
6. New personal developer accounts must run a closed test with testers for 14 days before public release. Check the current rules in Play Console.
7. Use your own app name and icon. Don't use "Paytm", "PhonePe", "GPay" or "UPI" in the app name, because they are trademarks.

---

## Safety note for shopkeepers

The announcement is a convenience, not proof of payment. For big amounts, check the payment app or bank app before handing over goods. Bank SMS mode is off by default because SMS can be faked more easily.

## Customising

- **Change the spoken words:** edit `Lang.java`
- **Add another trusted app:** add its package ID to `Sources.java` (and to `<queries>` in `AndroidManifest.xml`)
- **Change the app name:** `app/src/main/res/values/strings.xml`
- **Change colours:** `app/src/main/res/values/colors.xml`
