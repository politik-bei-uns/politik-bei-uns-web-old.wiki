Für die Installation gibt es mit der install.sh ein Installer Script. Dieses installiert auf einem frischen Ubuntu 14.04 sowohl Scraper als auch Weboberfläche. Die Konfiguration beider Projekte liegt in der MongoDB.

Um den Installer zu nutzen, brauchen wir einen Systemnutzer namens ris. Diesen legen wir an mittels:
````bash
adduser ris
````

Anschließend holen wir uns Rootrechte, downloaden wir den Installer, machen diesen ausführbar und führen ihn aus:
````bash
sudo -i
wget https://raw.githubusercontent.com/okfde/ris-web/master/install.sh
chmod 755 install.sh
./install.sh
````

Der Installer downloaded nun zahlreiche Pakete, erstellt Virtual Enviroments etc. Zwischendurch fragt er für Java 8 nach, dort muss eine Lizenz bestätigt werden.

Nach Ausführung (Achtung, das dauert ein wenig) Können wir die Konfiguration anpassen. Die meisten Werte stimmen bereits, aber drei Werte müssen angepasst werden:
````bash
sudo -i -u ris
cd /srv/www/ris-web/
nano config.py
````

Angebpasst werden müssen BASIC_AUTH_USERNAME, BASIC_AUTH_PASSWORD und SECRET_KEY. In Secret Key sollten ca. 32 zufällige Zahlen, Buchstaben und Sonderzeichen.

Anschließend können wir das Virtual Enviroment aktivieren und den Entwicklungsserver starten:
````bash
source venv/bin/activate
python runserver.py
````

Unter http://ubunturechner:23000/admin/config können wir nun den eben gesetzten Nutzernamen und das Passwort eingeben und erhalten Zugriff auf die Konfiguration. Dort müssen vor allem die Werte "api_url" und "base_url" auf die Serveradresse angepasst werden (beim Entwicklungsserver sinnigerweise ubunturechner:23000).

Unter https://ubunturechner:23000/admin/bodies kann man nun Städte hinzufügen. Eine Vorlage einer Stadtkonfiguration [befindet sich hier](https://github.com/okfde/ris-web/blob/master/config/init.body.json). Anzupassen sind dort folgende Werte:
* "county" - der Landkreis, bei einer kreisfreien Stadt die Stadt selbst.
* "base_url" - die Original URL, also z.B. bei Bochum "https://session.bochum.de/bi/"
* "type" - der Typus. Im Moment funktionieren "sessionnet-asp" und "sessionnet-php"
* "name" - Name der Stadt
* "rgs" - Regionalschlüssel der Stadt, eine 10stellige Nummer. Findet man via Google, 059110000000 für Bochum

Mit diesen Informationen kann man bereits den Scraper starten. Für die Weboberfläche benötigen wir noch die Definition der Regionen. Dies geht unter https://ubunturechner:23000/admin/regions.

Als erstes brauchen wir eine große Default Region, z.B. Deutschland. Diese enthält dann alle IDs, welche unter https://ubunturechner:23000/admin/bodies zu finden sind. Hat man die Default Region erstellt, muss man die ID der Default Region in der Config unter http://ubunturechner:23000/admin/config in den Wert "region_default" eintragen.

Anschließend können (müssen aber nicht) weitere Regionen erstellt werden.

Die IDs der Bodies benötigt man nicht nur für die Regionen, sondern auch für den Scraper. Wir kopieren eine solche Body ID - z.B. 549ad6881ae6a038f9b5e1a1 - und wechseln auf den Scraper:
````bash
deactivate
cd ../ris-scraper
source venv/bin/activate`
````

Dort können wir dann gemäß der [Scraper-Anleitung](https://github.com/okfde/ris-scraper/wiki/Benutzung) z.B. den Januar 2014 scrapen:
````bash
python main.py --interactive DEBUG --bodyid 549ad6881ae6a038f9b5e1a1 --start 2014-01 --end 2014-01
````