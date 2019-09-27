Um einen neuen Blogpost zu erstellen, erstelle eine neue Datei im Ordner [`_posts`](../tree/master/_posts). Die Datei muss einem gewissen Namensschema folgen (Beispiele findest du auch dort im Ordner):
- Sie sollte mit dem Jahr-Monat-Tag anfangen, nach dem Schema `JJJJ-MM-TT-`, also z.B. `2019-09-27-`
- Dann folgt ein beliebiger Name (ohne Leerzeichen)
- Zuletzt die Endung `.markdown` oder `.md` (welche du wählst sollte keine Rolle spielen)

Insgesamt könnte die Datei also z.B. heißen `2019-09-25-erster-Blogpost.md`. 

Das Datum sollte dem Datum entsprechen, dass nachher auch unter dem Blogpost stehen soll. Meist ist das der aktuelle Tag, es kann auch ein Tag in der Vergangenheit sein. Ein Tag in der Zukunft funktioniert nicht, da bei der Generierung der Website nur Blogposts mit Datum in der Vergangenheit berücksichtigt werden.

### Kopfzeile

Der Anfang der Blogpost-Datei sollte so aussehen:

```
---
layout: post
title:  "Titel des Beitrags"
date:   2019-09-26 12:03:47 +0200
author: Conny
---
```
Nach dem zweiten `---` kannst du beliebigen Inhalt schreiben. 

Den `title` kannst du beliebig anpassen, eben so den `author`. Passe das Datum unter `date` an, sodass der Tag dem Tag im Dateinamen entspricht. Die Uhrzeit taucht bisher nirgendwo auf, wähle dort im Zweifelsfall einfach `12:00:00 +0200`. Die Uhrzeit spielt nur eine Rolle, wenn du mehrere Blogposts am selben Tag schreibst. In diesem Fall wird sie genutzt um die Blogposts des selben Tages zu sortieren, sodass der "neueste" ganz oben steht.