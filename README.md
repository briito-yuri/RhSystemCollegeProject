# HR & Payroll System — Esquadro Engenharia

**English** | [Português](README.pt.md) | [Deutsch](README.de.md) | [Français](README.fr.md)

A local Java web application built as an academic project for the Information Systems program (CESMAC). It implements an HR and payroll management system in pure Java (`com.sun.net.httpserver.HttpServer` + in-memory `TreeMap`) with a vanilla HTML, CSS, and JavaScript "Planta Técnica" front-end and zero external libraries.

## Preview

![Esquadro Engenharia HR system dashboard showing active employees and payslip calculation](docs/images/dashboard.png)
*Main HR dashboard with active employee table, payroll detail view (INSS, IRPF, FGTS), and live recalculation.*

![Engineering blueprint login screen with 3-attempt lockout counter](docs/images/login.png)
*Blueprint-styled login screen backed by the local Java HTTP server and 3-attempt lockout logic.*

## Why I built this

I built this project for my Information Systems degree at CESMAC to model a complete HR and payroll flow from end to end — employee registration with strict duplicate-ID prevention, Brazilian INSS, IRPF, and FGTS (8%) calculations, vacation pay with the constitutional 1/3 bonus, and a company-wide monthly closing report — without relying on frameworks that hide the HTTP routing, state storage, or tax rules.

## Features

- **Authentication (`SistemaRhLogin.java`):** Simple login backed by a 3-attempt lockout counter (`POST /api/login` and `/api/login/reset`) and browser session state in `localStorage`.
- **Employee management (`GestaoPessoal.java`):** Register, list, update job roles, adjust salaries with live net-pay preview, and remove records. Starts preloaded with 6 sample employees in memory.
- **Payroll & vacations (`FolhaPagamento.java`):** Monthly payslip calculating progressive INSS, IRPF (applied to salary minus INSS), and FGTS (8%), plus a vacation simulator (salary + 1/3) and company-wide closing summary (`RelatorioFolha`).
- **Embedded server & interface (`ServidorRH.java`, `web/`):** Native JDK HTTP server on port `8080` serving static files and JSON routes while printing timestamped audit logs to the terminal.

## Technical decisions

- **Native JDK `HttpServer` on port `8080` with zero dependencies:** `ServidorRH.java` uses `com.sun.net.httpserver.HttpServer` to serve both static assets from `web/` and JSON endpoints under `/api/`, using manual JSON field extraction and escaping so the project compiles with only `javac`.
- **In-memory `TreeMap<String, Funcionario>`:** `GestaoPessoal.java` stores employee records in a `TreeMap` keyed by ID, automatically keeping employees sorted by ID and rejecting duplicate IDs at insertion time.
- **Clear module separation:** Login verification (`SistemaRhLogin`), employee CRUD (`GestaoPessoal`), payroll formulas (`FolhaPagamento`), domain models (`Funcionario`, `RelatorioFolha`), and HTTP routing (`ServidorRH`) stay in dedicated classes instead of mixing rules into handlers.
- **Terminal audit logs and vanilla "Planta Técnica" UI:** Every login attempt, registration, role or salary change, and removal prints a `[HH:mm:ss] [CATEGORY]` entry to stdout, while the front-end (`web/index.html`, `web/estilo.css`, `web/app.js`) runs directly in the browser with no bundler or framework.

## API endpoints

| Method | Route | Description |
| :--- | :--- | :--- |
| `POST` | `/api/login` | Authenticates user credentials with a 3-attempt lockout (resettable via `POST /api/login/reset`) |
| `GET` / `POST` | `/api/funcionarios` | Lists all employees sorted by ID or registers a new employee (alias: `POST /api/cadastrar`) |
| `POST` | `/api/cargo` | Updates an employee's job role by ID |
| `POST` | `/api/salario` | Updates an employee's gross salary by ID |
| `POST` | `/api/remover` | Removes an employee record by ID |
| `GET` | `/api/contracheque` | Returns the full monthly payslip breakdown for `?id=...` |
| `GET` | `/api/ferias` | Calculates vacation pay (`salary + 1/3`) and deductions for `?id=...` |
| `GET` | `/api/previa` | Previews INSS, IRPF, FGTS, and net pay for `?salario=...` |
| `GET` | `/api/relatorio` | Generates the company-wide monthly payroll closing summary |

## How to run

Requires Java JDK 11 or newer.

### macOS / Linux

```bash
cd Esquadro_Engenharia_Planta_Tecnica_Completo
sh executar_mac_linux.sh
```

### Windows (manual compile and run)

```cmd
cd Esquadro_Engenharia_Planta_Tecnica_Completo
javac -encoding UTF-8 src/Objetos/*.java src/Resources/*.java src/Servidor/*.java src/MainWeb.java
java -Dfile.encoding=UTF-8 -cp src MainWeb
```

Then open `http://localhost:8080` in your browser and sign in with user `1` and password `1`.
