# Système RH et Paie — Esquadro Engenharia

[English](README.md) | [Português](README.pt.md) | [Deutsch](README.de.md) | **Français**

Application web locale en Java réalisée comme projet universitaire dans le cadre du cursus Systèmes d'Information (CESMAC). Elle met en œuvre un système de gestion RH et de paie en Java pur (`com.sun.net.httpserver.HttpServer` + `TreeMap` en mémoire) avec une interface « Planta Técnica » en HTML, CSS et JavaScript natifs, sans aucune bibliothèque externe.

## Aperçu

![Tableau de bord RH d'Esquadro Engenharia affichant les employés actifs et la fiche de paie](docs/images/dashboard.png)
*Tableau de bord RH principal avec liste des employés actifs, détail de paie (INSS, IRPF, FGTS) et recalcul instantané.*

![Écran de connexion style plan technique avec compteur de verrouillage à 3 essais](docs/images/login.png)
*Écran de connexion de style plan technique servi par le serveur HTTP Java local avec verrouillage après 3 essais.*

## Pourquoi j'ai construit ce projet

J'ai développé ce projet durant mon cursus en Systèmes d'Information au CESMAC afin de modéliser de bout en bout un vrai flux RH et paie — inscription sans doublon d'identifiant, calcul des cotisations brésiliennes INSS, IRPF et FGTS (8 %), simulateur de congés payés avec prime constitutionnelle de 1/3 et clôture mensuelle consolidée de l'entreprise — sans m'appuyer sur des frameworks qui masquent le routage HTTP, le stockage d'état ou la logique de calcul.

## Fonctionnalités

- **Authentification (`SistemaRhLogin.java`) :** Connexion simple avec verrouillage après 3 tentatives échouées (`POST /api/login` et `/api/login/reset`) et conservation de session côté navigateur via `localStorage`.
- **Gestion du personnel (`GestaoPessoal.java`) :** Inscrire, lister, modifier le poste, ajuster le salaire avec aperçu en direct du net à payer et supprimer des fiches. Démarre avec 6 employés d'exemple préchargés en mémoire.
- **Paie et congés (`FolhaPagamento.java`) :** Bulletin mensuel calculant l'INSS progressif, l'IRPF (sur le salaire diminué de l'INSS) et le FGTS (8 %), simulateur de congés (salaire + 1/3) et rapport mensuel consolidé de l'entreprise (`RelatorioFolha`).
- **Serveur embarqué et interface (`ServidorRH.java`, `web/`) :** Serveur HTTP natif du JDK sur le port `8080` servant les fichiers statiques et les routes JSON tout en affichant des journaux d'audit horodatés dans le terminal.

## Décisions techniques

- **`HttpServer` natif du JDK sur le port `8080` sans dépendances :** `ServidorRH.java` utilise `com.sun.net.httpserver.HttpServer` pour servir les fichiers statiques de `web/` et les points de terminaison JSON sous `/api/`, avec extraction et échappement JSON écrits manuellement afin de compiler uniquement avec `javac`.
- **`TreeMap<String, Funcionario>` en mémoire :** `GestaoPessoal.java` stocke les employés dans un `TreeMap` indexé par identifiant, garantissant automatiquement le tri croissant par ID et le refus des doublons dès l'insertion.
- **Séparation nette des responsabilités :** Authentification (`SistemaRhLogin`), CRUD du personnel (`GestaoPessoal`), règles de paie (`FolhaPagamento`), modèles (`Funcionario`, `RelatorioFolha`) et routage HTTP (`ServidorRH`) restent isolés dans leurs propres classes au lieu de mélanger la logique métier aux handlers.
- **Logs terminal et interface « Planta Técnica » native :** Chaque tentative de connexion, création, modification de poste ou de salaire et suppression écrit une ligne `[HH:mm:ss] [CATÉGORIE]` sur la sortie standard, tandis que le frontend (`web/index.html`, `web/estilo.css`, `web/app.js`) s'exécute directement dans le navigateur sans bundler ni framework.

## Points de terminaison de l'API

| Méthode | Route | Description |
| :--- | :--- | :--- |
| `POST` | `/api/login` | Authentifie l'utilisateur avec verrouillage après 3 tentatives (réinitialisable via `POST /api/login/reset`) |
| `GET` / `POST` | `/api/funcionarios` | Liste tous les employés triés par ID ou enregistre un nouvel employé (alias : `POST /api/cadastrar`) |
| `POST` | `/api/cargo` | Met à jour le poste d'un employé par ID |
| `POST` | `/api/salario` | Met à jour le salaire brut d'un employé par ID |
| `POST` | `/api/remover` | Supprime la fiche d'un employé par ID |
| `GET` | `/api/contracheque` | Retourne le détail complet du bulletin mensuel pour `?id=...` |
| `GET` | `/api/ferias` | Calcule les congés (`salaire + 1/3`) et les retenues associées pour `?id=...` |
| `GET` | `/api/previa` | Simule l'INSS, l'IRPF, le FGTS et le salaire net pour `?salario=...` |
| `GET` | `/api/relatorio` | Génère le récapitulatif mensuel consolidé de la paie de l'entreprise |

## Comment exécuter

Nécessite Java JDK 11 ou supérieur.

### macOS / Linux

```bash
cd Esquadro_Engenharia_Planta_Tecnica_Completo
sh executar_mac_linux.sh
```

### Windows (compilation et exécution manuelles)

```cmd
cd Esquadro_Engenharia_Planta_Tecnica_Completo
javac -encoding UTF-8 src/Objetos/*.java src/Resources/*.java src/Servidor/*.java src/MainWeb.java
java -Dfile.encoding=UTF-8 -cp src MainWeb
```

Ouvrez ensuite `http://localhost:8080` dans votre navigateur et connectez-vous avec l'utilisateur `1` et le mot de passe `1`.
