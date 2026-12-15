# aslan-group.com – neue Website hochladen

## Dateien
- `index.html` – Startseite (Leistungen, Warum, Angebote, Über uns, Kontakt)
- `style.css` – Gestaltung
- `kontakt.php` – verschickt das Kontaktformular an info@aslan-group.com
- `impressum.html`, `datenschutz.html` – ENTWÜRFE, gelb markierte Stellen ausfüllen und rechtlich prüfen lassen
- `robots.txt`, `sitemap.xml` – für Google

## Vor dem Hochladen
1. Objektfotos in den Ordner `img/` legen (Dateinamen siehe `img/LIESMICH.txt`). Ohne Foto erscheint eine neutrale dunkle Fläche.
2. Impressum: gelb markierte Stelle (Aufsichtsbehörde) prüfen. Impressum und Datenschutz rechtlich prüfen lassen.
3. Im Strato-Kundenlogin prüfen, ob das Paket **Webspace mit SFTP und PHP** enthält. Ein reines Baukasten-Paket hat das unter Umständen nicht – dann Paket wechseln oder Strato fragen.

## Hochladen
1. Im Strato-Kundenlogin SFTP-Zugangsdaten anlegen bzw. ansehen.
2. Mit einem SFTP-Programm (z. B. FileZilla oder Cyberduck) verbinden.
3. Alle Dateien in das Verzeichnis laden, auf das die Domain zeigt (meist das Hauptverzeichnis `/`).
4. In den Domain-Einstellungen bei Strato die Domain aslan-group.com vom Homepage-Baukasten auf den Webspace umstellen, falls sie noch auf den Baukasten zeigt.
5. SSL/HTTPS für die Domain aktivieren (bei Strato im Paket enthalten).

## Danach testen
- https://aslan-group.com aufrufen, auf Handy und PC.
- Kontaktformular einmal selbst abschicken und prüfen, ob die Mail ankommt (auch im Spam-Ordner).
- In der Google Search Console die Domain anmelden und `https://aslan-group.com/sitemap.xml` einreichen.

## Später sinnvoll
- Logo idealerweise auch als Vektordatei (SVG) besorgen – dann ist es auf allen Bildschirmen gestochen scharf.
- Echte Fotos von Objekten/Team ergänzen.
- Referenzen (umgesetzte Projekte) als eigenen Abschnitt.

## Objekte aktuell halten
Die Objekte auf der Startseite sind eine feste Auswahl (Stand 15.12.2026). Es kommen nur Objekte auf die Seite, die über Kaan Aslan, Rion Shala oder Stefan Thiede inseriert sind. Wird ein Objekt verkauft oder kommt eines dazu,
in `index.html` den jeweiligen Block `<a class="listing" ...> ... </a>` löschen bzw. kopieren und anpassen.
Kauf-Objekte haben `data-t="kauf"`, Miet-Objekte `data-t="miete"`.
Auch die Bewertungszahlen (4,6 / 9 Bewertungen / 100 %) bei Bedarf anpassen.
