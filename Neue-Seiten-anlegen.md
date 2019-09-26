Um eine neue Seite auf der Website anzulegen, die auch im Menü auftaucht, erstelle einfach eine neue Datei direkt auf der obersten Ebene des Repository. Der Dateiname sollte relativ kurz sein und keine Leerzeichen, Sonderzeichen oder Umlaute enthalten und auf `.md` enden. 

![Screenshot of "Create new file" button](/test-wik/test-wik.github.io/raw/master/doc-images/create-new-file.png)

Eine Seite muss immer mit dem folgenden Bereich anfangen:

```
---
layout: page
title: About
permalink: /about/
---
```

Danach kann der eigentliche Inhalt kommen. Lasse `layout: page` so bestehen. Aber den `title:` kannst du beliebig anpassen. Und auch den `permalink` ändere auf etwas, was es noch nicht gibt. (Der Name den du auch für deine Datei genutzt hast ist meist eine gute Wahl). 