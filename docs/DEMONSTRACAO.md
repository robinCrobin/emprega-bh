# Roteiro de demonstração do EmpregaBH

A demonstração com dados oficiais ainda não foi validada. Veja as pendências em [VALIDACAO.md](VALIDACAO.md) antes de preparar a apresentação.

## Preparação

1. Siga a seção "Executar com dados da PBH" do [README](../README.md): `migrar`, coleta com `pipeline/ckan_vagas.py`, `carregar`, `modelagem.treinar` e `modelagem.banco`, em um banco de demonstração limpo.
2. Confira a saída de `carregar`. Se o CSV for recusado por CBO inválido, a base não foi carregada e a demonstração com dados oficiais fica bloqueada até as frentes de pipeline e carga alinharem o contrato.
3. Confira o último período do CSV e o trimestre-alvo informado por `modelagem.treinar`. Se o CSV trouxer um trimestre em andamento, prepare uma cópia limitada ao último trimestre fechado e use a mesma cópia para carga e treino. Caso contrário, ocupações com dados no trimestre em andamento aparecem sem estimativa, com o aviso de que não há previsão gravada, mesmo com a estimativa gravada.
4. Confirme que `modelagem.banco` gravou previsões (a mensagem final mostra a quantidade) e anote o commit, a data da coleta e o `source_bundle_sha256` do manifesto.
5. Inicie a API e, em outro terminal, a interface com `VITE_USE_MOCK=false npm run dev` na pasta `frontend`. Confirme que a faixa de dados fictícios está ausente.

## Apresentação

1. Identifique o commit e a data da base, e mostre que o histórico e as previsões foram carregados.
2. Escolha previamente uma ocupação com estimativa persistida e último período igual ao último trimestre fechado. Busque pelo nome, selecione o resultado e mostre a série, o trimestre previsto, a tendência quando disponível e o aviso.
3. Busque uma ocupação com menos de oito trimestres. Mostre o histórico e a explicação de por que a estimativa está indisponível. Faça também uma busca por termo inexistente.
4. Abra a tela em uma largura de celular e repita a consulta. Registre navegador, largura e resultado na matriz.
5. Apresente a divisão temporal e as métricas do modelo. No teste reservado, o Random Forest teve MAE 59,93 e RMSE 146,23 vagas, e a média móvel teve MAE 61,44 e RMSE 172,46 vagas, mas saiu melhor na validação. Esses valores vêm da rodada de 27/11/2026 e foram reproduzidos com a coleta de 06/12/2026. Confira qual execução corresponde às previsões exibidas.
6. Apresente as evidências da versão demonstrada e os itens que ficaram pendentes.

Caso a apresentação use o modo fictício, informe isso antes da consulta. O mock demonstra a navegação. O seed do PostgreSQL demonstra a leitura do histórico pela API, sem estimativas persistidas. A demonstração com dados oficiais requer a coleta e a carga do histórico e das previsões correspondentes.
