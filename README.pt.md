# Sistema de RH e Folha de Pagamento — Esquadro Engenharia

[English](README.md) | **Português** | [Deutsch](README.de.md) | [Français](README.fr.md)

Aplicação web local em Java desenvolvida como projeto acadêmico do curso de Sistemas de Informação (CESMAC). Implementa um sistema de gestão de RH e folha de pagamento em Java puro (`com.sun.net.httpserver.HttpServer` + `TreeMap` em memória) com interface "Planta Técnica" em HTML, CSS e JavaScript puros, sem nenhuma biblioteca externa.

## Prévia

![Painel principal do sistema de RH da Esquadro Engenharia com funcionários ativos e contracheque](docs/images/dashboard.png)
*Painel principal de RH com tabela de funcionários ativos, detalhamento do contracheque (INSS, IRPF, FGTS) e cálculo em tempo real.*

![Tela de login estilo planta de engenharia com contador de bloqueio em 3 tentativas](docs/images/login.png)
*Tela de login no estilo planta técnica atendida pelo servidor HTTP Java local com bloqueio após 3 tentativas.*

## Por que eu fiz este projeto

Eu desenvolvi este projeto na graduação em Sistemas de Informação no CESMAC para modelar de ponta a ponta o fluxo real de RH e folha de pagamento — cadastro sem ID duplicado, cálculo de INSS, IRPF e FGTS (8%), simulador de férias com adicional constitucional de 1/3 e fechamento mensal consolidado da empresa — sem depender de frameworks prontos que escondem o roteamento HTTP, o controle de estado ou a lógica dos cálculos.

## Funcionalidades

- **Autenticação (`SistemaRhLogin.java`):** Login simples com bloqueio após 3 tentativas inválidas (`POST /api/login` e `/api/login/reset`) e estado de sessão no navegador via `localStorage`.
- **Gestão de funcionários (`GestaoPessoal.java`):** Cadastrar, listar, atualizar cargo, reajustar salário com prévia de valor líquido em tempo real e remover registros. Inicia com 6 funcionários de exemplo carregados em memória.
- **Folha de pagamento e férias (`FolhaPagamento.java`):** Contracheque mensal com INSS progressivo, IRPF (sobre salário menos INSS) e FGTS (8%), além de simulador de férias (salário + 1/3) e relatório consolidado da empresa (`RelatorioFolha`).
- **Servidor embutido e interface (`ServidorRH.java`, `web/`):** Servidor HTTP nativo do JDK na porta `8080` servindo os arquivos estáticos e rotas JSON enquanto registra logs de auditoria com horário no terminal.

## Decisões técnicas

- **`HttpServer` nativo do JDK na porta `8080` sem dependências:** `ServidorRH.java` usa `com.sun.net.httpserver.HttpServer` para servir tanto os arquivos estáticos de `web/` quanto as rotas JSON em `/api/`, com leitura e escape de JSON feitos manualmente para compilar usando apenas `javac`.
- **`TreeMap<String, Funcionario>` em memória:** `GestaoPessoal.java` armazena os colaboradores em um `TreeMap` indexado pelo ID, mantendo os registros sempre ordenados por matrícula e recusando IDs duplicados já na inserção.
- **Separação clara de responsabilidades:** Validação de login (`SistemaRhLogin`), CRUD de pessoal (`GestaoPessoal`), fórmulas da folha (`FolhaPagamento`), modelos (`Funcionario`, `RelatorioFolha`) e roteamento HTTP (`ServidorRH`) ficam em classes separadas em vez de misturar regra de negócio nos handlers.
- **Logs no terminal e interface "Planta Técnica" em código vanilla:** Cada tentativa de login, cadastro, alteração de cargo ou salário e remoção grava uma linha `[HH:mm:ss] [CATEGORIA]` na saída padrão, enquanto o frontend (`web/index.html`, `web/estilo.css`, `web/app.js`) roda direto no navegador sem bundler ou framework.

## Endpoints da API

| Método | Rota | Descrição |
| :--- | :--- | :--- |
| `POST` | `/api/login` | Autentica usuário e senha com bloqueio em 3 tentativas (reiniciável via `POST /api/login/reset`) |
| `GET` / `POST` | `/api/funcionarios` | Lista todos os funcionários ordenados por ID ou cadastra um novo registro (alias: `POST /api/cadastrar`) |
| `POST` | `/api/cargo` | Atualiza o cargo de um funcionário pelo ID |
| `POST` | `/api/salario` | Atualiza o salário bruto de um funcionário pelo ID |
| `POST` | `/api/remover` | Remove o registro de um funcionário pelo ID |
| `GET` | `/api/contracheque` | Retorna o detalhamento completo do contracheque mensal para `?id=...` |
| `GET` | `/api/ferias` | Calcula férias (`salário + 1/3`) e descontos correspondentes para `?id=...` |
| `GET` | `/api/previa` | Simula INSS, IRPF, FGTS e salário líquido para `?salario=...` |
| `GET` | `/api/relatorio` | Gera o fechamento mensal consolidado da folha de pagamento da empresa |

## Como executar

Requer Java JDK 11 ou superior.

### macOS / Linux

```bash
cd Esquadro_Engenharia_Planta_Tecnica_Completo
sh executar_mac_linux.sh
```

### Windows (compilação e execução manual)

```cmd
cd Esquadro_Engenharia_Planta_Tecnica_Completo
javac -encoding UTF-8 src/Objetos/*.java src/Resources/*.java src/Servidor/*.java src/MainWeb.java
java -Dfile.encoding=UTF-8 -cp src MainWeb
```

Depois abra `http://localhost:8080` no navegador e entre com usuário `1` e senha `1`.
