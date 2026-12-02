# Claude Guide — Análise de Tendência de Consumo

## Visão geral

Este projeto é uma aplicação web em Python/Flask para monitorar tendências de consumo de materiais do almoxarifado, com foco em identificar itens e famílias com aumento anormal de consumo em relação à média histórica.

A aplicação:
- autentica usuários via arquivo `.inv` salvo no diretório do Python/venv;
- consulta dados no SQL Server usando `pyodbc`;
- agrega valores por mês, conta contábil, item/observação e família;
- calcula média mensal, desvio percentual e classificação de risco;
- renderiza uma tabela web com filtros e visualizações detalhadas/totalizadas.

## Estrutura do projeto

- `app.py` — ponto de entrada da aplicação Flask; roda rotas de login, logout, manual e dashboard principal.
- `auth.py` — leitura do arquivo `.inv` e validação do login via decorator `login_required`.
- `config.py` — parâmetros de conexão SQL e configuração de empresa/porta.
- `database.py` — configuração da query SQL e função de conexão com o SQL Server.
- `data_processor.py` — transformação dos dados em DataFrame, cálculos e regra de risco.
- `GravaLog.py` — grava registro de acesso em tabela `CST_LOG_ACESSO_ANALISE_CUSTOS`.
- `templates.py` — HTML/CSS/JS das telas de login, dashboard e manual.
- `utils.py` — utilitário para carregar manual fallback.
- `AnaliseTendenciaConsumo.spec` — configuração do PyInstaller para empacotar em exe.

## Como o sistema funciona

### 1) Login e sessão

O fluxo principal:
- usuário informa `username`, `password` e `empresa`;
- validação de login compara as credenciais com o arquivo `.inv`;
- em caso de sucesso, salva dados na sessão (`logged_in`, `username`, `empresa`, `mes_atual`, `empresa_nome`);
- registra log de acesso com `inserir_log_acesso(...)`;
- redireciona para `/`.

Regras implementadas:
- empresa obrigatória;
- usuário e senha obrigatórios;
- se não existir `.inv`, o sistema cria um arquivo com usuários padrão:
  - `admin:admin123`
  - `usuario:senha123`
- `login_required` protege todas as rotas principais.

### 2) Empresa e filtro de dados

No arquivo `config.py`:

- `EMPRESAS = { 'matriz': '1', 'filial': '5', 'consolidado': '1,5' }`
- `matriz` consulta apenas a empresa 1;
- `filial` consulta apenas a empresa 5;
- `consolidado` usa `1,5` para consultar ambas.

Em `database.py`, `get_empresa_filter()` transforma o valor enviado em filtro SQL para `EMPRESA_RECNO IN (...)`.

### 3) Consulta SQL principal

A query do projeto é montada em `database.py` em `QUERY_TEMPLATE`.

Pontos importantes da regra de negócio implementada na SQL:
- considera apenas `TipoMovimento = 'Baixas Almox'`;
- filtra por `EMPRESA_RECNO IN ({empresa_filter})`;
- usa `Periodo` entre `20250101` e:
  - `EOMONTH(getdate())` quando `mes_atual = 'sim'`;
  - `EOMONTH(dateadd(month,-1,getdate()))` quando `mes_atual = 'nao'`;
- ignora registros com `categoria <> 99`;
- une dados de `CST_BI_ANALISE_CUSTEIO_GERAL` e `HISTLISE`/`HISTLISE_FOR`/estoque para compor o resumo.

Há uma regra de normalização da coluna `Observação` com `CASE WHEN` para padronizar descrições como:
- `Ajuste Provisão IND 13.Sal`
- `Valor Provisão 13.Sal`
- `1/3 Provisão Férias`
- `FGTS - Folha`
- `Provisão INSS 13º Sal`
- etc.

Além disso, há tratamento específico para observações com `requisição`:
- extrai o trecho após `Nº` e antes do restante da descrição;
- normaliza para `Baixas Almox`.

### 4) Agregação e cálculo de tendência

A análise acontece em `data_processor.py`.

#### Conversão de datas

`parse_periodo_to_datetime()` converte `Periodo` para datetime, tratando:
- `YYYYMMDD` com `format='%Y%m%d'`;
- outros formatos via `pd.to_datetime(..., errors='coerce')`.

#### Agrupamento principal

Para a visão detalhada:
- agrupa por `ContaContabil`, `Observação`, `MesKey`, `MesLabel`;
- soma `Valor` mensalmente;
- seleciona os últimos `num_meses` meses disponíveis;
- transforma em pivô com meses em colunas.

Para a visão totalizada:
- agrupa por `ContaContabil` e mês;
- soma valores por família.

#### Cálculo de média e desvio

A média do período usa:

- `pivot[meses_label_ordenados].mean(axis=1)`
- `ValorUltimoMes = último mês do intervalo`

Desvio percentual:
- fórmula implementada: `((ValorUltimoMes - MediaMensal) / MediaMensal) * 100`
- há regra especial: se `MediaMensal < 1` e `ValorUltimoMes > 0`, então `DesvioPercentual = 100.0`
- em caso de valores nulos, usa `0.0`

### 5) Regra de classificação de risco

A função `classify_risk(media, ultimo)` implementa esta lógica:

```
if media <= 0:
    return "BAIXO"
if ultimo >= media * 1.5 and media >= 1000:
    return "ALTO"
if ultimo >= media * 1.2:
    return "MÉDIO"
return "BAIXO"
```

Interpretando:
- `BAIXO` quando média zero ou consumo não se deslocou significativamente;
- `ALTO` quando o último mês está pelo menos 50% acima da média e a média é pelo menos R$ 1.000;
- `MÉDIO` quando o último mês está pelo menos 20% acima da média;
- a decisão de `ALTO` exige um piso mínimo de média para evitar falsos positivos em itens pequenos.

### 6) Ordenação e apresentação

Os dados são ordenados por:
1. risco (`ALTO` primeiro, depois `MÉDIO`, depois `BAIXO`);
2. maior desvio percentual;
3. maior valor do último mês.

O HTML em `templates.py` exibe a tabela com:
- destaque no último mês em azul;
- destaque na média em laranja;
- borda colorida por risco;
- badges com `ALTO`, `MÉDIO`, `BAIXO`.

### 7) Filtros da interface

A interface oferece filtros em tempo real no front-end, sem recarregar a página:
- `num_meses`: 3, 6, 10, 12
- `Família`: filtro por `ContaContabil`
- `Buscar Item`: só na visão detalhada
- `Valor Médio`: faixa mínima e máxima

A função `filtrarTabela()` aplica combinação de:
- família;
- texto de item;
- faixa de média;
- contagem de registros visíveis.

### 8) Manual e documentação

O manual em `templates.py` é um HTML muito completo e detalhado que descreve:
- objetivo do sistema;
- funcionalidades;
- arquitetura;
- regras de negócio;
- casos de uso;
- interpretação da tabela.

O endpoint `/manual` renderiza esse conteúdo em uma página separada.

## Regras de negócio resumidas

Estas são as regras mais relevantes que o código utiliza em prática:

1. Empresa selecionada define a fonte dos dados (`matriz`, `filial`, `consolidado`).
2. A média considera os últimos N meses configurados pelo usuário.
3. O último mês é o comparativo principal contra a média histórica.
4. O desvio percentual é calculado sobre a média.
5. Se a média for zero ou muito baixa, o sistema reduz a sensibilidade da análise.
6. O risco cresce conforme o último consumo se afasta da média histórica.
7. O sistema prioriza itens/famílias com maior risco e maior discrepância.
8. Registros fora do escopo (`categoria = 99` e tipo de movimento diferente de `Baixas Almox`) são ignorados.

## Observações operacionais importantes

- O projeto depende de um ambiente com SQL Server acessível em `192.168.1.28`.
- O banco e usuário configurados no código são fixos:
  - servidor: `192.168.1.28`
  - database: `Marini_PRD`
  - usuário: `Octopus`
- A aplicação utiliza `pyodbc` e o driver `ODBC Driver 17 for SQL Server`.
- O projeto foi pensado para gerar um executável com PyInstaller via `AnaliseTendenciaConsumo.spec`.
- Este projeto não possui suite de testes automatizados no repositório; a validação principal é funcional via execução da aplicação e análise dos dados do banco.

## Como rodar o projeto

Executar localmente:

```bash
python app.py
```

A aplicação ficará disponível na porta configurada em `config.py`, que atualmente é:

```python
PORT = 8096
```

## Diretrizes para manutenção

Ao editar o projeto:
- preserve a regra de classificação de risco e a lógica de média/último mês;
- mantenha a compatibilidade com as colunas vindas do SQL (`ContaContabil`, `Observação`, `Periodo`, `Valor`);
- evite alterar a estrutura de sessão do Flask sem atualizar a autenticação;
- ajuste o tipo de empresa apenas pela tabela `EMPRESAS` e `get_empresa_filter()`;
- ao mexer na query, mantenha o filtro de empresa e `TipoMovimento = 'Baixas Almox'` para não quebrar a lógica de negócio.

## Resumo executivo

Este é um painel analítico interno de consumo de almoxarifado, com foco em detectar anomalias pela comparação do último mês contra a média histórica. O núcleo da aplicação está na combinação de SQL Server + Pandas + Flask + HTML/JS, e as regras mais importantes são a média móvel configurável, o cálculo do desvio percentual e a classificação `BAIXO/MÉDIO/ALTO` baseada em variação relativa e valor absoluto da média.
