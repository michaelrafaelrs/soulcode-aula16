# SoulCode · Aula 16 — Agente de IA com n8n, Gemini e Supabase

[![n8n](https://img.shields.io/badge/Automação-n8n-EA4B71)](https://n8n.io/) [![Supabase](https://img.shields.io/badge/Banco-Supabase-3ECF8E)](https://supabase.com/) [![IA](https://img.shields.io/badge/LLM-Google%20Gemini-4285F4)](https://ai.google.dev/)

> **Atividade individual do Bootcamp Inteligência Artificial LLM — SoulCode**  
> **Desenvolvimento:** Michael Rafael · **Professor:** Yuri Komuta  
> **Aplicação:** OrionByTech | Assistente de Catálogo

## 🌐 Testar o chat público

**[Abrir o Assistente de Catálogo](https://n8n.orionbytech.com.br/webhook/d096af5e-7195-469f-94e8-dfb96ae052eb/chat)**

O link acima é o endereço construído a partir da URL da instância e do identificador do Chat Trigger publicado. O workflow foi confirmado como **publicado e ativo** no n8n; a abertura externa da página não pôde ser verificada automaticamente durante a documentação. O chat pode sofrer indisponibilidade se a instância n8n, o workflow ou o Supabase estiverem offline.

> **Atenção:** é um ambiente **didático**, com operações de escrita sobre uma tabela de testes. Não insira informações pessoais, produtos de produção nem dados confidenciais.

## 1. Objetivo

Construir um agente de IA conversacional que gerencia um catálogo de produtos armazenado no Supabase usando ferramentas do n8n. A atividade evolui o CRUD demonstrado na aula para **identificar registros sem ambiguidade, pedir confirmação antes de exclusões e gerenciar estoque**.

O usuário conversa em português, sem escrever SQL. O agente interpreta a intenção, consulta o banco e usa ferramentas específicas para criar, listar, atualizar ou excluir produtos.

## 2. Problema e solução

No fluxo inicial da aula, duas mercadorias poderiam compartilhar o mesmo nome — como embalagens diferentes de Coca-Cola. Um pedido genérico de atualização poderia afetar o registro errado. Exclusões também exigem cuidado, pois retiram dados do cadastro.

A implementação adotou:

- **Identificação por ID, EAN ou nome na conversa:** o agente procura os produtos e utiliza exclusivamente o **ID** como filtro final de UPDATE/DELETE.
- **Desambiguação:** quando encontra mais de um produto compatível, deve listar ID, nome, EAN, preço e estoque e pedir escolha explícita.
- **EAN único no banco:** a restrição `UNIQUE` complementa a checagem do agente e impede a inserção de dois registros com o mesmo EAN não nulo.
- **Confirmações explícitas:** em atualizações, apresenta produto, ID, valor anterior e novo valor. Não aceita apenas `sim`; requer, por exemplo, `Sim, confirmo a atualização do preço`.
- **Exclusão em duas etapas:** identifica o registro e pede `Sim, confirmo a exclusão do produto ID X` antes de executar o DELETE.
- **Estoque:** coluna `estoque` do tipo `integer/int4`, com valor mínimo zero e ferramenta específica de atualização.
- **Atualização por campo:** preço e estoque têm ferramentas separadas; assim não é necessário reenviar e arriscar sobrescrever outros campos.

**Limitação técnica importante:** a detecção de nomes semelhantes e as confirmações conversacionais são instruções no *System Message* do modelo, **não** um bloqueio determinístico independente da IA. Em um produto real, seria necessário registrar operações pendentes e validar confirmação/ID no backend antes de permitir a escrita. Também não há algoritmo de similaridade fuzzy implementado no banco. O campo EAN é único, mas não existe validação de dígito verificador GS1 nesta versão.

## 3. Arquitetura

```text
Usuário / Chat público (n8n)
             │
             ▼
      Chat Trigger
             │
             ▼
        AI Agent ────────────── Gemini 3.1 Flash Lite
             │
             ├─────────────── Simple Memory (contexto da conversa)
             │
             └── Supabase tools
                   ├─ Listar produtos
                   ├─ Cadastrar produto
                   ├─ Atualizar preço por ID
                   ├─ Atualizar estoque por ID
                   └─ Excluir produto por ID
                                    │
                                    ▼
                       Supabase / PostgreSQL
                            public.produtos
```

**Componentes:** n8n self-hosted em `n8n.orionbytech.com.br`; Google Gemini pelo nó de linguagem; Supabase PostgreSQL; Hosted Chat com CSS personalizado (azul-marinho e verde-azulado).

O workflow possui **9 nós** (Chat Trigger, AI Agent, Gemini, memória e cinco ferramentas Supabase).

## 4. Modelo de dados

| Campo | Tipo | Regra |
|---|---|---|
| `id` | `bigint` | Identidade, chave primária |
| `produto` | `text` | Obrigatório e não vazio |
| `preco` | `numeric(12,2)` | Obrigatório, não negativo |
| `ean` | `text` | Único quando informado; preserva zeros à esquerda |
| `estoque` | `int4`/`integer` | Obrigatório, padrão 0, não negativo |
| `created_at` | `timestamptz` | Preenchimento automático |

A tabela está com **RLS habilitado**, sem políticas de acesso para as funções públicas `anon`/`authenticated`; o n8n conecta-se por credencial de backend. A chave secreta não deve aparecer no chat, no código-fonte ou nos commits.

SQL de referência: [database/001_create_produtos.sql](database/001_create_produtos.sql).

## 5. Como fizemos e ajustamos

1. Criamos uma pasta específica para a atividade no projeto pessoal do n8n, preservando os demais workflows.
2. Provisionamos um projeto Supabase exclusivo da Aula 16 e criamos a tabela `produtos` com restrições de integridade e RLS.
3. Criamos o fluxo com Chat Trigger, agente Gemini, memória e cinco ferramentas Supabase.
4. Configuramos a credencial **Supabase API** com *Project URL* (sem `/rest/v1`) e uma **Secret Key** dedicada ao n8n. O erro inicial de autenticação foi resolvido corrigindo o campo Host e associando a credencial.
5. Validamos a consulta à tabela vazia; em seguida, cadastramos um teclado pelo chat e confirmamos que apareceu na consulta ao banco.
6. Testamos um cadastro com EAN repetido. O agente identificou o conflito e impediu o novo cadastro.
7. Refinamos o *System Message* para exigir desambiguação de nomes e confirmação textual inequívoca nas atualizações e exclusões.
8. Testamos a mudança de preço de R$ 250,90 para R$ 280,00: a resposta `sim` foi recusada; a frase completa autorizou a operação. Conferimos o registro no Supabase e a execução da ferramenta no n8n.
9. Testamos cancelamento de exclusão com `não` e exclusão com confirmação específica por ID, verificando o histórico de execução.
10. Personalizamos título, subtítulo, mensagem inicial, placeholder e CSS do chat e publicamos o workflow.

## 6. Testes e evidências

| Cenário | Evidência observada | Situação |
|---|---|---|
| Conexão n8n → Supabase | Nó de listagem consultou tabela inicialmente vazia | ✅ Validado |
| Cadastro de produto | Teclado Mecânico cadastrado com preço, EAN e estoque | ✅ Validado |
| Consulta depois do cadastro | Registro retornado com ID 1 | ✅ Validado |
| EAN repetido | Agente recusou segundo cadastro para EAN `7891000000011` | ✅ Validado |
| Atualização de preço | `sim` recusado; confirmação explícita executou UPDATE no ID 1 | ✅ Validado |
| Persistência do preço | Supabase retornou R$ 280,00 e estoque 10 para o ID 1 | ✅ Validado |
| Consulta e listagem | Respostas coerentes com o catálogo em testes | ✅ Validado |
| Exclusão cancelada | Chat respondeu que cancelou; nenhuma ferramenta de exclusão foi acionada naquela execução | ✅ Validado |
| Exclusão confirmada | Mensagem com ID 2 acionou ferramenta de exclusão | ✅ Validado no histórico n8n |
| Várias Coca-Colas / homônimos | Confirmar se a escolha por ID impede alteração de outro registro | ⏳ Teste completo pendente |
| Atualização de estoque | Testar alteração com frase específica e verificar persistência | ⏳ Pendente |
| Acesso público pelo celular | Workflow publicado; verificar abertura e funcionamento em outra rede | ⏳ Verificação externa pendente |

Para reproduzir os cenários, consulte [docs/roteiro-testes.md](docs/roteiro-testes.md). A tabela descreve **testes executados e testes ainda pendentes**, sem confundir comportamento esperado com aprovação.

## 7. Estrutura do repositório

```text
.
├── README.md
├── workflow/
│   └── soulcode-aula16-agente-produtos.json
├── database/
│   └── 001_create_produtos.sql
└── docs/
    └── roteiro-testes.md
```

## 8. Importar e executar em outra instância

1. Crie um projeto no Supabase e rode [database/001_create_produtos.sql](database/001_create_produtos.sql) no **SQL Editor**.
2. No n8n, selecione **Import from File** e importe [workflow/soulcode-aula16-agente-produtos.json](workflow/soulcode-aula16-agente-produtos.json).
3. Configure uma credencial do tipo **Supabase API** informando **Host** `https://SEU-PROJETO.supabase.co` e a **Secret Key** do projeto. **Não** acrescente `/rest/v1` ao Host.
4. Atribua essa credencial aos cinco nós Supabase e selecione a tabela `produtos` se a importação exigir.
5. Configure a credencial do Google Gemini no nó `Gemini`; confira a disponibilidade do modelo configurado em sua conta.
6. Teste primeiro **Listar produtos**, depois o chat e os demais casos documentados.
7. Só então publique o workflow e copie o **novo link de produção** do Chat Trigger. A URL deste README refere-se à instância usada na atividade, não à instalação de terceiros.

**Segurança e exportação:** o JSON está sem chaves, tokens, valores de credenciais ou IDs internos de credenciais. Os nomes de credenciais foram substituídos por rótulos genéricos para facilitar a configuração após importar. O arquivo exportado vem com `active: false` por segurança; ativar em outro ambiente é uma decisão explícita.

## 9. Observações de segurança e limites

- O chat público permite que visitantes solicitem cadastro, atualização e exclusão da **base de testes**. Não deve apontar para uma base de produção sem autenticação e autorização por usuário.
- Confirmação por texto no *System Message* ajuda na experiência e foi testada, mas **não substitui autorização no servidor**.
- Para produção, acrescentar validação determinística de operações pendentes, trilha de auditoria, controle de acesso, proteção contra abuso/rate limit e uma estratégia de exclusão recuperável.
- EAN único no banco não significa que o número corresponde a um código GS1 válido ou atribuído ao produto correto.
- Evitar publicar execuções contendo conteúdo de usuários, credenciais ou dados reais.

---

**Projeto educacional — SoulCode Bootcamp IA LLM · Implementação e testes: Michael Rafael / OrionByTech.**
