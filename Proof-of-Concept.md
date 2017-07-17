### Problemszenario 1:

<br>**Risiko:** Die vom Programm zur Verfügung gestellte Funktion, die die Empfehlungen von ähnlichen Filmen auf Basis der Favoriten eines Users ermöglicht, schlägt fehl.
<br>**Fail-Kriterium:** In der Datenbank sind keine Genres  im Bezug auf die Empfehlungen vorhanden. 
<br>**Fallback:** Ausgabe der allgemein beliebtesten Filme.
<br>**Exit-Bedingung:** Fehlermeldung bei einem neuen User, von dem noch keine Daten hinzugefügt wurden.                        

### Problemszenario 2:

<br>**Risiko:** Suchanfrage liefert keine Ergebnisse
<br>**Fail-Kriterium:** Es konnten keine Übereinstimmungen zur Suchanfrage in der Datenbank gefunden werden.
<br>**Alternative Lösung:** Fehlermeldung senden, die auf Eingabeüberprüfung verweist.
<br>**Exit-Bedingung:** Fehlermeldung bei einem neuen Benutzer, von dem noch keine Daten hinzugefügt wurden.
