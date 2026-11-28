# EDGAR — Assistente pessoal de IA

Assistente proativo para a minha rotina, com memória de longo prazo, uso de ferramentas e autonomia calibrada por risco.

> Código-fonte privado, disponível sob solicitação.

<!-- ![Tela principal](imagens/tela-principal.png) -->

## Destaques

- **Roteamento de modelos:** o Haiku classifica a importância e resume cada conversa; o Sonnet responde. Os modelos ficam centralizados em um único ponto de configuração, então trocar de modelo mexe em um lugar só.
- **Memória semântica:** embeddings com pgvector e busca por significado, além da memória recente injetada em cada resposta.
- **Camada de ferramentas:** o modelo pede uma ação e uma camada de regras decide se ela pode ser executada. Cada ação é classificada em verde, amarelo ou vermelho.
- **Segurança desde o início:** multi-tenant com RLS em todas as tabelas e autenticação por JWT.

## Como funciona

```
Usuário (texto ou voz)
        │
        ▼
   Frontend (PWA)
        │
        ▼
   API (FastAPI) ──► Haiku (classificação e resumo)
        │
        ▼
   Orquestrador (até 5 rodadas) ──► Sonnet (resposta)
        │
        ▼
   Camada de ferramentas
   (Registro → Guardião → Executor)
        │
        ▼
   Supabase / PostgreSQL (RLS + pgvector)
```

## O que faz

**Conversa**
- Login por e-mail e senha e chat por texto.
- Entrada de voz via Web Speech API.
- Interface com uma orbe de quatro estados (inativo, ouvindo, pensando e falando).
- PWA instalável.
- Personalidade definida por um prompt gerado em código, com seções de tratamento, tom, postura, limites, autoconhecimento, idioma, data e hora. A data e a hora de Brasília são recalculadas a cada chamada.

**Memória**
- Seis tabelas com RLS e isolamento por usuário: perfil, projetos, contexto atual, decisões, histórico de conversas e sinais de comportamento.
- Injeção de memória recente em cada resposta (10 conversas de importância alta e 5 de importância média).
- Classificação de importância e resumo denso de cada conversa feitos pelo Haiku.
- Busca semântica com pgvector (embeddings da OpenAI), disponível ao modelo como ferramenta de leitura.

**Decisões**
- Ciclo de vida de cada decisão: aguardando confirmação, pendente e, ao final, sucesso, revertida ou mista. Também existem os estados rejeitada e abandonada.
- Acompanhamento por revisão: 2 rodadas de 2 perguntas, pausa de 7 dias e abandono após 4 tentativas.
- Registro apenas por comando explícito. A detecção passiva está desligada por enquanto.
- Confiança por domínio (técnico, financeiro/negócio, pessoal, saúde e rotina), calculada a partir das decisões e dos sinais de comportamento. O próprio EDGAR consegue consultar a sua confiança em um domínio.

**Ferramentas e autonomia**
- Orquestrador em loop, com no máximo 5 rodadas por pedido.
- Classificação verde, amarelo ou vermelho, ajustada dinamicamente pela confiança do domínio.
- Ações de maior risco só executam após confirmação explícita, individual ou em lote.
- Ferramentas de leitura (dados, memória semântica e confiança) e de escrita (registro de decisão, projetos e perfil).

## Stack

Python · FastAPI · Supabase/PostgreSQL · pgvector · JavaScript · HTML · CSS (SVG/Canvas) · API do Claude · OpenAI (embeddings) · Git e GitHub

## Decisões técnicas

**Camada de ferramentas em três peças (Registro, Guardião e Executor)**
- *Problema:* o modelo pode pedir ações que não deveria executar.
- *Decisão:* separar o que o modelo quer fazer do que é permitido fazer.
- *Motivo:* é a base da segurança e da autonomia futura.

**Autonomia calibrada em três níveis**
- *Vermelho:* nunca é suavizado; vale para ações destrutivas e irreversíveis.
- *Amarelo:* reavaliado a cada chamada, conforme a confiança no domínio, e pode ser suavizado ou endurecido.
- *Verde:* sempre permitido; vale para ações de baixo impacto e reversíveis.
- *Motivo:* o aprendizado é condicional e baseado em comportamento, não uma média fixa. São necessários pelo menos 5 sinais para haver confiança e 7 para suavizar ou promover.

**Memória em duas camadas**
- Os dados factuais ficam estruturados; só o histórico de conversas ganha embeddings.
- O conteúdo completo é guardado apenas para conversas de importância média e alta, o que reduz custo e ruído.

**RLS em vez de conexão direta ao banco**
- *Decisão:* usar a Data API com RLS.
- *Motivo:* prefiro a rede de segurança automática do banco a assumir toda a autorização no código.

**Orquestrador com limite de rodadas**
- *Decisão:* usar `for rodada in range(5)` em vez de `while`.
- *Motivo:* elimina o bug de contador. Se o limite estoura, o EDGAR desiste com uma mensagem honesta.

**Ferramenta primeiro, automação depois**
- *Decisão:* o registro de decisões só acontece por comando explícito, e cada ação de negócio tem a sua própria ferramenta de escrita (nunca uma escrita genérica).
- *Motivo:* a detecção passiva foi desligada até a ferramenta provar que funciona.

## Status e roadmap

**Em desenvolvimento ativo, para uso pessoal.**

- **Planejado:** agente local para execução física, com ferramentas fechadas e autorização explícita. O EDGAR continua sendo o cérebro e o agente é o "braço".
- **Planejado:** app Android (`.apk`), além da versão PWA. Por enquanto existe apenas o desenho.

## Contato

urielbarbosa@outlook.com.br