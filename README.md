# Hoi, ich bin Benjamin

Seit 2009 entwickle ich Software, die meiste Zeit im Backend mit PHP und Symfony. Heute arbeite ich als Tech Lead in der Schweiz.

Schon vor den KI-Agenten habe ich mir Tests schreiben lassen. Der Kollege hiess [`php bin/console make:ftg`](https://github.com/benblub/ftg). Den hatte ich selber programmiert.

Ob du meine Bestellung sehen darfst, musste ich ihm sagen. Heute kann ich dazu auch einen KI-Agenten fragen. Gelegentlich vermisse ich die Zurückhaltung meines Generators.

## Wie oft kannst du ein T-Shirt deaktivieren?

Ich deaktiviere im Webshop das blaue T-Shirt in Grösse M. Meine Kollegin kommt vom Kaffee zurück und klickt ebenfalls auf «Deaktivieren». Wie oft soll der Shop `AvailabilityChanged` melden?

Für solche Geschäftsregeln entwickle ich meine eigene Sprache. Sie heisst Soul.

[Regel in Soul](https://github.com/benblub/nach-dem-prompt/blob/main/produkt.soul) · [Von Hand geschriebene PHP-Fassung](https://github.com/benblub/nach-dem-prompt/blob/main/verfuegbarkeit.php) · [Neun Tests](https://github.com/benblub/nach-dem-prompt/blob/main/test.php)

<details>
<summary>Selber ausprobieren und die Auflösung lesen</summary>

Du brauchst Git und PHP ab 8.2.

```sh
git clone https://github.com/benblub/nach-dem-prompt.git
cd nach-dem-prompt
php beispiel.php tests/catalog-allowed.json --zweimal
php test.php
```

Im Beispiel schickt dasselbe Konto beide Aufträge ab. Der Shop nimmt beide an. Die Verfügbarkeit ändert sich nur beim ersten Klick. Deshalb gibt es **ein Ereignis**.

Und wenn die Kollegin während der Kaffeepause ihre Berechtigung verloren hat? [Probier es mit einer anderen Rolle aus.](https://github.com/benblub/nach-dem-prompt#die-kollegin-kommt-vom-kaffee-zurück)

</details>

## Meine Bücher

<table>
  <tr>
    <td width="124" align="center"><a href="https://www.amazon.de/dp/B0HXTFDHXW"><img src="assets/nach-dem-prompt.jpg" width="96" alt="Buchcover von «Nach dem Prompt»"></a></td>
    <td><strong><a href="https://www.amazon.de/dp/B0HXTFDHXW">Nach dem Prompt</a></strong><br>
    <em>Was ich als Entwickler selbst verstehen muss, wenn KI-Agenten Code schreiben</em><br><br>
    Eine Zeit lang habe ich fast nur noch Code-Reviews gemacht. Mit dem Schreiben kamen wir bestens voran. Mit dem Lesen kam ich kaum noch hinterher.</td>
  </tr>
  <tr>
    <td width="124" align="center"><a href="https://www.amazon.de/dp/B0HC4PY6NZ"><img src="assets/pragmatisches-php.jpg" width="96" alt="Buchcover von «Pragmatisches PHP»"></a></td>
    <td><strong><a href="https://www.amazon.de/dp/B0HC4PY6NZ">Pragmatisches PHP</a></strong><br>
    <em>Symfony-Anwendungen entwickeln, testen und zuverlässig betreiben</em><br><br>
    Bei 99.99 Franken kostet der Versand neun Franken. Bei 100.01 ist er gratis. Beide Tests sind grün. Was zahlt die Kundin bei genau 100 Franken?</td>
  </tr>
</table>

**Lachen. Lernen. Leisten.**
