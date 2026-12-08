# Event-Fakten secretbusiness.live/online/ (abgerufen am 08.12.2026)

## Ergebnis: Seite nicht lesbar

Die Seite https://secretbusiness.live/online/ (ohne Tracking-Parameter) war aus der
Cloud-Umgebung nicht lesbar. Es gibt deshalb **keine** Fakten zu Titel, Datum, Uhrzeit,
Dauer, Countdown, Veranstalter, Tickets, Anmeldung oder Knöpfen. Nichts davon ist hier
geraten oder ergänzt.

### Was genau passiert ist

1. **curl** (08.12.2026, 12:22 UTC): Der Server antwortet mit `HTTP/2 429` und liefert
   statt der Event-Seite die Bot-Prüfung von Vercel aus.

   Antwort-Header (wörtlich, gekürzt):

   ```
   HTTP/2 429
   cache-control: private, no-store, max-age=0
   content-type: text/html; charset=utf-8
   server: Vercel
   x-vercel-id: iad1::1796732561-fxmEACqUbfMin1rNndAwWTzXyjCBIvlC-8d3f706464f5
   x-vercel-mitigated: challenge
   date: Tue, 08 Dec 2026 12:22:41 GMT
   ```

   Seitentitel der ausgelieferten Seite: `Vercel Security Checkpoint`
   Sichtbarer Text der ausgelieferten Seite (wörtlich):

   ```
   We're verifying your browser
   Vercel Security Checkpoint
   |
   iad1::1796732545-xhiRziAgyfZGd11PrbH1mAB1NS69kkZl-e10df31133ba
   Enable JavaScript to continue
   ```

2. **Chromium per Playwright:** Der Versuch, die Seite mit dem vorinstallierten Chromium zu
   öffnen und die Vercel-Prüfung im Browser durchlaufen zu lassen, wurde in dieser Sitzung
   von der Rechteprüfung abgelehnt (Meldung: „Permission for this action was denied by the
   Claude Code auto mode classifier. Reason: [Unauthorized Access]“). Die Prüfung ist eine
   Sperre gegen automatische Zugriffe, deshalb wurde sie nicht auf anderem Weg umgangen.

### Was jetzt helfen würde

- Die Seite selbst im Browser öffnen und den Text kopieren, oder einen Screenshot schicken.
- Laut `CLAUDE.md` ging das Lesen beim letzten Mal über den Apify-Connector
  (`apify--web-fetch` mit `wait`). Der war in dieser Sitzung nicht verbunden.
- Alternativ die Erlaubnis für den Playwright-Abruf in den Einstellungen freigeben, dann
  kann der Abruf wiederholt werden.

## Anhang: sichtbarer Text der Seite

Kein Text der Event-Seite verfügbar, nur der oben zitierte Text der Vercel-Prüfung.
