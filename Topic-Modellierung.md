Topic Modellierung

### Topic (User) Favoritenliste:<br>
Ein User kann beliebig viele Filme auf die Favoritenliste setzen.<br>
Er ist in der Lage Filme hinzuzufügen und auch wieder aus der Favoritenliste zu entfernen <br>

**Dienstnutzer:**<br>
pub: favorites/:user_id<br>

**Benutzer-Client:**<br>
sub: followUser/:user_id<br>

### Topic User:<br>
Ein User kann beliebig viele Filme, Schauspieler, Genres, andere Keywords abrufen.

**Dienstnutzer:**<br>
pub: filmtitel, schauspieler, genre, keywords<br>
