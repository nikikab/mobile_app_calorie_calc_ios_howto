# 6. Essensfoto: Gemini-Schätzung

Gemini schätzt die Mahlzeit anhand des Fotos: Name, Gramm, Kalorien und Makros.

**Voraussetzungen:** Ein Gemini-API-Schlüssel in den Einstellungen (siehe Szenario 10) und deine Zustimmung zum Senden von Fotos. Solange ein Schlüssel gesetzt ist, wird das Foto bei jeder Aufnahme an Google gesendet.

## Schritte

1. Fotografiere das Essen oder wähle ein Foto. Beim ersten Mal fragt ein Dialog **An Google Gemini senden?**; lies ihn und tippe auf **Zustimmen und fortfahren**. Mit **Nicht jetzt** wird nichts gesendet.

2. Nach einigen Sekunden erscheint die Gemini-Schätzung unter dem Foto, eine Karte pro Essen mit seinen Zutaten.

   ![Essensfoto: Gemini-Schätzung – 2](../../media/06-photo-gemini-estimate/en-01-estimate.png)

3. Tippe auf der Karte auf das grüne **Hinzufügen**. Der Eintrag geht als Schätzung mit dem Foto in die gewählte Mahlzeit. Der Stern speichert das Gericht als Favorit.

## Ergebnis

Schätzungen sind ungefähr. Stimmt etwas nicht, korrigiere es mit dem nächsten Szenario. Ohne Schlüssel bekommt das Foto nur die Labels vom Gerät. Ist das Modell überlastet oder bricht die Verbindung ab, erscheint unter der Meldung die Schaltfläche **Erneut versuchen**, die dasselbe Foto noch einmal sendet; eine fehlgeschlagene Schätzung verbraucht kein Gratis-Foto. Zu den 2 Gratis-Fotos pro Tag siehe Szenario 5.

---

[← Zurück](05-photo-offline-labels.md) · [Zum Inhalt](../../README.de.md#inhalt) · [Weiter →](07-edit-estimate-add-all.md)
