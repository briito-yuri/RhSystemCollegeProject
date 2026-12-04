# HR & Payroll System — Esquadro Engenharia

Academic project built for the Information Systems program (CESMAC). It implements an HR and payroll management system in pure Java (`HttpServer` + in-memory `TreeMap`) with an HTML, CSS, and vanilla JavaScript front-end, using zero external libraries.

## What it does

- **Login (`SistemaRhLogin.java`):** simple authentication with a 3-attempt lock and session state in `localStorage`.
- **Employees (`GestaoPessoal.java`):** register, list, update role, adjust salary with net-pay preview, and remove records.
- **Payroll (`FolhaPagamento.java`):** monthly payslip with INSS, IRPF, and FGTS (8%), vacation simulator (salary + 1/3), and company-wide closing summary.
- **Server (`ServidorRH.java`):** native JDK `HttpServer` on port `8080` serving static files and JSON routes (`/api/login`, `/api/funcionarios`, `/api/cargo`, `/api/salario`, `/api/remover`, `/api/contracheque`, `/api/ferias`, `/api/previa`, `/api/relatorio`) with terminal logs.

## Running locally

Requires Java JDK 11 or newer.

macOS / Linux:

```bash
cd Esquadro_Engenharia_Planta_Tecnica_Completo
sh executar_mac_linux.sh
```

Windows:

```cmd
cd Esquadro_Engenharia_Planta_Tecnica_Completo
executar_windows.bat
```

Then open `http://localhost:8080` and sign in with user `1` and password `1`.
