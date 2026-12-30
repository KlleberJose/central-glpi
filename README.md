# Central GLPI

**Automação supervisionada de chamados, com varredura por técnico, modelos reutilizáveis, atendimento individual e em massa, distribuição de modelos e diagnóstico local.**

![Versão](https://img.shields.io/badge/vers%C3%A3o-3.5.0-195980)
![Plataforma](https://img.shields.io/badge/plataforma-Windows%2010%20%7C%2011-0078D4)
![Node.js](https://img.shields.io/badge/Node.js-20%2B-339933)
![Playwright](https://img.shields.io/badge/Playwright-automação-45ba4b)

Projeto desenvolvido por **Klleber Jose**. A Central GLPI é uma ferramenta local independente que atua sobre a interface web do GLPI, por meio do Google Chrome e do Playwright. Foi criada para reduzir tarefas repetitivas do suporte técnico, preservando a revisão humana e a validação do responsável por cada chamado.

> **Edição pública (Community):** baseada na versão 3.5, com endereço de servidor configurável e exemplos exclusivamente fictícios. Não contém credenciais, cookies, perfis de navegador, chamados reais, mapeamentos corporativos ou logs de produção. Não é um produto oficial do GLPI.

## Sumário

- [Visão geral](#visão-geral)
- [Módulos](#módulos)
- [Instalação e configuração](#instalação-e-configuração)
- [Como usar](#como-usar)
- [Exemplo de atendimento](#exemplo-de-atendimento)
- [Distribuição de modelos](#distribuição-de-modelos)
- [Arquitetura e funcionamento interno](#arquitetura-e-funcionamento-interno)
- [Segurança, limites e privacidade](#segurança-limites-e-privacidade)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Testes e desenvolvimento](#testes-e-desenvolvimento)
- [Gerar o instalador](#gerar-o-instalador)
- [Diagnóstico de problemas](#diagnóstico-de-problemas)

## Visão geral

A Central organiza o atendimento em três momentos: consultar, preparar e confirmar. O técnico inicia a sessão, atualiza a consulta, seleciona os chamados e decide qual ação aplicar. A automação navega pelas telas do GLPI, verifica os dados antes de gravar e confere o resultado persistido. Ela não substitui o trabalho técnico: o chamado só deve ser encerrado quando o atendimento tiver sido realmente realizado.

| Problema operacional | Solução proposta |
|---|---|
| Consultar repetidamente os mesmos chamados | Varredura filtrada por responsável, situação e título |
| Reescrever títulos e descrições a cada atendimento | Catálogo de modelos de preenchimento |
| Aplicar a mesma resolução em vários chamados | Fechamento em massa supervisionado |
| Combinar modelos diferentes | Distribuição com prévia e troca manual |
| Divergências de categorias e campos no GLPI | Mapeamento estrutural e consulta de categoria em tempo real |
| Incerteza após salvar | Verificação persistida e gestão de pendências |
| Dificuldade de suporte e excesso de arquivos | Diagnóstico técnico, exportação ZIP e compactação do histórico |

A versão 3.5 reorganiza a navegação em módulos separados. O motor principal permanece compartilhado para evitar duplicação e divergência de regras de segurança entre os modos.

## Módulos

| Área | Funcionalidades |
|---|---|
| **Acesso ao GLPI** | Janela do Chrome dedicada, login pelo próprio GLPI, sessão persistente ou temporária |
| **Meus chamados** | Atualizar, pesquisar por ID/loja/título, selecionar todos ou resultados visíveis |
| **Individual** | Exatamente um chamado; formulário próprio, prévia, simulação e execução confirmada |
| **Em massa** | Dois ou mais chamados; formulário e rascunho independentes do individual |
| **Distribuição** | Escolha dos modelos, escolha de chamados, sorteio equilibrado/livre, prévia, ajustes, simulação e execução |
| **Meus modelos** | Cadastro, edição, duplicação e exclusão; armazenamento por técnico |
| **Mapeamento** | Consulta de categorias por tipo e mapeador estrutural em janela própria |
| **Resultados** | Progresso, histórico, confirmações e falhas do processamento |
| **Pendências** | Revisão sem gravação e retomada de categoria/tipo/status quando confirmada como segura |
| **Diagnóstico e logs** | Etapas técnicas, erros, ZIP em Downloads e opção de atualização automática de ZIP na Área de Trabalho |
| **Armazenamento** | Análise e compactação reversível dos registros históricos, preservando dados ativos |

## Instalação e configuração

### Opção A — Windows, pelo instalador

Consulte [Instalação no Windows](docs/INSTALACAO-WINDOWS.md). O código-fonte do instalador encontra-se em `installer/`. Os pacotes são produzidos por [GitHub Actions](.github/workflows/ci.yml) ou pelo processo de build descrito abaixo; não são executáveis de terceiros incluídos no Git.

Após instalar, configure o arquivo `config.local.json` na pasta do aplicativo copiando `config.example.json`. O instalador Community não modifica a instalação corporativa anterior; dados, atalhos e log de setup usam nomes próprios.

### Opção B — Rodar diretamente pelo código-fonte

Pré-requisitos: Git, Node.js 20+, npm e Google Chrome instalado. Recomenda-se uma versão LTS do Node em suporte.

```powershell
git clone https://github.com/KlleberJose/central-glpi.git
Set-Location central-glpi
npm install --ignore-scripts --no-audit --no-fund
Copy-Item app\config.example.json app\config.local.json
notepad app\config.local.json
```

O arquivo de exemplo:

```json
{
  "glpiUrl": "https://glpi.example.invalid/"
}
```

Substitua pelo endereço raiz autorizado do seu GLPI. O domínio `.invalid` é reservado para exemplos. A conexão com esse valor é recusada. Não inclua senha, token, parâmetros, fragmentos ou subcaminhos na URL.

Alternativamente, pode-se definir a variável de ambiente **GLPI_URL** (ela tem precedência sobre o arquivo). Se o Google Chrome estiver em local diferente do padrão, defina **GLPI_CHROME_PATH** com o caminho do executável.

```powershell
npm start
```

Abra [http://127.0.0.1:8765/](http://127.0.0.1:8765/) no navegador. No Windows, o servidor tenta abrir o painel automaticamente. Mantenha o processo Node em execução. O painel escuta somente na interface loopback; não precisa de hospedagem pública.

**Importante:** a edição pública está vinculada a uma única origem GLPI por instalação para não misturar registros que tenham IDs iguais em servidores diferentes. Para trabalhar em outro GLPI, faça uma instalação/clone separado. O endereço precisa ser a raiz da aplicação: instalações em subdiretórios, traduções distintas e versões com estrutura incompatível podem exigir adaptação dos seletores e homologação.

## Como usar

### 1. Acesso e varredura

- Abra **Acesso ao GLPI** e clique em Acessar GLPI.
- Autentique-se diretamente na janela oficial do GLPI com sua conta.
- Confirme o acesso e carregue os chamados.
- A Central identifica o usuário atual pelas preferências autenticadas e confirma a atribuição exclusiva.
- A tela **Meus chamados** apresenta os registros elegíveis. Use filtros e seleção por ID, título ou identificação da unidade.

A varredura não modifica chamados. Na implementação de referência são aplicados os campos de busca observados no GLPI: status em atendimento atribuído, ID do técnico corrente e título contendo "Solicitacao recebida". A ordenação é por ID, com duas passagens coerentes antes da seleção. Esses parâmetros são específicos do layout/consulta observados; não se presume que funcionem em qualquer instalação GLPI.

### 2. Cadastre modelos

Na tela **Meus modelos**, clique em Novo modelo. Preencha:

- Nome do modelo para organização.
- Assunto sem o sufixo da loja/unidade.
- Texto a acrescentar à descrição original.
- Tipo: manter atual, Incidente ou Requisição.
- Caminho completo da categoria, observado no GLPI.
- Status de destino: Fechado ou Solucionado, conforme o processo autorizado.

Use um modelo como ponto de partida e ajuste o texto ao atendimento efetivamente realizado. Os modelos são persistidos localmente e segregados por identidade confirmada. Exemplos em [examples/modelos-exemplo.json](examples/modelos-exemplo.json).

### 3. Atendimento individual

1. Selecione exatamente um chamado.
2. Abra **Individual** e carregue um modelo ou preencha os campos.
3. Revise o novo título, o texto adicional, a categoria, o tipo e o status.
4. Simule. Esse processo consulta e valida, mas não salva alterações.
5. Confirme somente se os dados representarem o atendimento real.
6. Execute e confira em **Resultados** e, se necessário, na tela do GLPI.

### 4. Fechamento em massa

1. Selecione dois ou mais chamados elegíveis.
2. Abra **Em massa** e prepare o atendimento comum a todos.
3. Revise a seleção e o modelo; confirme a quantidade.
4. A execução valida o primeiro chamado da combinação tipo/categoria/status e verifica a escrita antes de seguir.
5. Acompanhe o progresso. Falhas isoladas podem ser reservadas para revisão. Falhas de sessão ou escopo, e limites de falhas consecutivas, interrompem a execução.

O rascunho de **Individual** não se mistura com **Em massa**. A cópia entre os modos é uma ação explícita, com confirmação.

## Exemplo de atendimento

Os valores abaixo são fictícios. Um chamado recebido:

| Campo | Antes | Depois (exemplo) |
|---|---|---|
| ID | 91001 | 91001 |
| Título | Solicitacao recebida - LOJA 01 | Navegador - LOJA 01 |
| Descrição | Solicitação fictícia de suporte | Descrição original + complemento informado pelo técnico |
| Tipo | Requisição | Incidente, se adequado |
| Categoria | Não definida | Assistência > Sistemas > Aplicativo |
| Status | Em atendimento (atribuído) | Solucionado |

A descrição original é preservada. O complemento deve descrever o procedimento realmente executado, por exemplo: “Cache do navegador limpo e acesso validado”, **somente se isso realmente ocorreu**. A categoria exemplificativa pode não existir no seu GLPI; escolha uma categoria válida por meio da consulta/mapeamento.

## Distribuição de modelos

A função de distribuição atende cenários em que um mesmo lote contém atendimentos diferentes.

```mermaid
flowchart TD
    A[Escolher modelos] --> B[Selecionar chamados próprios]
    B --> C{Modo de distribuição}
    C -->|Equilibrado| D[Distribuição com quantidades próximas]
    C -->|Livre| E[Sorteio independente]
    D --> F[Prévia por chamado]
    E --> F
    F --> G[Revisar e ajustar manualmente]
    G --> H[Simular sem gravar]
    H --> I{Atendimento confirmado?}
    I -->|Não| G
    I -->|Sim| J[Executar sequencialmente]
    J --> K[Conferir resultado e pendências]
```

Exemplo equilibrado: seis chamados, dois modelos selecionados, três atribuições para cada modelo. O modo livre pode produzir quantidades diferentes. Sempre confira cada atribuição; **a aleatoriedade não determina o que foi realizado no atendimento**.

Experimente sem acessar o GLPI:

```bash
npm run demo
npm run demo -- livre
```

A demonstração usa os módulos reais de geração e validação de prévia, porém com seis chamados fictícios em memória. Nenhuma conexão externa, credencial, escrita no GLPI ou instalação adicional é necessária.

## Arquitetura e funcionamento interno

### Stack

- **Node.js**: servidor local, módulos CommonJS e regras de automação.
- **Playwright + Google Chrome**: interação com a interface e formulários do GLPI.
- **HTML, CSS e JavaScript**: painel local, módulos independentes e pop-ups de seleção.
- **JSON/JSONL**: modelos, planos, mapeamento, resultados e logs.
- **PowerShell e launcher nativo opcional**: instalação/manutenção no Windows.
- **Node Test Runner**: testes de lógica, interface simulada, API local e armazenamento.

```mermaid
flowchart LR
    U[Técnico autenticado] --> P[Painel local]
    P --> S[Servidor Node.js<br/>127.0.0.1:8765]
    S --> V[Varredura]
    S --> D[Motor de atendimento]
    S --> M[Catálogo e distribuição]
    S --> L[Diagnóstico e armazenamento]
    V --> C[Playwright / Chrome dedicado]
    D --> C
    C --> G[GLPI autorizado]
    M --> D
    D --> R[Resultados e pendências]
    R --> P
    L --> A[Dados locais por técnico]
    S --> Q[Mapeador estrutural<br/>Somente leitura]
    Q --> G
    Q --> A
```

### Ciclo do motor de atualização

```mermaid
sequenceDiagram
    participant T as Técnico
    participant P as Central local
    participant G as GLPI
    T->>P: Autenticar e atualizar
    P->>G: Consultar perfil e registros próprios
    G-->>P: Listagem e atribuição
    P->>G: Segunda passagem de validação
    P-->>T: Chamados elegíveis
    T->>P: Preparar plano e simular
    P->>G: Ler detalhe, controles e categoria
    P-->>T: Prévia sem escrita
    T->>P: Confirmar execução
    P->>G: Revalidar responsável e dados
    P->>G: Alterar e salvar
    P->>G: Reabrir/conferir resultado persistido
    alt Gravação confirmada
        P-->>T: Confirmado
    else Resultado inconclusivo
        P-->>T: Pendência para conferência
    end
    P->>G: Atualizar consulta ao final
```

Cada módulo de interface possui seu próprio controlador. Os modos individual e em massa chamam a mesma sequência de validação e escrita via rotas dedicadas. A distribuição gera um plano revisável, valida sua revisão e usa o mesmo motor. Isso evita múltiplas implementações independentes de salvamento.

### Mapeamento estrutural

O mapeador tenta identificar listagem, detalhes, atores, menus, editor de título/descrição, formulários novos, categorias, subcategorias, prioridades, urgências, impacto, origens, status e tipos de solução. A coleta é limitada às estruturas observadas, com descoberta e paginação de listas dinâmicas; não promete cobertura de todos os módulos, entidades ou perfis.

Ele não envia formulários de gravação de chamados. Consultas AJAX necessárias à leitura são controladas. A execução pode depender de exemplos de chamados acessíveis e permissões do perfil. O relatório indica evidência e limitações; um catálogo pessoal só é aproveitado quando validado e completo conforme os critérios do aplicativo. Sem catálogo pessoal, informe o caminho completo ou faça a consulta da categoria no GLPI.

O catálogo embutido na edição pública é **fictício, destinado aos testes** e vinculado a uma origem `.invalid`. Não será usado como catálogo operacional de um servidor real.

### Persistência e logs

| Dados | Local (relativo à instalação) |
|---|---|
| Configuração privada | `config.local.json` |
| Dados antes da identificação | `acesso/` |
| Modelos e resultados do técnico | `perfis/tecnico-<ID>/` |
| Mapeamentos do perfil | `perfis/tecnico-<ID>/mapeamento/` |
| Registros estruturais não vinculados | `GLPI-Mapeador/resultados/` |
| Cópias, histórico e manutenção | Diretórios de backup/arquivamento geridos pelo sistema |

A sessão Chrome persistente do Windows usa um diretório dedicado da edição pública, separado dos perfis pessoais do navegador. O modo temporário usa um contexto descartável. Logs de instalação são mantidos sob `%LOCALAPPDATA%\CentralGLPICommunity\SetupGLPI\logs`.

A exportação de diagnóstico reúne registros relevantes em ZIP para análise. Mesmo com minimização de valores sensíveis, **revise cuidadosamente os arquivos antes de compartilhar**: rótulos, capturas ou evidências podem revelar dados internos. Não há envio automático a este repositório.

A manutenção verifica os ZIPs históricos antes de remover os arquivos originais da pasta ativa; os registros arquivados são recuperáveis. Ela preserva os dados operacionais e evita compactar durante operações incompatíveis.

## Segurança, limites e privacidade

- Execute apenas com a sua conta e autorização da organização responsável pelo GLPI.
- O login é realizado na interface do GLPI. O projeto não solicita que credenciais sejam adicionadas aos modelos, configuração ou Git.
- O servidor local usa token por instância e validação de requisições. A porta não deve ser exposta a outras máquinas.
- Confirmação de atribuição, ID do técnico, origem, status, título e controles inequívocos antes da escrita.
- A simulação não grava chamados; a confirmação real exige revisão do operador.
- Após timeout ou falha inconclusiva, confira o chamado antes de repetir. O sistema não deve tratar uma resposta HTTP bem-sucedida como prova de fechamento.
- Limites, traduções, plugins, perfis, estados personalizados e versões do GLPI podem exigir adaptação em ambiente de homologação.
- Use HTTPS, acesso confiável e políticas aprovadas pela organização. Não contorne permissões nem proteções do GLPI.
- O projeto é local, não é um serviço SaaS nem uma API pública. Não é afiliado ao projeto GLPI.
- A edição pública não contém dados corporativos. `.gitignore` protege diretórios de execução, mas não substitui revisão manual antes do commit.

Veja [SECURITY.md](SECURITY.md) e [Arquitetura técnica](docs/ARQUITETURA.md).

## Estrutura do repositório

```text
central-glpi/
├── README.md
├── package.json
├── app/
│   ├── config.example.json
│   ├── Iniciar-GLPI.ps1
│   ├── Testar-Central.cjs
│   ├── Validar-Navegador.cjs
│   ├── central-glpi/
│   │   ├── central-glpi.cjs        # Servidor e coordenação
│   │   ├── motor-varredura.cjs     # Consulta e paginação
│   │   ├── motor-detalhe.cjs       # Validações de detalhe/plano
│   │   ├── distribuicao.cjs        # Prévia e distribuição
│   │   ├── configuracao.cjs        # URL local e isolamento
│   │   ├── identidade-glpi.cjs     # Identidade autenticada
│   │   ├── catalogo-modelos.cjs    # Modelos persistentes
│   │   ├── catalogo-operacional.cjs
│   │   ├── rotas-modulos.cjs
│   │   ├── diagnosticos.cjs
│   │   ├── manutencao.cjs
│   │   ├── interface/             # Controladores por tela
│   │   └── testes/
│   └── GLPI-Mapeador/             # Coletor e testes de leitura
├── docs/
├── examples/                      # Dados fictícios e demonstração
├── installer/                     # Fontes do instalador Windows
├── scripts/build-package.py
└── .github/workflows/ci.yml         # Testes e geração do pacote
```

## Testes e desenvolvimento

```bash
npm install --ignore-scripts --no-audit --no-fund
npm test
npm run demo
```

A bateria principal força uma origem fictícia para não usar a configuração de produção. Ela cobre identidade e escopo, validação de planos, categoria, recuperação, seleção, distribuição, persistência de modelos, rotas locais, separação de telas, armazenamento e mapeamento estrutural. A edição pública acrescenta testes de configuração sem credenciais e isolamento de origem.

**Validação local desta edição:** 197 testes aprovados no Node.js 24. Os testes com Chrome real/Windows e o acesso ao seu GLPI não fazem parte desse resultado. A CI está configurada para executar testes simulados em Ubuntu e Windows com Node 22 e 24; os resultados remotos só estarão disponíveis depois de publicados e executados.

Com Chrome instalado, execute adicionalmente:

```bash
npm run validate:browser
npm run test:browser
```

São testes locais com páginas e dados simulados. A validação do navegador real também integra a instalação no Windows. A homologação com o GLPI autorizado deve começar por um único chamado apropriado; não execute lotes reais apenas para testar.

## Gerar o instalador

Requer Python 3.10+ (biblioteca padrão).

```bash
python scripts/build-package.py
```

Cria `dist/Central-GLPI-3.5.0-Community-Windows.zip`, com PowerShell incorporando apenas os arquivos fonte necessários. Para gerar também o launcher EXE em Linux, adicione `--exe` (GCC, GNU assembler e linker com suporte PE x64):

```bash
python scripts/build-package.py --exe
```

A saída contém checksums SHA-256. Os binários não são assinados digitalmente. A CI gera os artefatos; não exige dados de acesso ao GLPI. O código do launcher é verificável no diretório `installer/`.

## Diagnóstico de problemas

| Sintoma | O que verificar |
|---|---|
| Central não abre | Node, porta local 8765 e mensagem do terminal |
| Endereço inválido | `config.local.json`/GLPI_URL; informar URL raiz autorizada |
| Sessão não confirmada | Login na janela dedicada e identidade nas preferências |
| Nenhum chamado retornado | Status, filtro de atribuição, título e perfil |
| Categoria não localizada | Caminho exato, tipo e opções da instalação |
| Botão Salvar não confirmado | Permissões, formulário, layout e evidências locais; não repetir às cegas |
| Fechamento inconclusivo | Tela Pendências e confirmação manual no GLPI |
| Erro de navegador | Chrome instalado, `GLPI_CHROME_PATH`, Playwright e teste local |
| Excesso de registros locais | Armazenamento: analisar e compactar histórico |

Ao abrir uma issue, forneça apenas uma descrição técnica sanitizada, passos para reproduzir e mensagem de erro sem dados de produção. Não anexe ZIPs de diagnóstico brutos, cookies, senhas ou prints de chamados.

## Sobre a edição pública

A edição pública deriva do trabalho de desenvolvimento da V3.5, mas substitui os dados e nomes específicos de qualquer instalação por exemplos, adiciona configuração local e separa o armazenamento da instalação anterior. O motor compartilhado e os controles de segurança continuam sendo a base.

O código é disponibilizado para consulta no repositório. Não foi escolhida uma licença de redistribuição neste pacote; antes de reutilizar ou redistribuir, verifique autorização e direitos dos titulares. GLPI, Playwright, Chrome e demais marcas e dependências pertencem a seus respectivos titulares.

**Autor:** Klleber Jose — [@KlleberJose](https://github.com/KlleberJose)
