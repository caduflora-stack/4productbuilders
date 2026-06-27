# Engenharia de Reports e Painéis Corporativos com IA

> Um guia honesto sobre como uma pessoa de Produto pode construir, sozinha, uma camada de observabilidade séria sobre a operação, usando IA como copiloto.
>
> Por Cadu Flora (Head de Produto, Trix Investimentos) + Craudin (Claude)
>
> Junho 2026

---

## Sumário Executivo

Este guia é para você se:

- Trabalha com Produto, Ops, BI ou qualquer área que precisa virar dado em decisão
- Já usou ferramentas como Metabase, Looker, ou planilhas do Sheets, mas sente que faltam reports executivos com **a sua leitura**, não só o dado bruto
- Tem curiosidade sobre **como integrar IA (Claude, ChatGPT, Cursor) ao seu fluxo de trabalho de forma séria**, não como brinquedo
- Não é dev sênior, mas consegue ler/escrever Python básico ou está disposto a aprender

Em ~3 meses, eu (Head de Produto, sem background técnico profundo) construí, sozinho, uma camada inteira de reports e painéis para a operação da minha empresa: 4 painéis vivos, 2 alertas Slack diários, 1 report executivo semanal, com integrações em Postgres, Google Drive, Slack, ClickUp e Netlify. Custo de infra: zero.

A premissa central é **simples**:

> Você não precisa virar engenheiro. Precisa virar **um designer de sistemas pequenos**, com gosto pelo dado e disciplina pra distinguir fato de inferência. A IA cuida do código. Você cuida do raciocínio.

O que este guia oferece:

- **Parte I**: a filosofia (5 princípios que valem mais que qualquer código)
- **Parte II**: como pensar antes de codar (framework de decisão)
- **Parte III**: padrões de implementação que funcionam em qualquer contexto
- **Parte IV**: pegadinhas e armadilhas que eu paguei pra aprender
- **Anexo**: templates e checklist de setup

O que este guia **não** é: tutorial de Python, tutorial de SQL, tutorial de Slack API. Para isso, peça ao Claude/ChatGPT/Cursor. Aqui falamos sobre **o que** construir, **por que** e **como pensar**, não sobre sintaxe.

---

## Parte I. Filosofia

### Princípio 1. Fato é diferente de inferência

A primeira métrica que tentei criar foi uma classificação automática de estágios de conversa (E1, E2, E3, E4) usando regex sobre as mensagens dos clientes. Funcionava, mas não era confiável: "quero saber mais" cai em E3, "não quero saber mais" também cai em E3 se você não tratar negação. Inferência disfarçada de fato é ruído com cara de sinal.

Substituí por uma métrica factual: **profundidade de conversa** (quantos turnos o cliente teve). Nem todo cliente engajado vira NI, mas todo cliente com 5+ turnos engajou de algum jeito. É um fato.

**Regra prática:** antes de criar uma métrica, pergunte:

- *Se outra pessoa tivesse esse mesmo dado bruto, chegaria no mesmo número?*
- *Se chegasse, posso provar a partir de uma query SQL sem nenhuma interpretação subjetiva?*

Se a resposta for não, a métrica é uma opinião. Pode ter valor, mas precisa de validação humana caso a caso. Não publique como fato.

### Princípio 2. Vocabulário rigoroso, sempre

"Conversões caíram 15% essa semana" pode significar:

- NIs absolutos (numerador)
- Taxa de conversão sobre HSMs disparados (denominador 1)
- Taxa de conversão sobre HSMs respondidos (denominador 2)

São três coisas. Se você fala "conversões" sem dizer qual, gera ruído. Pior: o leitor preenche o vácuo com a interpretação que mais sustenta a narrativa dele.

**Regra prática:** todo número aparece com numerador e denominador explícitos. "5,5% conv" vira "16 NIs em 290 HSMs disparados (5,5%)". É chato? É. Mas elimina 80% das discussões circulares em reunião de board.

### Princípio 3. Reaproveite antes de criar

Quando construí o leitor do Google Drive, tinha duas opções: criar nova OAuth client no Google Cloud do zero, ou reaproveitar a credencial de um agente que eu já tinha no diretório (ele já lia Drive). Reaproveitei.

Quando integrei com Slack, mesma decisão. Quando integrei com ClickUp, mesma decisão.

**Vantagens:**

- Menos coisa pra manter
- Menos rotação de chave
- Menos divergência ("qual era mesmo a senha?")

**Desvantagem:** se um sistema desligar, todos os dependentes quebram. Só se preocupe com isso quando virar problema real, não como pré-otimização.

### Princípio 4. Manual primeiro, automatizado depois

Não comece automatizando. Comece com:

1. Um script que roda no terminal e cospe o resultado na tela
2. Um `.bat` ou `.sh` que junta tudo num comando
3. Só **depois** que o output estiver estável, leve pra Task Scheduler / cron

O motivo: se você automatiza algo que ainda está mudando todo dia, você passa mais tempo debugando a automação do que aprendendo sobre o problema. A automação é prêmio, não pré-requisito.

### Princípio 5. Use a IA como copiloto, não como motorista

Claude, ChatGPT, Cursor são ferramentas espetaculares pra:

- Escrever 80% do código boilerplate
- Lembrar sintaxe de SQL/Python/API que você esqueceu
- Sugerir abordagens alternativas pra um problema
- Revisar código procurando bugs óbvios

Mas eles **não são bons** em:

- Decidir qual métrica importa pro seu negócio
- Entender o vocabulário interno da sua empresa
- Saber quando um número está "esquisito" e merece investigação
- Distinguir o que é fato vs o que é inferência

Você fica com os 4 segundos. A IA fica com os outros 4 segundos. Se você delegar a parte do raciocínio, vai construir uma coisa bonita mas vazia.

---

## Parte II. Como pensar antes de codar

### Framework de decisão (5 perguntas)

Antes de começar a escrever código pra um novo report ou painel, responda essas 5 perguntas. Se você não consegue responder, **não comece a codar ainda**.

#### Pergunta 1. Quem é o leitor e o que ele faz com a informação?

Diferentes leitores precisam de diferentes formatos:

- **Board / C-level**: 1 página, números absolutos com contexto, leitura interpretativa pronta
- **Time tático**: detalhe operacional, breakdowns por dimensão, comparativos
- **Operação dia a dia**: alertas em tempo real, não relatório semanal

Se você não sabe quem vai ler, está construindo pra você mesmo. Pode até ser útil, mas não esculpa.

#### Pergunta 2. Qual decisão essa informação muda?

Se a resposta for "nenhuma, é só pra ter visibilidade", repense.

Métrica de vaidade é métrica que muda mas não faz ninguém mudar de comportamento. "Usuários ativos" sem segmentação é vaidade. "Usuários ativos no fluxo X que ainda não usaram a feature Y" muda decisão (priorização de onboarding).

Toda métrica do seu report deve ter um par "se sobe = faça X, se desce = faça Y".

#### Pergunta 3. Quanto a fonte do dado é confiável?

Existem 3 níveis:

- **Confiável**: dado transacional do seu banco (vendas, cadastros)
- **Frágil**: dado de sistema externo que muda schema sem avisar (CRM, ferramenta de marketing)
- **Suspeito**: dado derivado de interpretação (sentiment analysis, classificação automática)

Tudo bem usar dado frágil ou suspeito, **desde que** o report avise. Caveat textual ao lado da métrica. Nunca apresente dado suspeito como se fosse confiável.

#### Pergunta 4. Qual a cadência certa?

Não é "o mais frequente possível". É "o mais frequente que **muda decisão**".

- **Real-time** (alertas): só pra coisas onde a ação humana precisa ser em minutos. Fila de atendimento, queda de sistema crítico
- **Diário**: dashboards de acompanhamento operacional
- **Semanal**: report executivo, leituras analíticas
- **Mensal**: tendências, comparativos macro

Real-time tudo cansa o leitor. Mensal tudo é tarde demais. Escolha conscientemente.

#### Pergunta 5. O que acontece quando quebra?

Toda integração quebra. VPN cai, API muda, schema muda, banco lota.

**Antes de automatizar**, defina:

- Quem é avisado quando quebra?
- O sistema continua rodando o que dá pra rodar, ou para tudo?
- Quanto tempo leva pra alguém perceber que parou de funcionar?

Sistema silencioso que para é pior que sistema que nunca foi feito.

### Anti-padrão comum: "vou construir um dashboard centralizado"

Quase todo mundo erra nisso na primeira tentativa. Quer "um dashboard único pra ver tudo da operação".

Não funciona. Razões:

1. Audiências diferentes querem coisas diferentes (board quer absolutos, ops quer detalhes)
2. Cadências diferentes (alerta de queda vs report semanal) brigam no mesmo espaço
3. Dashboards genéricos viram cemitérios visuais que ninguém abre

**O padrão certo:** vários reports pequenos, cada um focado em **um leitor + uma decisão + uma cadência**.

Eu tenho 4 painéis, 2 alertas e 1 report semanal. Cada um faz uma coisa específica pra uma pessoa específica. Ninguém abre todos. Cada pessoa abre o que precisa.

### Decidindo a arquitetura

Para qualquer sistema novo, a decisão inicial é:

**Pull (relatório) ou Push (alerta)?**

- **Pull**: o usuário decide quando consumir (abre painel, lê relatório semanal)
- **Push**: o sistema decide quando notificar (Slack, email, SMS)

Critério: se a decisão depende de tempo de reação (algo está pegando fogo agora), é Push. Se é estratégica/analítica, é Pull.

**Local ou hospedado?**

- **Local** (roda no seu PC, output vai pra Slack/repo): se quem usa é seu time interno
- **Hospedado** (servidor sempre ligado): se precisa rodar quando seu PC está desligado, ou se múltiplas pessoas precisam disparar

Comece local. É 10x mais barato e mais simples. Migre pra hospedado quando virar gargalo.

**Repository pattern simples:**

```
projeto/
├── .env                  # credenciais (gitignored)
├── helpers/
│   ├── db.py            # conexão DB
│   ├── slack.py         # poster Slack
│   ├── drive.py         # leitor Drive
│   └── crm.py           # leitor CRM
├── builders/
│   ├── report_diario.py
│   ├── report_semanal.py
│   └── alerta_critico.py
├── outputs/             # arquivos gerados (gitignored)
└── automacoes/
    ├── diario.bat
    └── semanal.bat
```

Princípio: helpers reusáveis isolados, builders compõem helpers, automações orquestram builders. Camadas claras.

---

## Parte III. Padrões de implementação

### Padrão 1. Helper de conexão a banco

Toda integração com banco fica trivialmente reusável se você esconde a conexão num helper.

**Padrão genérico** (Python + Postgres, adaptável a qualquer SGBD):

```python
import os
import psycopg2
import psycopg2.extras
from dotenv import load_dotenv

load_dotenv()

def query(sql, params=None):
    conn = psycopg2.connect(
        host=os.getenv("DB_HOST"),
        port=os.getenv("DB_PORT"),
        dbname=os.getenv("DB_NAME"),
        user=os.getenv("DB_USER"),
        password=os.getenv("DB_PASSWORD"),
    )
    try:
        with conn.cursor(cursor_factory=psycopg2.extras.RealDictCursor) as cur:
            cur.execute(sql, params)
            return cur.fetchall()
    finally:
        conn.close()
```

**Por que esse padrão é bom:**

- Credenciais em `.env` (gitignored), não hardcoded
- Retorna dict-like rows (acesso por nome de coluna, não índice)
- Fecha conexão mesmo se a query lançar exceção
- Aceita parâmetros nomeados (sql injection-safe)

Pra múltiplos bancos, replique com prefixo: `query()` lê `DB_*`, `query_di()` lê `DI_*`.

### Padrão 2. Postador de Slack reusável

```python
def post_slack(channel, text, token=None):
    token = token or os.getenv('SLACK_BOT_TOKEN')
    req = urllib.request.Request(
        'https://slack.com/api/chat.postMessage',
        data=json.dumps({'channel': channel, 'text': text, 'mrkdwn': True}).encode('utf-8'),
        headers={'Authorization': f'Bearer {token}', 'Content-Type': 'application/json; charset=utf-8'},
        method='POST',
    )
    with urllib.request.urlopen(req, timeout=15) as resp:
        return json.loads(resp.read().decode('utf-8'))
```

**Pegadinhas:**

- `mrkdwn: True` para formatação `*negrito*` `_itálico_` funcionar
- `charset=utf-8` no Content-Type, ou caracteres acentuados quebram
- O bot tem que estar adicionado no canal antes (Settings > Integrations)

### Padrão 3. Resiliência em integrações externas

Toda função que conversa com sistema externo precisa de 3 coisas:

1. **Tentar**
2. **Capturar falha sem morrer**
3. **Reportar a falha em outro canal**

```python
def get_external_data():
    try:
        # ... chamada à API
        return data, {'status': 'ok'}
    except Exception as e:
        return None, {'status': 'error', 'message': str(e)}

# No orquestrador
data, meta = get_external_data()
if meta['status'] == 'ok':
    add_to_report(data)
else:
    post_slack('#alerts', f':warning: Fonte X falhou: {meta["message"]}')
    # segue construindo o resto do report
```

Esse padrão garante que **uma fonte caindo não derruba o report inteiro**. O leitor vê o que tem + um aviso do que faltou.

### Padrão 4. Período seg→sex visual com cobertura 7 dias

Reports executivos por convenção falam de "a semana" como seg→sex (5 dias úteis). Mas dados chegam no fim de semana também.

**Solução:** label exibido seg→sex, queries cobrem sáb→sáb (7 dias).

```python
hoje = date.today()
days_to_friday = (hoje.weekday() - 4) % 7
ultima_sexta = hoje - timedelta(days=days_to_friday)
segunda = ultima_sexta - timedelta(days=4)   # rótulo visual
periodo_ini = ultima_sexta - timedelta(days=6)  # sáb anterior
periodo_fim = ultima_sexta + timedelta(days=1)  # sáb seguinte
label = f"{segunda.strftime('%d/%m')} a {ultima_sexta.strftime('%d/%m')}"
# queries usam periodo_ini e periodo_fim
```

### Padrão 5. Cifragem client-side para painéis com PII

Se seus painéis têm dado pessoal (nome, telefone, email, dados financeiros), publicar em URL pública é violação de LGPD (ou GDPR/HIPAA conforme contexto).

**Opções:**

| Opção | Custo | Complexidade | Quando usar |
|---|---|---|---|
| Cloudflare Access (SSO) | Free com cartão | Média | Time grande, controle por usuário |
| Netlify password Pro | US$ 19/mês | Baixa | Senha única, pouca gente |
| Cifragem client-side AES-256 | Zero | Média | Pouca gente, sem cartão disponível |
| Behind VPN | Depende | Alta | Você já tem VPN corporativa |

A opção **cifragem client-side** é subutilizada. O usuário entra na URL pública, vê tela de senha. Digita senha. JavaScript faz `PBKDF2(senha, 600k iters)` no browser e decifra o conteúdo via `AES-256-GCM` (`Web Crypto API`). Senha **nunca trafega**. Servidor **nunca conhece** o conteúdo.

Tem um caveat sério: se a senha vaza, perde tudo até trocar. Mas pra audiência pequena com WhatsApp interno, funciona.

### Padrão 6. Output em múltiplos formatos a partir de uma fonte só

Mesma fonte de dados, três outputs:

```python
stats = compute_all_stats()         # dict consolidado

slack_msg = format_executive_slack(stats)   # curto, pra Slack/WhatsApp
md_doc = format_googledoc_md(stats)         # markdown pra Google Doc
html_print = render_html(md_doc)            # HTML pra imprimir como PDF
```

A função `compute_all_stats()` é a parte cara (roda queries). Os 3 formatters são baratos. Isso faz sentido porque o leitor mensagem do board (executivo) é diferente do leitor do doc semanal (peers do board) e do PDF de arquivo.

### Padrão 7. Automação com Task Scheduler (Windows) ou cron (Linux/Mac)

**Windows (Task Scheduler):**

1. `Win+R` > `taskschd.msc`
2. Criar Tarefa Básica
3. Trigger: diário/semanal no horário desejado
4. Ação: rodar `.bat`
5. ✅ "Executar quanto antes após inicialização agendada perdida" (importante se o PC fica desligado)

**Linux/Mac (cron):**

```cron
10 9 * * * /home/user/projeto/automacoes/diario.sh >> /home/user/projeto/log.txt 2>&1
0 13 * * 5 /home/user/projeto/automacoes/semanal.sh >> /home/user/projeto/log.txt 2>&1
```

**Cuidados:**

- Path completo nos comandos (cron não tem `PATH` do shell interativo)
- Redirecionar stdout/stderr pra arquivo de log (`>> log.txt 2>&1`)
- Senhas em **variáveis de ambiente do sistema**, não no script
- UTF-8: no Windows, adicione `set PYTHONIOENCODING=utf-8` e `chcp 65001 >nul 2>&1` no `.bat`

### Padrão 8. Reuso de credenciais entre projetos

Se você já tem credencial em outro projeto, reaproveite:

```python
# Lê .env de outro projeto
from dotenv import load_dotenv
load_dotenv("/caminho/outro-projeto/.env")
TOKEN = os.getenv('SLACK_BOT_TOKEN')
```

Para Google OAuth (Drive, Gmail, Calendar):

```python
from google.oauth2.credentials import Credentials
from googleapiclient.discovery import build

TOKEN_PATH = "/caminho/outro-projeto/credentials/google-token.json"

def get_drive():
    creds = Credentials.from_authorized_user_file(
        TOKEN_PATH,
        scopes=['https://www.googleapis.com/auth/drive.readonly'],
    )
    if creds.expired and creds.refresh_token:
        creds.refresh(Request())
    return build('drive', 'v3', credentials=creds, cache_discovery=False)
```

---

## Parte IV. Pegadinhas e armadilhas

### Pegadinha 1. Schema externo muda sem avisar

Aconteceu comigo entre 23/06 e 26/06 num snapshot JSON que outra rotina gravava no Drive. A estrutura inteira mudou. O parser quebrou silenciosamente.

**Mitigação:** toda função de parse tem `_normalize()` que detecta versão antes de extrair:

```python
def _normalize(raw):
    if 'metadata' in raw and 'total_open_n3' in raw['metadata']:
        return _parse_v1(raw)
    if 'total_open' in raw:
        return _parse_v2(raw)
    raise ValueError("Schema desconhecido")
```

Lição mais geral: **não confie no schema de dados que você não controla**. Sempre tenha branches.

### Pegadinha 2. Datas no fuso errado

Postgres armazena timestamps em UTC. Você está em UTC-3. Se você fizer `WHERE created_at >= '2026-06-22'`, você está perguntando "22/06 a partir de meia-noite UTC", que é 21h00 do dia 21/06 no seu fuso.

**Mitigação:**

```sql
WHERE created_at AT TIME ZONE 'America/Sao_Paulo' >= '2026-06-22'
```

Ou converta no Python antes de mandar a query.

### Pegadinha 3. UTF-8 no Windows

`UnicodeEncodeError: 'charmap' codec can't encode character '✓'` quando seu Python imprime ✓ no terminal Windows.

**Mitigação no `.bat`:**

```batch
set PYTHONIOENCODING=utf-8
chcp 65001 >nul 2>&1
```

Ou no script Python (mas funciona melhor no `.bat`):

```python
import sys, io
sys.stdout = io.TextIOWrapper(sys.stdout.buffer, encoding='utf-8', errors='replace')
```

### Pegadinha 4. Outliers inflam médias

Cálculos de SLA frequentemente têm outliers absurdos (registros com data errada, backfills retroativos). A média vira inútil.

**Mitigação:** publique **mediana** como métrica principal, mostre média como informação secundária com caveat:

> SLA aprovação: **59h** mediana · 1.865h média *(inflada por outliers, use mediana)*

Pondere o leitor pra mediana sem esconder a média (esconder vira suspeita).

### Pegadinha 5. Régua de comparação muda silenciosamente

Você compara essa semana com semana passada. Mas semana passada teve feriado, ou um bug em produção, ou um pico de marketing. A comparação fica enganosa sem o contexto.

**Mitigação:** sempre que possível, compare contra 2 réguas: semana imediatamente anterior **e** mesma semana do mês anterior. Se as duas concordam, sinal real. Se discordam, evento pontual.

### Pegadinha 6. Numerador e denominador escondidos

"Conv 5,5%" é informação incompleta. Não dá pra saber se é 1/20 ou 100/1800. A robustez estatística é completamente diferente.

**Mitigação:** publique sempre `X em Y (X/Y%)`. Tipo: "16 NIs em 290 HSMs (5,5%)".

### Pegadinha 7. "Eu vou só dar uma olhada" no painel

Se você nem você abre o painel que construiu, ninguém vai abrir. Sinal de que:

- Está no formato errado (push pode ser melhor que pull)
- Está respondendo pergunta que ninguém faz
- Tem dado bonito mas sem decisão acoplada

**Mitigação:** depois de 30 dias rodando, faça uma retrospectiva honesta. O que você abriu? O que ninguém abriu? Mate o que ninguém usa.

### Pegadinha 8. Senha vazada não dá pra revogar

Cifragem client-side com senha compartilhada via WhatsApp tem essa fraqueza. Se vazar, você precisa:

1. Trocar a senha
2. Re-cifrar todos os HTMLs
3. Re-publicar
4. Avisar todo mundo

Versus SSO/OAuth onde você revoga o usuário no painel.

**Mitigação:** rotacionar a senha em uma cadência (trimestral, semestral). E ter um plano de migração pra SSO quando o time crescer.

### Pegadinha 9. O agente IA "alucina" código que não existe

Modelos LLM às vezes inventam funções de biblioteca que não existem (`pandas.fancy_method()`). Especialmente em libs menos populares.

**Mitigação:** sempre rode o código antes de confiar. Erro `AttributeError` é alucinação típica.

### Pegadinha 10. Não documentar o porquê

Daqui a 6 meses você não vai lembrar por que cifrou os HTMLs em vez de usar Cloudflare. Vai parecer arbitrário.

**Mitigação:** documente decisões em um arquivo `DECISOES.md` no repo. Não precisa ser longo. Cada decisão: o que decidiu, o que descartou, por quê.

```markdown
## D-007: Cifragem AES vs Cloudflare Access
Data: 2026-04-15
Decisão: Cifragem AES-256-GCM client-side.
Descartado: Cloudflare Access (exige cartão), Netlify Pro ($19/mês).
Motivo: Audiência fechada (~10 pessoas), sem orçamento aprovado.
Revisar quando: time crescer para 30+ pessoas OU houver evento de vazamento.
```

---

## Anexo A. Checklist de setup (qualquer projeto)

### Setup inicial (1h)

- [ ] Python 3.12+ instalado
- [ ] Editor configurado (VSCode + extensões Python)
- [ ] Git instalado + autenticado no GitHub
- [ ] Pasta do projeto criada
- [ ] `.gitignore` com `.env`, `outputs/`, `__pycache__/`
- [ ] `.env` com placeholder das credenciais
- [ ] `requirements.txt` com deps essenciais

### Conexões (variável)

- [ ] Acesso ao banco confirmado (DBeaver/psql funcionando)
- [ ] Helper `db.py` criado e testado com query trivial
- [ ] Bot Slack criado, token capturado, bot adicionado nos canais
- [ ] (Se aplicável) OAuth Google configurado, token gerado, scope correto
- [ ] (Se aplicável) Token de API do CRM/ferramenta-X capturado

### Primeiro builder (2-4h)

- [ ] Query SQL escrita e validada manualmente
- [ ] Output formatado (markdown, HTML, ou texto)
- [ ] Script rodando local, output salvo em arquivo
- [ ] Output revisado com olho humano (faz sentido? casa com Metabase?)

### Distribuição (1h)

- [ ] Output enviado pro destino certo (Slack canal X, GitHub repo Y)
- [ ] Bot funcionando, mensagem postando, formatação OK
- [ ] (Se painel) HTML rendering correto, filtros funcionando

### Automação (1h)

- [ ] Script roda em modo não-interativo (sem prompts)
- [ ] `.bat` ou `.sh` agregador funciona
- [ ] Task Scheduler / cron configurado
- [ ] Teste manual de "esqueci de ligar o PC" (se Windows)
- [ ] Log redirecionado, fácil de auditar

### Resiliência (1h)

- [ ] Cada integração externa tem try/except + report da falha
- [ ] Mensagem `:warning:` no Slack quando algo cai
- [ ] Documentação curta de "o que checar quando quebra"

### Documentação (30min-1h)

- [ ] README explicando o que o projeto faz
- [ ] DECISOES.md com decisões arquiteturais importantes
- [ ] Glossário se vocabulário interno for específico

---

## Anexo B. Stack tecnológica recomendada (default)

Pra quem não quer pensar nas escolhas, comece com isso:

| Camada | Ferramenta | Por quê |
|---|---|---|
| Linguagem | Python 3.12+ | Curva suave, comunidade enorme, libs maduras |
| DB connector | psycopg2-binary (Postgres) | Padrão sólido |
| HTTP | urllib (stdlib) ou requests | Evite criar deps |
| Envs | python-dotenv | Padrão |
| Cifragem | cryptography | AES-256-GCM nativo |
| Versionamento | Git + GitHub | Padrão |
| Hospedagem estática | Netlify ou Vercel free | Auto-deploy do GitHub |
| Mensageria | Slack API (chat.postMessage) | Padrão corporativo |
| Cron | Task Scheduler (Win) / cron (Linux/Mac) | Local, free, suficiente |
| Editor | VSCode + Copilot/Claude | IA integrada |

**Você não precisa de:**

- Docker (até virar gargalo)
- Kubernetes (até virar gargalo)
- React/Vue (HTML+JS vanilla cobre 90% dos painéis)
- AWS Lambda / Cloud Run (Task Scheduler do seu PC cobre)
- Banco vetorial (até virar gargalo)
- Ferramenta de BI paga (Metabase Free + Postgres direto cobre)

Adicione complexidade quando o problema exigir, não como precaução.

---

## Anexo C. Como ler esse guia se você não programa

Se você está chegando do mundo de Produto, Operações, ou Negócios e não tem prática em Python/SQL, eu sugiro a seguinte ordem:

### Fase 1. Faça SQL ser fluente (2-3 semanas)

- Faça queries no banco da sua empresa (com permissão de leitura)
- Refaça métricas que hoje vêm de planilha
- Aprenda `JOIN`, `GROUP BY`, `WITH` (CTEs), funções de janela básicas

**Recurso:** o livro *SQL for Data Analysis* (Cathy Tanimura, O'Reilly) é o melhor recurso aplicado.

### Fase 2. Pegue o Claude / ChatGPT como copiloto (1 mês)

- Comece com tarefas pequenas: "escreve um script Python que conecta no Postgres, roda essa query, salva em CSV"
- Cole o erro de volta no chat quando der ruim
- Pergunte por que algo funciona, não só o que faz

A maturidade vem de **iterar com o copiloto**, não de aprender Python isoladamente.

### Fase 3. Construa um primeiro report seu (1-2 semanas)

- Escolha uma métrica que você publica manualmente toda semana
- Automatize o cálculo dela
- Mantenha o output manual em paralelo por 1 mês pra validar

Esse é o momento de virar a chave. Você sai de "consigo perguntar" pra "consigo construir".

### Fase 4. Comece a integrar (semanas em diante)

- Adicione Slack
- Adicione cron
- Adicione segunda fonte de dados
- Encadeie scripts

A esse ponto, você já é uma pessoa de Produto com superpoderes técnicos suficientes pra montar uma camada de observabilidade séria. Não vai ser bonito como o que um time de 5 engenheiros faria, mas vai existir, vai rodar, e vai gerar decisões.

---

## Anexo D. Princípios resumidos (impressão pra parede)

1. **Fato > Inferência.** Se você não consegue provar de uma query, é opinião.
2. **Numerador e denominador, sempre.** "5%" sem `X em Y` é ruído.
3. **Reaproveite credenciais.** Não crie OAuth nova quando já tem uma.
4. **Manual primeiro, automatizado depois.** A automação é prêmio.
5. **IA é copiloto, não motorista.** Você guarda o raciocínio.
6. **Push para urgência, Pull para análise.** Use o canal certo.
7. **1 report = 1 leitor + 1 decisão + 1 cadência.** Nada de dashboards genéricos.
8. **Mediana > Média** quando há outliers (quase sempre tem).
9. **Resiliência: caiu uma fonte, o resto roda + avisa.**
10. **Documente o porquê.** Daqui a 6 meses você não lembra.

---

## Fim

Esse guia foi escrito a partir da experiência real de uma pessoa de Produto montando, do zero, uma camada de observabilidade séria sobre operação de uma fintech. Não foi planejado: cresceu por demanda. Cada decisão veio de um problema concreto, não de uma especificação.

O grande aprendizado, no fim, é que **você precisa muito menos de tecnologia do que pensa**. O que falta na maioria dos times não é ferramenta, é disciplina de pergunta, vocabulário rigoroso e disposição pra construir o que ninguém ainda construiu.

Se esse material foi útil pra você, considere compartilhar. Se tiver crítica, dúvida ou correção, fica o convite pra abrir issue no repo.

Bom report.

*, Cadu Flora · Junho 2026*
