# Admin-Infos fürs story.board

## Webhoster
Das story.board läuft bei Uberspace (https://uberspace.de) auf dem Server »perseus«. 

### SSH-Schlüssel hinterlegen
Der eigene SSH-Schlüssel kann über die Uberspace-Verwaltungsoberfläche unter dem Menüpunkt »Zugänge« hinterlegt werden.

### Wiki
Das Uberspace-Wiki (https://wiki.uberspace.de) ist sehr ausführlich. Ansonsten hilft der Support teilweise auch sehr schnell (hallo@uberspace.de). Am besten einfach Fragestellungen auf deutsch Google (»Uberspace Meine Frage« oder »site:wiki.uberspace.de Meine Frage«).

### Twitter
Sollte es einmal Probleme mit dem Server geben, kommuniziert Uberspace das meistens sehr schnell auf Twitter ([@uberspace](https://twitter.com/uberspace)). Auf den Server »perseus« achten.

## Deployment
Für das Deployment des story.boards wird Capistrano (https://capistranorb.com) verwendet.

Als Build Server wird Travis CI (https://travis-ci.org) verwendet. Travis ist so konfiguriert, dass die master-Branch nach einem erfolgreich Build auf die Produktionsumgebung deployt wird.

### Manuelles Deployment
Sollte aus irgendeinem Grund mal kein automatisches Deployment ausgelöst werden, kann das Deployment auch manuell gestartet werden.

Vorher zur Sicherheit einen Dump der aktuellen Produktionsdatenbank herunterladen:

    bundle exec cap production db:pull

Sicherstellen, dass lokal auch die master-Branch ausgecheckt ist, damit auch wirklich der erwartete Zustand deployt wird:

    git status

Zur Sicherheit vorher noch mal die Tests ausführen, entweder durch manuelles Neustarten des Builds im Travis-Webinterface oder durch einen Empty Commit:

    git commit --allow-empty
    git push origin master

Anschließend das Deployment mit dem folgenden Capistrano-Befehl starten. Es wird immer die master-Branch von GitHub deployt.

    bundle exec cap production deploy