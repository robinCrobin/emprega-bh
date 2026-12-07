# EmpregaBH

O EmpregaBH consulta o histórico trimestral de vagas ofertadas em Belo Horizonte por ocupação e exibe a estimativa do próximo trimestre quando há histórico e previsão disponíveis. O pipeline coleta dados públicos da PBH via CKAN, o modelo gera estimativas, o PostgreSQL armazena os resultados e a interface React consulta a API FastAPI. A estimativa não garante vagas ou contratação.

Situação da validação e pendências conhecidas: [docs/VALIDACAO.md](docs/VALIDACAO.md).

## Executar com dados da PBH

Use Python 3.12, Node 24 e um PostgreSQL local. Os comandos abaixo são para Bash e partem da raiz do repositório. No PowerShell, use `.venv\Scripts\python.exe` e defina variáveis com `$env:NOME = 'valor'`.

```bash
python -m venv .venv
.venv/bin/python -m pip install --require-hashes -r backend/requirements-dev.txt -r modelagem/requirements.txt
.venv/bin/python scripts/setup_env.py
docker compose up -d db --wait
export PYTHONPATH=backend
.venv/bin/python -m app.banco.cli migrar
.venv/bin/python pipeline/ckan_vagas.py
.venv/bin/python -m app.banco.cli carregar
.venv/bin/python -m modelagem.treinar
.venv/bin/python -m modelagem.banco
```

Se já houver PostgreSQL local, ajuste `POSTGRES_*` e `DB_PORT` no `.env` e pule o comando Docker. Use um banco dedicado, com as credenciais locais fora do Git. A coleta requer acesso ao CKAN e grava `data/processed/vagas_por_ocupacao_trimestre.csv` e `reports/local/vagas_ckan_manifest.json`. Para reproduzir a entrega com arquivos aprovados pelo grupo, mantenha juntos o CSV agregado e o manifesto da coleta correspondente, nas pastas documentadas pelo pipeline. Confira também a data de referência e as opções usadas no treino antes de comparar métricas. `modelagem.banco` só grava previsões de ocupações já carregadas, então rode `carregar` antes dele.

Limitações conhecidas nesta versão, detalhadas em [Validação](docs/VALIDACAO.md):

- Na coleta de 06/12/2026, `carregar` recusou o CSV oficial inteiro porque 7 linhas trazem CBO composto (`765240;991310`). Nada é gravado nesse caso, e `modelagem.banco` informa que as ocupações não existem no banco. O contrato do CBO entre pipeline e carga precisa ser alinhado pelas frentes responsáveis.
- Antes da demonstração, confira se o último período do histórico carregado é o mesmo trimestre fechado usado como fim da série pelo modelo. Se o CSV incluir o trimestre ainda em andamento, prepare uma cópia filtrada até o último trimestre fechado e use essa mesma cópia para carga e treino em um banco de demonstração limpo. Sem isso, a API procura a previsão do trimestre seguinte e oculta a estimativa gravada.

Em um terminal, na raiz, inicie a API.

```bash
.venv/bin/python -m uvicorn app.main:app --app-dir backend --port 8000
```

Em outro terminal, inicie a interface com a API habilitada.

```bash
cd frontend
npm ci
VITE_USE_MOCK=false npm run dev
```

No PowerShell, antes de `npm run dev` use `$env:VITE_USE_MOCK = 'false'`. A interface usa o proxy `/api` do Vite para encaminhar chamadas à API na porta 8000 (ou ao endereço em `API_PROXY_TARGET`). A tela fica em http://localhost:5173 e o Swagger em http://localhost:8000/docs. Confirme que a faixa de dados fictícios está ausente e que uma busca retorna dados do banco. A configuração do frontend é lida ao iniciar o Vite.

## Executar com dados fictícios

Para ver apenas a interface com exemplos fictícios, rode `npm run dev` na pasta `frontend` com `VITE_USE_MOCK` indefinida. Para testar a API com PostgreSQL, use outro banco local vazio, aplique as migrações e rode `PYTHONPATH=backend .venv/bin/python -m app.banco.cli seed`. O seed contém histórico fictício e não inclui estimativas persistidas. O perfil padrão do Compose sobe a infraestrutura e usa o mock no frontend. O smoke verifica disponibilidade dos serviços.

## Executar com Docker

Requisitos: Git, Python 3 para gerar o `.env` e Docker com Compose v2. No Windows, usar Docker Desktop com suporte a containers Linux. Na primeira execução é necessária internet para baixar imagens e dependências.

```bash
python scripts/setup_env.py
docker compose up --build -d --wait --wait-timeout 180
python scripts/check_stack.py
```

Se o sistema usar `python3` como nome do comando, substituir `python` por `python3`. O setup gera senha local e preserva um `.env` existente. Não enviar `.env` ao grupo ou ao GitHub. A porta publicada do PostgreSQL é 5433; entre containers é 5432. O serviço `web` do Compose não define `VITE_USE_MOCK`, então a interface do Compose usa os dados fictícios; para a versão integrada, use o Vite local descrito acima.

| Serviço | Endereço local | Verificação |
| --- | --- | --- |
| Interface | http://localhost:5173 | Base React |
| API | http://localhost:8000/docs | Documentação OpenAPI |
| API ativa | http://localhost:8000/healthz | Não depende do banco |
| API e banco | http://localhost:8000/readyz | Executa SELECT 1; não valida tabelas de negócio |
| PostgreSQL | 127.0.0.1:5433 | Usuário e banco empregabh; senha no `.env` |

O proxy `/api` do Vite encaminha chamadas do navegador para a API. No browser, usar `VITE_API_BASE_URL=/api` e nunca o hostname Docker `api`. Para acesso direto à API, atualizar `API_CORS_ORIGINS` e a configuração do frontend de forma coerente.

Os containers são para desenvolvimento e demonstração local. A API roda sem reload; após alterar backend, usar `docker compose restart api`. Após alterar frontend ou dependências, usar `docker compose up --build -d`. O volume `pgdata` preserva o banco ao parar e reiniciar a aplicação.

## Variáveis de ambiente

| Variável | Valor inicial | Uso |
| --- | --- | --- |
| POSTGRES_DB | empregabh | Nome do banco |
| POSTGRES_USER | empregabh | Usuário local |
| POSTGRES_PASSWORD | Gerada pelo setup | Senha local; não versionar |
| DB_PORT | 5433 | Porta do banco no computador |
| API_PORT | 8000 | Porta da API no computador |
| WEB_PORT | 5173 | Porta da interface no computador |
| API_CORS_ORIGINS | localhost e 127.0.0.1 na porta 5173 | Origens de navegador permitidas |
| VITE_API_BASE_URL | /api | Endereço público relativo; nunca colocar segredo |
| VITE_USE_MOCK | indefinida (mock ativo) | `false` faz a interface consultar a API real |
| PGHOST e PGPORT | db e 5432 no Compose | Conexão da API dentro da rede Docker |
| API_PROXY_TARGET | http://api:8000 no Compose; http://127.0.0.1:8000 fora dele | Destino do proxy Vite |
| MIN_TRIMESTRES_PREVISAO | 8 | Histórico mínimo para previsão e tendência |
| BUSCA_LIMITE_MAXIMO | 50 | Máximo de resultados da busca de ocupações |

Se alterar WEB_PORT, ajustar também as origens CORS. Para o smoke com portas diferentes, usar `--api http://127.0.0.1:N --web http://127.0.0.1:M`. Variáveis `VITE_` podem aparecer no JavaScript entregue ao navegador.

## Rodar as verificações

```bash
PYTHONPATH=backend .venv/bin/python -m pytest -q -rs backend/tests
.venv/bin/python -m unittest discover -s modelagem/tests -t . -v
(cd frontend && npm ci && npm test && npm run build)
```

Confira se os testes de banco foram executados. Sem PostgreSQL acessível, a suíte pode pulá-los; a opção `-rs` lista os testes pulados. Com os serviços ativos, `python scripts/check_stack.py` valida a infraestrutura, inclusive o proxy, mas não valida busca ou previsão. Com API e banco carregados:

```bash
(cd frontend && npm run verificar:privacidade -- http://127.0.0.1:8000)
.venv/bin/python scripts/measure_latency.py --url http://127.0.0.1:8000/ocupacoes/ID/serie
```

Substitua `ID` por uma ocupação existente. O workflow [.github/workflows/ci.yml](.github/workflows/ci.yml) instala dependências travadas, verifica `/readyz` com PostgreSQL real, roda pytest no backend, a suíte de modelagem, `npm test` e o build do frontend, e executa o Compose com smoke.

Veja [o registro de validação](docs/VALIDACAO.md), [a matriz de testes](docs/matriz_testes.csv) e [o roteiro de demonstração](docs/DEMONSTRACAO.md).

## Banco e API de ocupações (A07, A08, A09 - Nicolas)

Esquema SQL em `database/migrations`, carga em `backend/app/banco`, API em `backend/app`.
Passo a passo (na raiz, PowerShell; no Linux/macOS use `.venv/bin/python` e `PYTHONPATH=backend`):

```powershell
python scripts/setup_env.py
docker compose up -d db --wait
python -m venv .venv
.venv\Scripts\python.exe -m pip install --require-hashes -r backend/requirements-dev.txt
$env:PYTHONPATH = "backend"
.venv\Scripts\python.exe -m app.banco.cli migrar     # aplica o esquema
.venv\Scripts\python.exe -m app.banco.cli seed       # opcional: dados FICTICIOS de desenvolvimento
.venv\Scripts\python.exe -m app.banco.cli carregar   # carga real (data/processed/vagas_por_ocupacao_trimestre.csv)
.venv\Scripts\python.exe -m uvicorn app.main:app --app-dir backend --port 8000
.venv\Scripts\python.exe -m pytest backend/tests -v  # testes (usam um schema temporario no mesmo PostgreSQL)
```

Contrato dos endpoints: `docs/API_CONTRATO.md`. Detalhes do banco: `database/README.md`.
Variaveis novas: `MIN_TRIMESTRES_PREVISAO` (padrao 8) e `BUSCA_LIMITE_MAXIMO` (padrao 50).

## Interface React (A14 a A17 - Joao Pedro)

Busca de ocupacao por nome (A14), grafico da serie historica com a estimativa do
trimestre seguinte (A15), tendencia e aviso de estimativa (A16) e protecao de
privacidade (A17), em `frontend/src`. Por padrao a tela usa **dados
ficticios** (`frontend/src/mock`), com o mesmo formato de `docs/API_CONTRATO.md`;
uma faixa na tela indica esse modo. Para consumir a API real, definir
`VITE_USE_MOCK=false` (o navegador acessa a API pelo proxy `/api`) e carregar o
banco conforme a secao anterior.

Dados ficticios de exemplo: "Analista de sistemas" (24 trimestres, com estimativa),
"Tecnico em enfermagem" (8 trimestres, fronteira do minimo), "Auxiliar administrativo"
(7 trimestres, sem previsao), "Vendedor" (previsao ainda nao gerada), "Motorista"
(decrescente), "Tecnico em informatica" e "Operador de empilhadeira" (base anterior
zero: tendencia indisponivel).

Testes unitarios da interface (sem dependencias extras, Node 24), na pasta `frontend`:

```sh
npm test
```

Privacidade (A17): `frontend/src/lib/privacidade.js` deixa passar somente os campos do
contrato; qualquer outro (CNPJ, identificador de vaga, empresa) e descartado antes de
chegar a tela, e textos com CNPJ, CPF ou e-mail sao mascarados. A interface nao grava
dados no navegador. Para auditar as respostas da API real (CT-UI-04), com a API e o
banco ativos, na pasta `frontend`:

```sh
npm run verificar:privacidade -- http://127.0.0.1:8000
```

## Operação local

```bash
docker compose ps
docker compose logs --tail=100 api
docker compose down
```

`down` preserva o volume. Não remover volumes como rotina de correção: a remoção apaga os dados locais. Alterar a senha no `.env` de um banco já inicializado não altera automaticamente a senha armazenada no PostgreSQL; atualizar o usuário no banco quando necessário. Publicação Vercel/Render/Neon é uma etapa posterior ao funcionamento e à validação das frentes.

## Referências do projeto

- [Coleta CKAN](pipeline/README.md) e [contrato de dados](docs/DADOS_E_INTEGRACAO.md).
- [Esquema e carga](database/README.md) e [contrato da API](docs/API_CONTRATO.md).
- [Modelo e resultados de 27/11/2026](modelagem/README.md). No teste reservado, o Random Forest obteve MAE 59,93 e RMSE 146,23 vagas, ante 61,44 e 172,46 da média móvel. Na validação dentro do treino, a média móvel teve erros menores. Os mesmos valores foram reproduzidos com a coleta de 06/12/2026 (ver [Validação](docs/VALIDACAO.md)).
- [Plano de testes](docs/PLANO_TESTES.md), [análise dos documentos](docs/ANALISE_DOCUMENTOS.md) e [orientações de contribuição](docs/CONTRIBUICAO.md).
- [Relatório da parte de Sthel](docs/Relatorio_Sthel_EmpregaBH.pdf).
