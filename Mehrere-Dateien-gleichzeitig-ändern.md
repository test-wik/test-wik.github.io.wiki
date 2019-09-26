Um eine Anpassung der Website an mehreren Stellen gleichzeitig vorzunehmen (z.B. um Gender-Sternchen überall einzufügen), starte wie bei der [einfachen Änderung](Deine-erste-Änderung-der-Website) und folge den Schritten dort bis du einen [Pull Request](Pull-Request-erstellen) erstellt hast.

Als nächstes wirst du deine neu erstellt Variante ("branch") weiter anpassen. Merke dir dazu deine Branch-Namen. Nehmen wir an, dein branch heißt `gendern`, dann solltest du jetzt einen Pull Request haben, der ungefähr so aussieht: 

![Screenshot of Pr for branch `gendern`](/test-wik/test-wik.github.io/raw/master/doc-images/gender-pr.png)

Klicke auf den Branch-Namen (in unserem Beispiel `gendern`). Du solltest nun wieder in der Dateiübersicht sein, aber die Dateien mit deinen Änderungen sehen. Verifiziere, dass oben dein "Branch" ausgewählt ist und auch ein Link zu deinem Pull Request erscheint um sicherzugehen, dass du im nächsten Schritt die Dateien der richtigen Variante ("auf dem richtigen Branch") änderst:

![Screenshot of selected branch `gendern`](/test-wik/test-wik.github.io/raw/master/doc-images/selected-branch.png)

Wähle nun die nächste Datei aus, die du ändern möchtest und [editiere sie mit Hilfe des Web-Editors](Editor) oder füge eine neue Seite hinzu oder mache weitere Änderungen die du brauchst. Unter dem Editor siehst du nun dass im unteren Bereich die Option "Commit directly to the `mein-branch` branch" vorausgewählt ist. 

![Screenshot of Commit Box](/test-wik/test-wik.github.io/raw/master/doc-images/commit-to-same-branch.png)

Nutze diese Vorauswahl so, dadurch wird deine existierende Variante, für die schon ein Pull Request besteht, aktualisiert und du erstellst nicht eine neue Variante. Sobald du die weiteren Änderungen "committed" hast, gehe zurück zu deinem Pull Request (Schaue dazu in dir ["Pull Requests" Übersicht](../../pulls)). Du solltest sehen, dass die verschiedenen Änderungsschritte die du gemacht hast alle dort auftauchen und auch eine Vorschau für jede der Versionen erstellt wurde. 

![Screenshot of multiple commits in PR](/test-wik/test-wik.github.io/raw/master/doc-images/multiple-commits-in-pr.png)

Klicke auf den "Files changed" tab um eine Übersicht über all deine Änderungen in den verschiedenen Dateien zu bekommen:

![Screenshot of files changed tab in PR](/test-wik/test-wik.github.io/raw/master/doc-images/files-changed-tab.png)

Wenn alles so aussieht, wie du es erwartest und auch die Vorschau so aussieht wie gewünscht, finde jemanden, der deine Änderungen [prüft und bestätigt](Review) bevor sie [in die Hauptversion übernommen](Merge) werden. 