# Visualisierungen zur linearen Algebra

Lukas Schreyögg · Physik B.Sc., TU München

Lineare Algebra war der erste Kurs an der TU München, in dem mir Bilder mehr halfen als Formeln: Eine Matrix bildet die Ebene ab, und viele ihrer Eigenschaften lassen sich daran erkennen, wie sie ein Gitter verändert. Zu diesen Ideen entwickle ich kleine interaktive Seiten: ein Bild zum Ziehen, die passenden Zahlen und ein Vergleich mit einem exakten Ergebnis.

**Ausprobieren:** index.html

## Lineare Abbildungen

![Was macht eine Matrix mit der Ebene?](linear-maps/preview.png)

**Was macht eine Matrix mit der Ebene?** Ziehe an den Spitzen von Ae₁ und Ae₂: Die Spalten von A geben an, wohin die beiden Einheitsvektoren abgebildet werden, und das ganze Gitter folgt ihnen. Das Einheitsquadrat wird zu einem Parallelogramm mit orientierter Fläche det A; der Einheitskreis wird zu einer Ellipse mit den Halbachsen σ₁ und σ₂.

Die Idee, ihre erneute Anwendung und eine numerische Kontrolle findest du auf der Seite unter *Funktionsweise* und *Kontrolle*.

## Geplante Seiten

- Eigenvektoren: Richtungen, in denen eine Matrix nur streckt
- Lineare Gleichungssysteme: Geraden und Ebenen, die sich in einem Punkt, gar nicht oder entlang einer Geraden schneiden
- Basiswechsel: derselbe Vektor in zwei Koordinatensystemen
- Projektion und Ausgleichsrechnung: das Gram-Schmidt-Verfahren Schritt für Schritt und die Ausgleichsgerade
- Quadratische Formen: Ellipsen und Hyperbeln mit ihren Hauptachsen

## So verwendest du die Seiten

Öffne `index.html` in einem beliebigen Browser. Jede Seite ist eine einzelne HTML-Datei mit reinem JavaScript; sie benötigt weder einen Build-Schritt noch zusätzliche Bibliotheken.

## Entstehung

Ich entwickle diese Seiten gemeinsam mit Claude (Anthropic) als Programmierassistenz. Die Idee, die Auswahl der dargestellten Inhalte und die Kontrollen stammen von mir. Den größten Teil des JavaScript-Codes schreibt Claude.
