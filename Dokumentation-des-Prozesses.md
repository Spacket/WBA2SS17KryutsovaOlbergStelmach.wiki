Anfangs haben wir uns die Frage gestellt, was ein Filmfan wohl für einfache übersichtliche Funktionen haben möchte um Filme zu organisieren.

Wie kann ich meine Filmfavoriten am besten verwalten? <br>
- **Lösung:** Eine Anwendung die eine Verwaltung von Usern und Favoritenlisten ermöglicht.

Welche Filme gibt es noch, die ich nicht kenne?<br>
- **Lösung:** Ein Algorithmus der auf der Basis meines Filmgeschmacks Vorschläge liefert.

Wie kann ich alle meine Filmfavoriten auf dauer speichern und verwalten?<br>
- **Lösung:** Eine online Datenhaltung mit Favoritenlisten und Usern.


Nachdem wir uns über die Hauptmerkmale einig waren, überlegten wir welche Ressourcen relevant für die Anwendung wären. Um eine einfache Übersicht zu erhalten, haben wir uns für 2 Ressourcen entschieden. Die Ressource User und die Unterressource 
Favoriten. Unsere Anwendung sollte Userprofile erstellen können, welche auch eine Favoritenliste beinhaltet. Dadurch kann man seine Lieblingsfilme einfach in seinem Profil ablegen, zusätzlich sollte es ggf. eine Loginfunktion haben, damit jeder User seine eigene private Sammlung erstellen kann. Es sollte außerdem möglich sein, passende Filme zu finden, anhand von Genres, Schauspielern oder anderen Keywords.

Doch schnell haben wir bemerkt, dass eine Umsetzung mit Login in Funktion gar nicht so einfach ist und so verzichteten wir auf diese Funktionalität und entschieden uns dafür lieber jedem User eine eindeutige ID zu zuordnen. Unter dieser ID können die Userdaten eingesehen werden.

Zusätzlich wollten wir eine separate Favoritenliste erstellen, welche ihre eigenen IDs hatte. Jedoch hat dies bei der implementierung mehrere Probleme ergeben. Auf Grund dessen, waren wir uns einig, das die User_id ausreichend ist, da man dort einem User die Favoritenliste eindeutig zuordnen kann und es auch später einfach wird, wenn man einem User folgen möchte.

Auch andere Funktionen haben wir zunächst aus Zeitmangel und mehreren Implementierungsschwierigkeiten zunächst verworfen. Siehe dafür: https://github.com/Spacket/WBA2SS17KryutsovaOlbergStelmach/wiki/3.-Funktionen

Nun stand die Realisierung des Dienstgebers im Vordergrund unseres Projekts. Es war relativ schnell möglich per POST, DELETE und GET Anfragen User samt Favoritenliste hinzuzufügen, zu ändern, abzufragen und zu löschen.

Als nächster Meilenstein unseres Projekts erstellten wir Use-Cases. Diese beinhalteten alle Anforderungen an den Dienstnutzer. Dies war besonders wichtig um eine Grundlage zur Implementierung des Dienstnutzers zu schaffen. 
Ein wichtiges Merkmal unserer Anwendung war es Empfehlungen basierend auf den favorisierten Filmen des Nutzers darzustellen. Nach mehreren verschiedenen Versuchen haben wir uns entschieden, dies Anhand von Genres umzusetzen, da Genres insgesamt ein gutes Profil der favorisierten Filme erstellt. Somit nutzten wir von der API bereit gestellte Genres zu jedem Film, um daraus eine Berechnung der meist genutzten Genres zu erstellen und diese auszuwerten.

Zwischendurch gab es noch kleinere Bugs und Implementierungsprobleme, die jedoch mit Hilfe anderer Kommilitonen schnell behoben werden konnten.