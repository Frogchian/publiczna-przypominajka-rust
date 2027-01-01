# Przypominajka 🐸

**[Pobierz / Download](https://github.com/Frogchian/publiczna-przypominajka-rust/releases/latest)** · [Polski](#polski) · [English](#english)

## Polski

Przypomnienia i grafik pracy na komputerze z Windows i telefonie z Androidem. Za darmo, bez reklam i bez zakładania konta.

- **Wpisujesz zwykłym zdaniem:** „jutro 15:00 dentysta”, „co 2 tygodnie podlać kwiaty”, „za 2h pranie”.
- **Grafik pracy:** wpisany ręcznie, tekstem („1-9 15-22; 10 wolne”) albo odczytany ze zdjęcia. Zdjęcie działa z tabelą na cały miesiąc, w której osoby są w wierszach, a dni w kolumnach. Wieczorem przypomina, na którą masz jutro. Gotowy grafik wyślesz SMS-em, WhatsAppem albo Messengerem.
- **Praca, szkoła albo własne plany:** wybierasz przy pierwszym uruchomieniu, a nazwy, ikony i powiadomienia się dopasowują.
- **Plan lekcji:** zdjęcie planu wystarczy, żeby aplikacja odczytała godziny zajęć. Powtarzają się co tydzień do końca roku szkolnego albo innej daty.
- **Powiadomienia:** dzień wcześniej, w dniu wydarzenia, przed zmianą. Przyciski „Zrobione” i „Przypomnij za 10 min”.
- **Widżet** na ekran telefonu z następną zmianą i listą przypomnień.
- **Telefon i komputer mają te same dane.** Łączysz je kodem QR w domowym Wi-Fi. Dla chętnych jest też logowanie GitHubem, wtedy synchronizacja działa wszędzie.
- **Blokada PIN dla chętnych:** 4 cyfry przy otwieraniu aplikacji. Włączysz ją, zmienisz i wyłączysz w Ustawieniach.

### Instalacja na komputerze (Windows 10 i 11)

1. Pobierz `Przypominajka-Setup.exe` z [ostatniego wydania](https://github.com/Frogchian/publiczna-przypominajka-rust/releases/latest) i uruchom.
2. Windows może pokazać okno „System Windows ochronił ten komputer”, bo instalator nie ma płatnego certyfikatu. Kliknij **Więcej informacji → Uruchom mimo to**.

### Instalacja na telefonie (Android 7 lub nowszy, 64-bitowy, czyli prawie każdy z ostatnich lat)

1. Pobierz `Przypominajka.apk` z [ostatniego wydania](https://github.com/Frogchian/publiczna-przypominajka-rust/releases/latest) i otwórz plik.
2. Android poprosi o zgodę na instalowanie z tego źródła. Zezwól i wróć do instalacji.
3. Jeśli Play Protect ostrzeże przed nieznaną aplikacją, wybierz **Więcej szczegółów → Zainstaluj mimo to**.
4. W aplikacji otwórz Ustawienia → Uprawnienia i zrób to, co tam podane. Bez tego powiadomienia mogą się spóźniać.

### Połączenie telefonu z komputerem

1. Oba urządzenia muszą być w tym samym Wi-Fi.
2. Komputer: Ustawienia → Telefon i komputer → **Połącz telefon**. Gdy Windows zapyta o zaporę, kliknij **Zezwól**.
3. Telefon: Ustawienia → Telefon i komputer → **Zeskanuj kod** i zrób zdjęcie kodu z ekranu.

Komputer musi być włączony, żeby telefon mógł się z nim zsynchronizować. Zmiany zrobione poza domem dołączą po powrocie.

### Synchronizacja przez internet (konto GitHub)

To dodatek dla tych, którzy chcą synchronizacji także poza domem. Konto jest darmowe i zakładasz je raz.

1. **Załóż konto:** wejdź na [github.com/signup](https://github.com/signup). Najszybciej jest przez „Continue with Google”. Możesz też wpisać e-mail, nowe hasło i wymyśloną nazwę, a potem kliknąć „Create account”.
2. **Potwierdź e-mail:** GitHub wyśle kod. Przepisz go na stronie. Jeśli go nie ma, zajrzyj do spamu.
3. **Zaloguj się na telefonie:** Ustawienia → Telefon i komputer → **Zaloguj przez GitHub**. Skopiuj kod, który pokaże aplikacja, wklej go na stronie, kliknij „Continue” i „Authorize”.
4. **Zrób to samo na komputerze**, tym samym kontem. Dane wyrównają się same.

Ten sam samouczek jest w aplikacji.

### Prywatność

- Przypomnienia i grafik są zapisane tylko na Twoich urządzeniach. Aplikacja nie ma własnego serwera, reklam ani śledzenia.
- Połączenie telefonu z komputerem jest szyfrowane kluczem z kodu QR i nie wychodzi poza sieć domową.
- Zdjęcia grafiku są czytane na urządzeniu i nigdzie nie są wysyłane. Na Androidzie pomaga w tym biblioteka Google ML Kit. Może ona wysyłać do Google dane techniczne, takie jak model telefonu, wersja systemu i kody błędów ([szczegóły](https://developers.google.com/ml-kit/android-data-disclosure)). Zdjęć ani przypomnień nie wysyła.
- Poza tym aplikacja łączy się z internetem tylko po to, żeby sprawdzić nową wersję na GitHubie, oraz do synchronizacji, jeśli sam zalogujesz się przez GitHub. Przypomnienia, grafik oraz imię i nazwisko w grafiku trafiają wtedy do tajnego Gista na Twoim koncie. Tajny Gist nie jest nigdzie pokazywany, ale otworzy go każdy, kto zna link, więc go nie udostępniaj.

### Aktualizacje

1. Ustawienia → Aktualizacje → **Sprawdź aktualizację**.
2. Gdy jest nowa wersja, zobaczysz jej numer i listę zmian.
3. **Komputer:** kliknij „Pobierz i zainstaluj”. **Telefon:** dotknij „Pobierz aktualizację”, potem powiadomienia „Aktualizacja pobrana”, pliku „Przypominajka” i „Aktualizuj”.

Dane i ustawienia zostają. Ten sam samouczek jest w aplikacji. Lista wszystkich zmian: [wydania](https://github.com/Frogchian/publiczna-przypominajka-rust/releases).

### Licencja

Aplikacja jest darmowa. Możesz jej używać i przekazywać instalatory w niezmienionej postaci. Lista użytych bibliotek: [LICENCJE.md](LICENCJE.md).

Znalazłeś błąd albo masz pomysł? Kliknij „Zgłoś błąd” u góry aplikacji (działa też bez konta) albo napisz w zakładce [Issues](https://github.com/Frogchian/publiczna-przypominajka-rust/issues).

## English

Reminders and your work schedule on Windows and Android. Free, no ads, no account needed.

- **Type a plain sentence:** “tomorrow 3pm dentist”, “every 2 weeks water the plants”, “in 2h laundry”.
- **Work schedule:** typed in by hand, as text (“1-9 15-22; 10 off”) or read from a photo. Photos work with a table for the whole month, with people in rows and days in columns. In the evening it tells you when you start tomorrow. You can send the finished schedule by text message, WhatsApp or Messenger.
- **Work, school or your own plans:** you choose on first start, and names, icons and notifications follow.
- **School timetable:** take a photo and the app reads your class hours. They repeat every week until the end of the school year or another date.
- **Notifications:** the day before, on the day, before a shift. With “Done” and “Remind in 10 min” buttons.
- **Home screen widget** with your next shift and a list of reminders.
- **Same data on your phone and computer.** Link them with a QR code over your home Wi-Fi. You can also sign in with GitHub, and then syncing works everywhere.
- **Optional PIN lock:** 4 digits when you open the app. Turn it on, change it or turn it off in Settings.

### Installing on a computer (Windows 10 and 11)

1. Download `Przypominajka-Setup.exe` from the [latest release](https://github.com/Frogchian/publiczna-przypominajka-rust/releases/latest) and run it.
2. Windows may show “Windows protected your PC”, because the installer has no paid certificate. Click **More info → Run anyway**.

### Installing on a phone (Android 7 or newer, 64-bit, so nearly any phone from recent years)

1. Download `Przypominajka.apk` from the [latest release](https://github.com/Frogchian/publiczna-przypominajka-rust/releases/latest) and open the file.
2. Android will ask for permission to install from this source. Allow it and go back to the installation.
3. If Play Protect warns about an unknown app, choose **More details → Install anyway**.
4. In the app open Settings → Permissions and follow the steps. Without them notifications may be late.

### Linking your phone and computer

1. Both devices must be on the same Wi-Fi.
2. Computer: Settings → Phone and computer → **Link a phone**. If Windows asks about the firewall, click **Allow**.
3. Phone: Settings → Phone and computer → **Scan the code** and take a photo of the code on the screen.

The computer has to be on for the phone to sync with it. Changes made away from home are added when you get back.

### Syncing over the internet (GitHub account)

This is optional, for syncing outside your home too. The account is free and you create it once.

1. **Create an account:** go to [github.com/signup](https://github.com/signup). The fastest way is “Continue with Google”. You can also enter your email, a new password and a username, then click “Create account”.
2. **Confirm your email:** GitHub sends you a code. Enter it on the page. If you can't find it, check your spam folder.
3. **Sign in on the phone:** Settings → Phone and computer → **Sign in with GitHub**. Copy the code shown in the app, paste it on the page, then click “Continue” and “Authorize”.
4. **Do the same on the computer** with the same account. Your data then syncs by itself.

The same guide is in the app.

### Privacy

- Your reminders and schedule are stored only on your devices. The app has no server of its own, no ads and no tracking.
- The link between your phone and computer is encrypted with the key from the QR code and stays in your home network.
- Schedule photos are read on the device and never sent anywhere. On Android this uses Google's ML Kit library, which may send technical data to Google, such as the phone model, system version and error codes ([details](https://developers.google.com/ml-kit/android-data-disclosure)). It doesn't send photos or reminders.
- Apart from that, the app goes online only to check for a new version on GitHub, and to sync if you choose to sign in with GitHub. Your reminders, schedule and the name used in the schedule are then kept in a secret Gist on your account. A secret Gist isn't listed anywhere, but anyone who knows its link can open it, so don't share it.

### Updates

1. Settings → Updates → **Check for updates**.
2. If there's a new version, you'll see its number and a list of changes.
3. **Computer:** click “Download and install”. **Phone:** tap “Download the update”, then the “Update downloaded” notification, the “Przypominajka” file and “Update”.

Your data and settings stay. The same guide is in the app. All changes: [releases](https://github.com/Frogchian/publiczna-przypominajka-rust/releases).

### Licence

The app is free. You may use it and share the unmodified installers. Libraries used: [LICENCJE.md](LICENCJE.md).

Found a bug or have an idea? Click “Report a bug” at the top of the app (no account needed) or write in [Issues](https://github.com/Frogchian/publiczna-przypominajka-rust/issues).
