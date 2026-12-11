# Hetman

**Companion for Age of Empires IV** · Windows 10/11 · free, no ads

[Polski](#polski) · [English](#english)

---

## Polski

Hetman to darmowa aplikacja na Windows dla graczy Age of Empires IV: profil i
historia meczów z AoE4 World, briefing przeciwników na ekranie ładowania,
analiza powtórek, build ordery i statystyki cywilizacji. Wszystkie dane
zostają na Twoim komputerze.

To jest **wersja testowa**. Mogą się zdarzać błędy, właśnie po to są testy.

### Instalacja

1. Pobierz `Hetman_<wersja>_x64-setup.exe` (z wiadomości na Discordzie albo z
   zakładki **Releases** tego repozytorium).
2. Uruchom instalator. Windows może pokazać „System Windows ochronił ten
   komputer”, bo instalator nie jest jeszcze podpisany. Kliknij **Więcej
   informacji → Uruchom mimo to**.
3. Instalacja nie wymaga uprawnień administratora. Hetmana uruchomisz z menu
   Start.
4. Jeśli masz starą wersję pod nazwą **AOE4 COMMAND**, instalator zaproponuje
   jej odinstalowanie, a potem zapyta, czy usunąć jej dane (domyślnie **Nie**:
   Hetman używa tych samych danych i je zachowa).

### Ostrzeżenia Windows i antywirusów

Instalator nie jest jeszcze podpisany certyfikatem, więc Windows SmartScreen
pokazuje ostrzeżenie, a pojedyncze antywirusy oparte na uczeniu maszynowym
mogą go oznaczyć (dla wersji 0.2.0 był to jeden silnik na VirusTotal, Trapmine,
„Malicious.moderate.ml.score”, pozostałe czysto). To typowe dla nowych,
niepodpisanych programów.

Sprawdź, czy masz ten sam plik co my: w PowerShellu uruchom
`Get-FileHash .\Hetman_0.2.1_x64-setup.exe` i porównaj wynik z sumą poniżej.
Pełny wynik skanu: [VirusTotal](https://www.virustotal.com/gui/file/4d26dcbca3703e2771f0d13faab29e78bd3be1741d868db278cc0e1088c84c6f).

| Wersja | SHA-256 |
|---|---|
| 0.2.1 | `4d26dcbca3703e2771f0d13faab29e78bd3be1741d868db278cc0e1088c84c6f` |
| 0.2.0 | `47fbfebcf03435fd93621b87ba4032b9df5af267e838e0218816789be48b5592` |

Odinstalowanie: Ustawienia Windows → Aplikacje → Hetman → Odinstaluj.

### Co sprawdzić

Najbardziej przydadzą się te rzeczy:

1. **Mój profil:** wyszukaj swój nick i połącz profil AoE4 World. Czy mecze i
   ranking się zgadzają?
2. **Centrum dowodzenia:** czy statystyki i ostatnie mecze wyglądają sensownie?
3. **Briefing przeciwników:** zostaw Hetmana włączonego i wejdź do meczu
   rankingowego. Na ekranie ładowania powinien pojawić się briefing
   przeciwników. Czy jest czytelny i czy dane pasują do przeciwnika?
4. **Laboratorium powtórek:** czy znalazło folder z powtórkami i czy analiza
   Twoich gier działa?
5. **Baza wiedzy i Laboratorium cywilizacji:** build ordery, notatki,
   statystyki cywilizacji.
6. **Język:** Ustawienia → język interfejsu (polski, angielski, niemiecki,
   francuski, rosyjski, chiński). Czy coś jest nieprzetłumaczone albo dziwnie
   brzmi?

Hetman niczego nie zmienia w grze i nie czyta jej pamięci: korzysta tylko z
publicznego API AoE4 World, plików powtórek i dziennika gry.

### Jak zgłosić błąd albo pomysł

**Z aplikacji:** kliknij **Błąd lub pomysł** na górnym pasku, wybierz **Błąd**
albo **Propozycja**, opisz sprawę i kliknij **Wyślij zgłoszenie**. Konto GitHub
nie jest potrzebne. Przy błędzie wersja aplikacji, Windows, ekran i ostatnie
kroki dołączą się same (bez nazw graczy i ścieżek plików); przy propozycji
tylko wersja aplikacji. Zgłoszenie pojawi się w zakładce **Issues** tego
repozytorium.

Jeśli wysyłka się nie uda, okno zaproponuje otwarcie zgłoszenia w
przeglądarce (wtedy potrzebne jest darmowe konto GitHub). Możesz też opisać
błąd na Discordzie, najlepiej ze zrzutem ekranu i wersją aplikacji (widać ją
na górnym pasku).

Jeśli aplikacja w ogóle się nie uruchamia, załóż zgłoszenie ręcznie:
[Issues → New issue](../../issues/new/choose).

### Prywatność

To publiczne repozytorium: zgłoszenia i załączniki widzą wszyscy. Nie publikuj
haseł, tokenów, danych osobowych ani plików z prywatnymi informacjami. Przed
dodaniem zrzutu ekranu lub logów sprawdź, czy nie zawierają takich danych.

---

## English

Hetman is a free Windows app for Age of Empires IV players: profile and match
history from AoE4 World, an opponent briefing on the loading screen, replay
analysis, build orders and civilization statistics. All data stays on your
computer.

This is a **test build**. Expect bugs; that is what testing is for.

### Install

1. Download `Hetman_<version>_x64-setup.exe` (from the Discord message or the
   **Releases** tab of this repository).
2. Run the installer. Windows may show "Windows protected your PC" because
   the installer is not signed yet. Click **More info → Run anyway**.
3. No administrator rights are needed. Start Hetman from the Start menu.
4. If you have the old version named **AOE4 COMMAND**, the installer offers to
   uninstall it and then asks whether to delete its data (default **No**:
   Hetman uses the same data and keeps it).

### Windows and antivirus warnings

The installer is not code-signed yet, so Windows SmartScreen warns, and a
few machine-learning antivirus engines may flag it (for 0.2.0 it was one engine on
VirusTotal, Trapmine, "Malicious.moderate.ml.score"; all others clean). This
is common for new, unsigned programs.

Check that you have the same file as we do: in PowerShell run
`Get-FileHash .\Hetman_0.2.1_x64-setup.exe` and compare the result with the
hash below. Full scan result: [VirusTotal](https://www.virustotal.com/gui/file/4d26dcbca3703e2771f0d13faab29e78bd3be1741d868db278cc0e1088c84c6f).

| Version | SHA-256 |
|---|---|
| 0.2.1 | `4d26dcbca3703e2771f0d13faab29e78bd3be1741d868db278cc0e1088c84c6f` |
| 0.2.0 | `47fbfebcf03435fd93621b87ba4032b9df5af267e838e0218816789be48b5592` |

Uninstall: Windows Settings → Apps → Hetman → Uninstall.

### What to test

1. **My Profile:** search for your name and link your AoE4 World profile. Are
   the matches and rating right?
2. **Command Center:** do the statistics and recent matches make sense?
3. **Opponent briefing:** keep Hetman running and start a ranked match. The
   opponent briefing should appear on the loading screen. Is it readable, and
   does it match your opponent?
4. **Replay Lab:** did it find your replay folder, and does the analysis of
   your games work?
5. **Knowledge Base and Civilization Lab:** build orders, notes,
   civilization statistics.
6. **Language:** Settings → interface language (Polish, English, German,
   French, Russian, Chinese). Is anything untranslated or odd?

Hetman changes nothing in the game and does not read its memory: it uses
only the public AoE4 World API, replay files and the game's log.

### How to report a bug or suggest an idea

**From the app:** click **Bug or idea** in the top bar, choose **Bug** or
**Suggestion**, describe it and click **Send report**. No GitHub account is
needed. For a bug, the app version, Windows version, screen and recent
actions are attached automatically (no player names or file paths); for a
suggestion, only the app version. The report appears under **Issues** in
this repository.

If sending fails, the dialog offers to open the report in your browser (a
free GitHub account is needed then). You can also describe the bug on
Discord, ideally with a screenshot and the app version (shown in the top
bar).

If the app does not start at all, open an issue by hand:
[Issues → New issue](../../issues/new/choose).

### Privacy

This repository is public: everyone can see reports and attachments. Do not
post passwords, tokens, personal data or files with private information.
Check screenshots and logs for such data before adding them.

---

Hetman is an independent, unofficial project, not affiliated with or endorsed
by Microsoft. Age of Empires IV © Microsoft Corporation. Hetman was created
under Microsoft's "Game Content Usage Rules" using assets from Age of Empires
IV, and it is not endorsed by or affiliated with Microsoft.
