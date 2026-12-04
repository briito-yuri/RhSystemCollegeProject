# Personal- und Gehaltsabrechnungssystem — Esquadro Engenharia

[English](README.md) | [Português](README.pt.md) | **Deutsch** | [Français](README.fr.md)

Eine lokale Java-Webanwendung, entstanden als Hochschulprojekt im Studiengang Informationssysteme (CESMAC). Sie implementiert eine Personal- und Gehaltsabrechnung in reinem Java (`com.sun.net.httpserver.HttpServer` + `TreeMap` im Arbeitsspeicher) mit einem „Planta Técnica“-Frontend in reinem HTML, CSS und JavaScript ohne externe Bibliotheken.

## Vorschau

![HR-Dashboard von Esquadro Engenharia mit aktiven Mitarbeitenden und Gehaltsabrechnung](docs/images/dashboard.png)
*HR-Hauptansicht mit Mitarbeiterliste, Gehaltsabrechnung (INSS, IRPF, FGTS) und sofortiger Neuberechnung.*

![Anmeldebildschirm im Blaupausen-Design mit Sperrzähler nach 3 Fehlversuchen](docs/images/login.png)
*Anmeldebildschirm im technischen Blaupausen-Stil über den lokalen Java-HTTP-Server mit Sperre nach 3 Versuchen.*

## Warum ich dieses Projekt gebaut habe

Ich habe dieses Projekt im Rahmen meines Studiums der Informationssysteme am CESMAC entwickelt, um einen vollständigen HR- und Abrechnungsprozess durchgängig abzubilden — Mitarbeiteranlage ohne doppelte IDs, Berechnung von brasilianischer INSS, IRPF und FGTS (8 %), Urlaubsgeld inklusive 1/3-Zuschlag sowie den monatlichen Gesamtabschluss des Unternehmens — ohne fertige Frameworks zu nutzen, die HTTP-Routing, Datenhaltung oder Berechnungslogik verbergen.

## Funktionen

- **Authentifizierung (`SistemaRhLogin.java`):** Einfacher Login mit Sperre nach 3 Fehlversuchen (`POST /api/login` und `/api/login/reset`) und Sitzungsstatus im Browser über `localStorage`.
- **Personalverwaltung (`GestaoPessoal.java`):** Mitarbeiter anlegen, auflisten, Position ändern, Gehalt mit Live-Nettovorschau anpassen und Datensätze entfernen. Startet mit 6 vorbelegten Beispielmitarbeitern im Speicher.
- **Gehaltsabrechnung & Urlaub (`FolhaPagamento.java`):** Monatlicher Gehaltszettel mit progressiver INSS, IRPF (auf Basis Gehalt minus INSS) und FGTS (8 %), Urlaubsrechner (Gehalt + 1/3) sowie unternehmensweiter Monatsbericht (`RelatorioFolha`).
- **Eingebetteter Server & Oberfläche (`ServidorRH.java`, `web/`):** Nativer JDK-HTTP-Server auf Port `8080`, der statische Dateien und JSON-Routen ausliefert und gleichzeitig Audit-Protokolle mit Zeitstempel im Terminal ausgibt.

## Technische Entscheidungen

- **Nativer JDK-`HttpServer` auf Port `8080` ohne Abhängigkeiten:** `ServidorRH.java` nutzt `com.sun.net.httpserver.HttpServer` sowohl für statische Dateien aus `web/` als auch für JSON-Endpunkte unter `/api/`, inklusive manueller JSON-Extraktion und -Maskierung, sodass das Projekt allein mit `javac` kompiliert.
- **`TreeMap<String, Funcionario>` im Speicher:** `GestaoPessoal.java` speichert Mitarbeiter in einer nach ID geordneten `TreeMap`, garantiert damit automatisch sortierte Listen und blockiert doppelte IDs bereits beim Einfügen.
- **Klare Trennung der Zuständigkeiten:** Login-Prüfung (`SistemaRhLogin`), Personal-CRUD (`GestaoPessoal`), Abrechnungsformeln (`FolhaPagamento`), Datenmodelle (`Funcionario`, `RelatorioFolha`) und HTTP-Routing (`ServidorRH`) bleiben sauber getrennt statt Geschäftslogik in Handler zu mischen.
- **Terminal-Protokollierung und Vanilla-Oberfläche „Planta Técnica“:** Jeder Login-Versuch, jede Anlage, Positions- oder Gehaltsänderung und Löschung schreibt eine `[HH:mm:ss] [KATEGORIE]`-Zeile nach stdout, während das Frontend (`web/index.html`, `web/estilo.css`, `web/app.js`) ohne Bundler oder Framework direkt im Browser läuft.

## API-Endpunkte

| Methode | Route | Beschreibung |
| :--- | :--- | :--- |
| `POST` | `/api/login` | Prüft Zugangsdaten mit 3-Versuche-Sperre (zurücksetzbar über `POST /api/login/reset`) |
| `GET` / `POST` | `/api/funcionarios` | Listet alle Mitarbeiter nach ID sortiert auf oder legt einen neuen an (Alias: `POST /api/cadastrar`) |
| `POST` | `/api/cargo` | Aktualisiert die Position eines Mitarbeiters anhand der ID |
| `POST` | `/api/salario` | Aktualisiert das Bruttogehalt eines Mitarbeiters anhand der ID |
| `POST` | `/api/remover` | Entfernt einen Mitarbeiterdatensatz anhand der ID |
| `GET` | `/api/contracheque` | Liefert die vollständige monatliche Abrechnung für `?id=...` |
| `GET` | `/api/ferias` | Berechnet Urlaubsgeld (`Gehalt + 1/3`) und Abzüge für `?id=...` |
| `GET` | `/api/previa` | Zeigt eine Vorschau von INSS, IRPF, FGTS und Nettogehalt für `?salario=...` |
| `GET` | `/api/relatorio` | Erstellt den konsolidierten monatlichen Gehaltsabschluss des Unternehmens |

## Ausführen

Erfordert Java JDK 11 oder neuer.

### macOS / Linux

```bash
cd Esquadro_Engenharia_Planta_Tecnica_Completo
sh executar_mac_linux.sh
```

### Windows (manuell kompilieren und starten)

```cmd
cd Esquadro_Engenharia_Planta_Tecnica_Completo
javac -encoding UTF-8 src/Objetos/*.java src/Resources/*.java src/Servidor/*.java src/MainWeb.java
java -Dfile.encoding=UTF-8 -cp src MainWeb
```

Öffne anschließend `http://localhost:8080` im Browser und melde dich mit Benutzer `1` und Passwort `1` an.
