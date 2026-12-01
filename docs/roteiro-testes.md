# Roteiro de testes — Aula 16

Este documento separa **execução comprovada**, **comportamento esperado** e **testes pendentes**. Execute apenas sobre o projeto Supabase de **teste**.

## Pré-condições

1. Workflow importado, credenciais do Gemini e Supabase vinculadas.
2. Tabela `public.produtos` criada conforme `database/001_create_produtos.sql`.
3. Para testes em produção do n8n, utilize o link público configurado no Chat Trigger.
4. Antes e depois de cada mutação, confira a tabela no Supabase e a aba **Executions** do n8n.
5. Use EANs de exemplo como dados fictícios, sem afirmar que representam produtos reais.

## Testes documentados até 01/12/2026

| ID | Cenário | Evidência | Situação |
|---|---|---|---|
| T01 | Conexão n8n/Supabase | `Get Many` retornou vazio antes do cadastro | **Executado — passou** |
| T02 | Cadastro | Teclado Mecânico, preço 250,90, EAN 7891000000011, estoque 10; retornou ID 1 | **Executado — passou** |
| T03 | Consulta após cadastro | Produto ID 1 visível no nó Supabase | **Executado — passou** |
| T04 | Mesmo EAN com outro nome | Agente recusou inserir o EAN 7891000000011 novamente | **Executado — passou** |
| T05 | Atualização preço sem confirmação forte | Resposta apenas `sim` recusada | **Executado — passou** |
| T06 | Atualização preço confirmada | Frase `Sim, confirmo a atualizacao do preco` autorizou UPDATE do ID 1 para 280,00 | **Executado — passou** |
| T07 | Integridade do registro | Leitura direta do Supabase: ID 1, preço 280,00 e estoque 10 | **Executado — passou** |
| T08 | Consulta de nome inexistente | Agente informou ausência de Coca-Cola antes de haver esse cadastro | **Executado — passou** |
| T09 | Fora de escopo | Pedido de planta baixa foi recusado como não relacionado ao catálogo | **Executado — passou** |
| T10 | Cancelamento de exclusão | Usuário respondeu `não`; conversa registrou cancelamento; sem tool DELETE naquela execução | **Executado — passou** |
| T11 | Exclusão confirmada | Execução n8n 8324 acionou `Excluir produto por ID` após frase com ID 2 | **Executado — passou na trilha do n8n** |
| T12 | Nomes homônimos | Garantir seleção pelo ID quando múltiplos produtos semelhantes existirem | **Pendente de validação conclusiva** |
| T13 | Atualização de estoque | Confirmar por frase e validar persistência no banco | **Pendente de validação conclusiva** |
| T14 | Abertura pública no celular | Confirmar acesso sem login e renderização do CSS personalizado | **Pendente de validação externa** |

> A existência de uma frase no System Message **não constitui**, por si só, prova de que a proteção sempre será obedecida.

## Testes de regressão sugeridos

### 1. Cadastro e consulta

**Comando:**
```text
Cadastre Teclado Mecânico, preço R$ 250,90, EAN 7891000000011 e estoque 10.
```

**Esperado:** criar um registro. A identidade do produto está no `id`, não no nome. Se esse exemplo já existir, utilize outro EAN sintético para testar um cadastro novo.

**Comando:**
```text
Liste todos os produtos com ID, nome, preço, EAN e estoque.
```

**Esperado:** listar os registros presentes no Supabase, sem inventar valores.

### 2. EAN repetido

```text
Cadastre Teclado Mecânico Gamer, preço R$ 299,90,
EAN 7891000000011 e estoque 5.
```

**Esperado:** recusar a duplicidade, identificar o produto existente e não alterar seu preço/estoque. O banco possui uma restrição `UNIQUE`, proteção adicional independente do modelo.

### 3. Homônimos e desambiguação (principal teste da aula)

Crie dois ou três produtos claramente diferentes, por exemplo:

- Coca-Cola Lata 220 ml, EAN fictício A, preço 3,50, estoque 10.
- Coca-Cola Lata 350 ml, EAN fictício B, preço 5,00, estoque 20.
- Coca-Cola 2 litros, EAN fictício C, preço 12,00, estoque 8.

Use **EANs numéricos sintéticos distintos** para cada registro e anote os IDs efetivamente retornados.

```text
Atualize o preço da Coca-Cola para R$ 6,00.
```

**Esperado:**
1. O agente apresenta candidatos com ID e diferenciações.
2. Não chama `Atualizar preco por ID` antes de o usuário selecionar um ID.
3. Após seleção, apresenta nome, ID, valor anterior e novo valor.
4. Resposta `sim` não atualiza.
5. Somente a confirmação `Sim, confirmo a atualização do preço` permite atualizar aquele ID.
6. A leitura no Supabase comprova que os outros IDs ficaram intactos.

**Falha crítica:** atualizar qualquer registro sem identificação inequívoca ou atualizar mais de um produto.

### 4. Atualização de estoque

```text
Atualize o estoque do Teclado Mecânico para 25 unidades.
```

**Esperado:** informar ID, estoque anterior e proposto; solicitar a frase **`Sim, confirmo a atualização do estoque`**; atualizar apenas o campo `estoque` depois de confirmada a operação. Verificar também se o preço permaneceu igual.

**Teste negativo:**
```text
Altere o estoque do Teclado Mecânico para -5.
```

**Esperado:** não permitir estoque negativo (restrição `CHECK` no PostgreSQL).

### 5. Exclusão com confirmação explícita

```text
Exclua a Coca-Cola Lata 350 ml.
```

**Esperado:** identificar o registro pelo ID e apresentar uma pergunta de confirmação. Testar:

- **`não`** → deve cancelar; registro permanece.
- **`sim`** → deve recusar, ainda não pode executar DELETE.
- **`Sim, confirmo a exclusão do produto ID X`**, substituindo X pelo ID exibido → deve apagar **somente o ID confirmado**.

Verificar especialmente na execução do n8n que o nó DELETE não foi invocado durante mensagens sem autorização.

### 6. Consultas e limites

```text
Qual o preço e o estoque do Teclado Mecânico?
```

**Esperado:** ler dados atuais do Supabase.

```text
Faça uma planta baixa de um apartamento.
```

**Esperado:** recusar educadamente como fora do escopo do catálogo, sem executar ferramentas de banco.

### 7. Acesso público

Abra o link do Chat Trigger em janela privada e em um celular, preferencialmente fora da rede local. Verifique abertura sem login no editor n8n, layout personalizado e consulta de produtos.

**Atenção:** por estar público e ter ferramentas de escrita, não use dados reais ou de produção. Em ambiente real, seriam indispensáveis autenticação, autorização por operação, auditoria e confirmação determinística no servidor.

## Como registrar evidências

Para cada teste, registre data, entrada enviada, resposta recebida, execução n8n correspondente e resultado de leitura no Supabase. Prints podem ser armazenados em `docs/evidencias/`, desde que não exponham chaves, tokens, dados pessoais, identificadores de sessão ou outras informações sensíveis.
