# Validação da versão integrada do EmpregaBH

Este registro separa duas conferências feitas em 06/12/2026 sobre o mesmo conteúdo. A primeira usou o ZIP `emprega-bh-main.zip`. A segunda usou um clone da main do repositório no commit `6f863d2` (merge do PR #4). O conteúdo desse commit é idêntico ao ZIP conferido: o SHA-256 do ZIP é o mesmo registrado abaixo e a comparação arquivo a arquivo não mostrou diferenças.

Depois dessas conferências, a main recebeu o PR #6 (`4eac557`), que mudou o texto de `motivo_sem_previsao` quando não há previsão gravada (`backend/app/servicos.py`, `montar_serie`) e trocou o `unittest discover` do backend por pytest no CI. Este PR foi integrado sobre essa main. As execuções locais abaixo continuam sendo evidência do commit `6f863d2` e não foram repetidas no `4eac557`. A versão integrada é verificada pelo GitHub Actions, com o resultado registrado no PR.

Estados usados em [matriz_testes.csv](matriz_testes.csv):

- **Aprovado**: resultado esperado obtido com dados oficiais ou com a infraestrutura real descrita.
- **Aprovado com dados fictícios**: resultado esperado obtido com o seed ou com os dados dos testes automatizados.
- **Parcial**: parte do cenário executada, ou executada com defeito registrado na coluna Defeito.
- **Pendente**: não executado ou bloqueado. Corresponde ao estado "Nao executado" do [plano de testes](PLANO_TESTES.md).

## Revisão atual: main `6f863d2`

Ambiente: macOS, Python 3.13.3 (o projeto fixa 3.12.14; não havia 3.12 instalado), Node 24.22.1 (o `.nvmrc` fixa 24.22.3), PostgreSQL 17.10 pela imagem fixada por digest no Compose, Docker 29.1.2 e Compose 5.0.0. As dependências foram instaladas pelos locks com `--require-hashes` e `npm ci`.

| Verificação | Resultado |
| --- | --- |
| Backend e pipeline (`pytest -q -rs backend/tests`) | 57 aprovados, 0 pulados, com PostgreSQL 17.10 real. O `unittest discover`, usado pelo CI até o PR #6, encontrava só 16 desses testes. |
| Prontidão `/readyz` com PostgreSQL real | 200, `{"status":"ok","database":"ok"}`. |
| Modelagem (`unittest discover -s modelagem/tests -t .`) | 34 aprovados, 0 pulados, incluindo persistência no PostgreSQL. |
| Frontend | `npm ci` concluído; `npm test` com 27 aprovados, 0 pulados; `npm run build` concluído. |
| Compose completo | `docker compose config --quiet`, `up --build -d --wait` e `scripts/check_stack.py` com 4/4 checagens (API ativa, API e banco, frontend, proxy). Rodou em portas alternativas (55433, 18000, 15173) porque a 5433 estava ocupada por outro projeto local. |
| Coleta CKAN oficial | `pipeline/ckan_vagas.py` concluído em cerca de 21 s: 23 recursos, 5.600 linhas agregadas, coleta em 2026-12-06T21:58:18-03:00, `source_bundle_sha256` `ed2c9989e5a5…`. O último recurso é jul–set/2026. Há 1 linha de 2026-T4 (Promotor de vendas, CBO 521115), trimestre ainda em andamento. |
| Carga do CSV oficial (`app.banco.cli carregar`) | **Falhou.** `Arquivo inválido, nada foi gravado: Linha 571: codigo_cbo inválido: '765240;991310'`. São 7 linhas com CBO composto (Capoteiro e Tapeceiro de veículos). |
| Treino com a coleta oficial (`modelagem.treinar`) | Descartou a linha de 2026-T4 e treinou até 2026-T3. Teste reservado (n=296): Random Forest MAE 59,93 e RMSE 146,23; média móvel 61,44 e 172,46; regressão linear 65,08 e 150,99. Os valores são iguais aos da rodada de Davi em 27/11. 80 previsões para 2026-T4. |
| Persistência das previsões (`modelagem.banco`) | Com a carga oficial recusada, gravou 3 métricas e 0 previsões, porque as 80 ocupações não existiam no banco. |

### Diagnóstico com cópia da base oficial

Para checar o restante do fluxo, foi usada uma cópia do CSV oficial sem as 7 linhas de CBO composto, em um banco de teste separado. A linha de 2026-T4 foi mantida. Esse diagnóstico não substitui a demonstração com a base oficial completa.

| Verificação | Resultado |
| --- | --- |
| Migração e carga, executadas duas vezes | 626 ocupações e 3.866 linhas de vagas nas duas execuções, sem duplicar contagens. |
| Persistência das previsões | 3 métricas e 80 previsões para 2026-T4 gravadas. |
| API com trimestre fechado | Técnico em eletromecânica (último período 2026-T3) devolve a previsão de 2026-T4, 7,59 vagas, igual ao valor gravado. |
| API com trimestre em andamento | Promotor de vendas (último período carregado 2026-T4) devolve `previsao: null` e o motivo "A previsão para 2027-T1 ainda não foi gerada". A previsão gravada para 2026-T4 (37,18) fica oculta. Esse texto é a mensagem da API em `6f863d2`. Desde o PR #6, o motivo é "Não há previsão gravada para 2027-T1, o trimestre seguinte ao último com dados desta ocupação. Ela pode não ter dados recentes suficientes para o modelo, ou a previsão ainda não foi gerada." O diagnóstico não foi repetido com a mensagem nova. |
| Interface com `VITE_USE_MOCK=false` | Vite local com proxy para a API. Sem a faixa de dados fictícios. A busca "eletromecanica" retornou 2 ocupações. A tela de Técnico em eletromecânica mostrou o gráfico de 2022-T3 a 2026-T3, a estimativa de 2026-T4, a tendência estável (−5,6%) e o aviso de estimativa. Na largura de 375 px não houve rolagem horizontal. Conferido no navegador embutido do Claude Desktop. |
| Privacidade das respostas | `npm run verificar:privacidade` aprovou 500 ocupações: só campos do contrato, sem CNPJ, CPF, e-mail ou identificador de vaga. |
| Latência HTTP | `scripts/measure_latency.py` em `/api/ocupacoes/357/serie` pelo proxy do Vite, 30 amostras aquecidas em loopback: primeira 20,0 ms, média 7,0 ms, p95 8,2 ms, máximo 8,4 ms. Não mede a renderização do gráfico. |

## Revisão anterior: ZIP `emprega-bh-main.zip`

Conferência em 06/12/2026 sobre o ZIP `emprega-bh-main.zip`, SHA-256 `07be3051831158bb280f3f55877b6bd26021e57db63836ee4a2f6c9b75ea7b6e`. O pacote não contém histórico Git. Estes números são evidência daquela revisão e não foram somados aos da revisão atual.

| Verificação | Evidência |
| --- | --- |
| Backend e pipeline | 57 testes aprovados com pytest, usando PostgreSQL 17.10 local onde aplicável. |
| Modelagem | 34 testes aprovados, incluindo testes de persistência com o PostgreSQL disponível. |
| Frontend | 27 testes aprovados e build concluído com Node 24.22.3. |
| Implantação local nativa | Migração, duas cargas consecutivas do seed, busca e histórico fictício pelo proxy do Vite, API e PostgreSQL. Quatro checagens de infraestrutura passaram. |
| Privacidade das respostas | A rotina do repositório verificou as séries das 10 ocupações do seed sem campos fora do contrato. Faltou verificação do DOM no navegador. |
| Latência HTTP | 30/30 requisições aquecidas a uma série fictícia. Primeira resposta 6,26 ms, média 2,72 ms, p95 3,07 ms e máximo 5,56 ms em loopback. |
| Métricas com dados oficiais | Rodada de Davi em 27/11 documentada em `modelagem/README.md`, não recalculada naquela revisão. |
| Coleta CKAN | A tentativa terminou sem resposta no tempo disponível. O ZIP não trouxe a base processada nem os artefatos de previsão oficiais. |

Naquela revisão, a divergência do trimestre em andamento foi reproduzida com dados fictícios dos testes do próprio repositório: a carga incluiu 2026-T1 em andamento, o modelo usou histórico até 2025-T4 e gravou a previsão para 2026-T1, e a API procurou a previsão de 2026-T2 e devolveu `previsao: null`.

## Pendências

### Corte do histórico e da previsão (trimestre em andamento)

O modelo descarta trimestres ainda em andamento (`modelagem/dados.py`, `remover_trimestres_abertos`) e prevê o trimestre seguinte ao último trimestre fechado. A carga grava todos os períodos do CSV, e a API (`backend/app/servicos.py`, `montar_serie`) procura a previsão do trimestre seguinte ao último período carregado. Quando o histórico inclui um trimestre em andamento que o modelo excluiu do treino, a API procura a previsão do trimestre seguinte e oculta a estimativa que já foi gravada.

A main ainda não corrigiu esse caso. Ele foi reproduzido com dados fictícios na revisão anterior e com a coleta oficial de 06/12/2026 na revisão atual (Promotor de vendas, acima), ambos em `6f863d2`. O PR #6 mudou só o texto de `motivo_sem_previsao`. Pelo código integrado, `montar_serie` continua procurando a previsão do trimestre seguinte ao último período carregado, então a nova mensagem não corrige a regra nem foi validada contra esse caso. A previsão gravada continua oculta. A regra precisa de alinhamento entre Nicolas (carga e API) e Davi (modelo), com Roberta (pipeline). Este PR não altera pipeline, modelo nem API. Até a correção, a demonstração deve usar uma cópia da base limitada ao último trimestre fechado, carregada e treinada em um banco limpo, após confirmar o trimestre-alvo.

### CBO composto no CSV oficial

O pipeline gera 7 linhas com `codigo_cbo` composto (`765240;991310`) e a carga recusa o arquivo inteiro. Com isso, os comandos do README param na carga quando se usa a coleta oficial de 06/12/2026. Roberta (pipeline) e Nicolas (carga) precisam definir no contrato de dados como tratar ocupações com mais de um CBO. Este PR apenas registra o problema.

### Demonstração com dados oficiais

**Não validada.** A base oficial completa não carrega, e a cópia sem as 7 linhas mantém o trimestre em andamento. Para validar, é preciso resolver ou contornar as duas pendências acima, carregar a base e as previsões correspondentes e repetir o [roteiro](DEMONSTRACAO.md).

### Outras verificações em aberto

- Execução do GitHub Actions no commit final: resultado registrado no PR.
- Python 3.12.14 e Node 24.22.3 exatos: a revisão atual usou 3.13.3 e 24.22.1; o CI usa as versões fixadas.
- Navegação por teclado, larguras de 768 e 1366 px e outros navegadores.
- Tempo visual do gráfico no ambiente de apresentação.
- Inspeção do DOM para privacidade (a auditoria cobriu as respostas JSON).
- Instalação em Windows.

## GitHub Actions

Até o PR #6, o job do backend rodava `unittest discover`, que não descobre os testes escritos em pytest (encontrava 16 de 57 em `6f863d2`). O PR #6 (`4eac557`) passou o backend para pytest na main. Este PR acrescenta ao CI:

- **Backend:** a suíte roda uma única vez, com `python -m pytest -q -rs backend/tests`, depois da verificação de `/readyz` com o PostgreSQL real do serviço do job. O `-rs` lista o motivo de testes pulados, se houver. Antes, a suíte rodava antes dessa verificação.
- **Frontend:** `npm test` roda antes de `npm run build`. Antes, o job só compilava.

Os jobs de modelagem e Compose não mudaram.

O mock do frontend (`frontend/src/mock/api.js`) e o teste correspondente ainda usam o texto antigo ("ainda não foi gerada"). Este PR não os altera.
