# Max-Schmeling-Halle-Warner

Schaut jeden Morgen auf die [Eventseite der Max-Schmeling-Halle](https://www.max-schmeling-halle.de/events)
und schickt eine Push-Nachricht aufs Handy, wenn dort heute eine Veranstaltung ist.

Läuft komplett über GitHub Actions, die Nachrichten kommen über [ntfy](https://ntfy.sh).

## Abonnieren

Wer die Warnungen bekommen will, installiert die ntfy-App und abonniert den
öffentlichen Kanal **`max-schmeling-halle-warner`**.

Test: Unter **Actions → Parkplatz Checker → Run workflow** den Modus `testnachricht` starten und prüfen, ob die Nachricht ankommt.

## Manuell starten

**Run workflow** hat drei Modi:

| Modus | Was passiert |
|---|---|
| `normal` | wie der tägliche Lauf |
| `testnachricht` | schickt nur eine Test-Nachricht |
| `trockenlauf` | sendet nichts, zeigt im Log alle erkannten Termine und die Nachrichten, die rausgehen würden |

Optional lässt sich ein anderes Datum (JJJJ-MM-TT) prüfen, z. B. ein Tag, an dem sicher etwas los ist.

Lokal:

```sh
pip install -r requirements.txt
python main.py --dry-run
python main.py --dry-run --datum 2026-11-14
python -m unittest -v
```

## Gut zu wissen

- Der Check läuft täglich um 07:47 Uhr Berliner Zeit. GitHub startet geplante Läufe manchmal etwas später.
- GitHub schaltet geplante Workflows in öffentlichen Repos ab, wenn 60 Tage lang nichts im Repo passiert ist.
  Dann unter **Actions → Parkplatz Checker** auf **Enable workflow** klicken.
- Seit Ende November 2026 hat die Website eine Bot-Prüfung („Einen Moment bitte …“), die Abrufe von
  GitHub oft aufhält. Das Skript versucht es dann nach 15 Sekunden noch einmal mit einer ehrlichen
  Skript-Kennung. Bleibt es bei der Prüfung, wird **keine Push** gesendet: Der Lauf schlägt nur fehl,
  und im Log steht „Keine Push gesendet: Die Bot-Prüfung der Website hat den Abruf aufgehalten“.
  Die Prüfung wird respektiert und nicht umgangen.
- Erkennt das Skript aus einem anderen Grund keine Termine (z. B. nach einem Website-Umbau), kommt eine
  Fehler-Push mit Link zum Log. Sie zeigt HTTP-Status, Seitentitel und einen Textauszug dessen, was ankam.
