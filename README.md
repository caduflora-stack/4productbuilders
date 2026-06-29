# Engenharia de Reports e Painéis Corporativos com IA

> Um guia honesto sobre como uma pessoa de Produto pode construir, sozinha, uma camada de observabilidade séria sobre a operação, usando IA como copiloto.
>
> Por Cadu Flora (Head de Produto, Trix Investimentos) + Craudin (Claude)
>
> Junho 2026

---

## Sumário Executivo

Este guia é para você se:

- Trabalha com Produto, Operações, BI, RH, Marketing, ou qualquer área que precise transformar dado em decisão
- Já usou ferramentas como Metabase, Looker, ou planilhas do Sheets, mas sente que **falta o report do jeito que você queria, com a leitura que você faria**, e não só dado bruto sem interpretação
- Tem curiosidade sobre **como usar IA (Claude, ChatGPT, Cursor) de um jeito sério no seu trabalho**, e não como brinquedo de fim de semana
- Não é desenvolvedor experiente, mas topa abrir um editor de código e seguir um passo a passo

Em pouco mais de 3 meses, eu (Head de Produto, sem formação em engenharia de software) construí, sozinho, uma camada inteira de observabilidade da operação da minha empresa: 4 painéis vivos atualizados todo dia, 2 alertas automáticos no Slack, 1 report executivo semanal pro board, com integrações em banco de dados, Google Drive, Slack, ClickUp e Netlify. Custo de infraestrutura: zero.

A premissa central é simples:

> Você não precisa virar engenheiro de software. Precisa virar **um designer de sistemas pequenos**, com gosto pelo dado e disciplina pra distinguir fato de interpretação. A IA cuida do código. Você cuida do raciocínio sobre o negócio.

O que este guia oferece:

- **Parte I**: a filosofia (5 princípios que valem mais que qualquer código)
- **Parte II**: como pensar antes de codar (framework de decisão)
- **Parte III**: padrões de implementação que funcionam em qualquer contexto
- **Parte IV**: pegadinhas e armadilhas que eu paguei pra aprender
- **Anexo**: templates e checklist de setup

O que este guia **não** é: tutorial de Python, tutorial de SQL, tutorial de Slack API. Para isso, peça ao Claude/ChatGPT/Cursor. Aqui falamos sobre **o que** construir, **por que** e **como pensar**, não sobre sintaxe.

---

## Parte I. Filosofia

### Princípio 1. Fato é diferente de interpretação

A primeira métrica que tentei criar foi uma classificação automática de estágios de conversa entre cliente e atendente (algo como "intenção alta", "intenção média", "intenção baixa") usando padrões de texto sobre as mensagens. Funcionava, mas não era confiável: "quero saber mais" caía em "intenção alta", só que "não quero saber mais" também caía em "intenção alta" se eu esquecesse de tratar a negação. Era interpretação disfarçada de fato. Ruído com cara de sinal.

Substituí por uma métrica observável: **profundidade da conversa** (quantos turnos o cliente teve com o atendente). Nem todo cliente engajado fechou venda, mas todo cliente com 5+ turnos engajou de algum jeito. Isso é um fato, não uma interpretação.

**Regra prática:** antes de criar uma métrica, pergunte:

- *Se outra pessoa tivesse esse mesmo dado bruto, chegaria no mesmo número?*
- *Se chegasse, posso provar a partir de uma query SQL sem nenhuma interpretação subjetiva?*

Se a resposta for não, a métrica é uma opinião sua, não um fato do dado. Opiniões podem ter valor, mas precisam de validação humana caso a caso antes de virar decisão. O erro grave é publicar opinião com cara de fato. O leitor confia, age, e quando o resultado vier diferente do esperado, você perde credibilidade pra publicar qualquer outra coisa.

### Princípio 2. Vocabulário rigoroso, sempre

"As conversões caíram 15% essa semana." Em qualquer empresa de produto, essa frase pode significar três coisas completamente diferentes:

- Caiu o **número absoluto** de novos clientes
- Caiu a **taxa de conversão sobre o público abordado** (clientes / contatos)
- Caiu a **taxa de conversão sobre o público engajado** (clientes / pessoas que responderam)

São três métricas, não uma. Se você fala "conversões" sem dizer qual, gera ruído. E o pior: o leitor preenche o vácuo com a interpretação que mais sustenta a narrativa dele. Reunião vira disputa de leitura, não conversa sobre o negócio.

**Regra prática:** todo número aparece com numerador e denominador explícitos. "Conversão de 5,5%" vira "16 vendas em 290 contatos (5,5%)". É chato? É. Mas elimina 80% das discussões circulares em reunião de board.

### Princípio 3. Reaproveite antes de criar do zero

Quando precisei integrar com o Google Drive, tinha duas opções: criar uma credencial nova no Google Cloud (caminho do tutorial), ou pegar emprestado a credencial de um agente que eu já tinha rodando no meu PC, que também acessava o Drive. Reaproveitei.

Quando integrei com Slack, mesma decisão: usei o token que eu já tinha em outro script. Quando integrei com ClickUp, mesma coisa.

**Vantagens:**

- Menos credencial pra manter atualizada
- Menos lugar pra senha vazar
- Menos confusão ("qual era mesmo o token desse projeto?")

**Desvantagem:** se você desativa o projeto original, todos os projetos que dependiam da credencial quebram junto. É um custo aceitável até a coisa crescer. Só se preocupe com isso quando virar problema real, não como precaução antecipada.

### Princípio 4. Manual primeiro, automatizado depois

A tentação inicial é fazer tudo já automatizado, agendado, perfeito. **Não faça.** Comece bem manual:

1. Um script Python que roda quando você manda, e mostra o resultado na tela
2. Um arquivo único (`.bat` no Windows ou `.sh` no Mac/Linux) que junta vários comandos num só
3. Só **depois** que o resultado estiver consistente, decente e útil, agende pra rodar sozinho (Task Scheduler no Windows, cron no Mac/Linux)

O motivo: se você automatiza algo que ainda está mudando todo dia, vai passar mais tempo debugando a automação (por que parou? por que rodou duas vezes? por que faltou um campo?) do que aprendendo sobre o problema de negócio. A automação é o prêmio que você ganha quando o sistema já está bom. Não é pré-requisito pra começar.

### Princípio 5. Use a IA como copiloto, não como motorista

Claude, ChatGPT, Cursor e ferramentas equivalentes são espetaculares pra:

- Escrever o "código chato": conexões, leitura de arquivo, formatação, parsing
- Lembrar sintaxe de SQL/Python/API que você esqueceu ou nunca soube
- Sugerir abordagens alternativas pra um problema que você está travado
- Revisar código procurando bugs óbvios e propor melhorias

Mas eles **não são bons em**:

- Decidir qual métrica importa pro seu negócio
- Entender o vocabulário interno da sua empresa e o que cada coisa significa pros stakeholders
- Saber quando um número está "esquisito" e merece investigação humana
- Distinguir o que é fato observável vs o que é interpretação travestida

A divisão de trabalho saudável é simples: **você fica com o raciocínio sobre o negócio, a IA fica com a digitação do código**. Se você delegar o raciocínio também, vai construir uma coisa bonita mas vazia, que ninguém usa porque não responde uma pergunta de verdade.

---

## Parte II. Como pensar antes de codar

### Framework de decisão (5 perguntas)

Antes de começar a escrever código pra um novo report ou painel, responda essas 5 perguntas. Se você não consegue responder, **não comece a codar ainda**.

#### Pergunta 1. Quem é o leitor e o que ele faz com a informação?

Diferentes leitores precisam de diferentes formatos:

- **Board / C-level**: 1 página, números absolutos com contexto, leitura interpretativa pronta
- **Time tático**: detalhe operacional, breakdowns por dimensão, comparativos
- **Operação dia a dia**: alertas em tempo real, não relatório semanal

Se você não sabe quem vai ler, está construindo pra você mesmo. Pode até ser útil pra reflexão pessoal, mas não vai gerar decisão coletiva.

#### Pergunta 2. Qual decisão essa informação muda?

Se a resposta for "nenhuma, é só pra ter visibilidade", repense antes de construir.

Existe uma diferença grande entre **métrica de vaidade** (vai pro relatório, sobe ou desce, mas ninguém muda nada de comportamento por causa dela) e **métrica acionável** (quando o número muda, alguém faz algo diferente). "Usuários ativos total" é métrica de vaidade na maioria dos casos. "Usuários ativos no fluxo de onboarding que ainda não usaram a feature X" muda decisão (vou priorizar a comunicação dessa feature).

Regra prática: toda métrica do seu report precisa ter um par implícito do tipo "se subir = faço X, se cair = faço Y". Se você não consegue formular esse par, talvez essa métrica não devesse estar no report.

#### Pergunta 3. Quão confiável é a fonte do dado?

Existem basicamente 3 níveis de confiabilidade:

- **Alto:** dado direto do banco transacional da sua empresa (vendas registradas, cadastros aprovados, pagamentos processados). Você controla, você pode auditar
- **Médio:** dado vindo de sistemas externos que podem mudar formato sem te avisar (CRM, ferramenta de e-mail marketing, plataforma de atendimento, API de parceiro)
- **Baixo:** dado derivado de alguma interpretação algorítmica (análise de sentimento de mensagens, classificação automática de leads, recomendações)

Você pode (e vai) usar dado de qualquer um dos três níveis no seu report. A regra é: **o leitor precisa saber em qual nível cada métrica nasceu**. Métrica de nível baixo aparece com um aviso ao lado ("estimativa via classificação automática, validar amostra antes de decidir"). Métrica de nível alto pode aparecer sozinha. O que **nunca** se faz é apresentar dado de baixa confiança como se fosse alto. Isso é receita pra perder credibilidade quando o número falhar publicamente.

#### Pergunta 4. Qual a cadência certa?

A cadência certa não é "o mais frequente possível". É "o mais frequente que ainda muda decisão". Cada cadência tem seu uso:

- **Tempo real (alertas):** só pra coisas onde a ação humana precisa acontecer em minutos. Exemplo: fila de atendimento crítico, queda de sistema, fraude detectada
- **Diário:** acompanhamento operacional. Painel que o time abre de manhã pra entender o dia anterior
- **Semanal:** report executivo, leituras analíticas, retros. Esse é o nível mais comum
- **Mensal:** tendências e comparativos macro. Quase nunca operacional

Tudo em tempo real cansa o leitor e gera ansiedade. Tudo mensal é tarde demais pra qualquer correção de rota. Escolha a cadência conscientemente pra cada métrica, não por padrão.

#### Pergunta 5. O que acontece quando quebrar?

Toda integração quebra em algum momento. A VPN cai. A API muda. O formato dos dados muda. O banco enche. Um cron deixa de rodar porque o PC estava desligado. Não é "se" quebra, é "quando".

**Antes de automatizar qualquer coisa**, decida:

- Quem é avisado quando o sistema quebra? Por qual canal?
- O sistema continua rodando o que dá pra rodar, ou para tudo de uma vez quando uma parte falha?
- Quanto tempo leva pra alguém perceber que parou de funcionar?

A pior situação é a do **sistema silencioso que para**: continua "rodando", mas o report não chega mais ninguém percebe, e quando alguém percebe, está sem dado há 3 semanas. Pior que nunca ter feito. Sempre construa um aviso de quebra explícito.

### Armadilha comum: "vou construir um dashboard centralizado"

Quase todo mundo cai nessa armadilha na primeira tentativa. Quer um dashboard único, gigante, com tudo da operação, pra qualquer pessoa olhar e entender o estado da empresa.

**Não funciona. Razões:**

1. Audiências diferentes querem coisas diferentes (board quer 3 números absolutos, time operacional quer 30 detalhes)
2. Cadências diferentes (alerta urgente de queda de sistema vs leitura tranquila do report semanal) brigam pelo mesmo espaço visual
3. Dashboards genéricos viram cemitérios visuais: ninguém abre porque ninguém sente que aquilo é "pra ele"

**O padrão que funciona:** vários reports pequenos e específicos, cada um focado em **um leitor + uma decisão + uma cadência**.

No meu caso, tenho 4 painéis, 2 alertas diários e 1 report semanal. Cada um faz uma coisa específica pra uma pessoa específica. Ninguém abre todos. Cada pessoa abre o que precisa, e cada output serve uma decisão clara.

### Decidindo a arquitetura inicial

Pra qualquer sistema novo, duas decisões precedem o código.

**Decisão 1: Pull (relatório) ou Push (alerta)?**

- **Pull (puxado pelo leitor):** o usuário decide quando vai consumir, abrindo um painel, abrindo o e-mail do relatório semanal, etc.
- **Push (empurrado pelo sistema):** o sistema decide quando avisar, mandando uma mensagem no Slack, e-mail ou SMS

Critério: se a decisão depende de tempo de reação (algo está pegando fogo, precisa de ação em minutos), é Push. Se é uma leitura estratégica ou analítica feita com calma, é Pull.

**Decisão 2: Local ou hospedado?**

- **Local:** o script roda no seu próprio computador, e o output vai pra um lugar acessível (Slack, GitHub, Drive, e-mail). Ideal pra times pequenos onde quem opera é uma pessoa só
- **Hospedado:** o script roda num servidor que está sempre ligado. Precisa quando o resultado tem que sair mesmo com seu PC desligado, ou quando várias pessoas precisam disparar o script

**Recomendação:** comece local. É muito mais barato (de fato, gratuito), mais simples de debugar, e cobre a maioria dos casos. Quando virar gargalo (você sair de férias e o report deixar de sair, por exemplo), migre pra hospedado. Não otimize antes do tempo.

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

Princípio: **helpers** são pedaços reusáveis (conectar no banco, postar no Slack); **builders** combinam helpers pra gerar cada report específico; **automações** orquestram quando cada builder roda. Três camadas claras, cada uma com responsabilidade única. Isso vai parecer "engenharia demais" no começo, mas vira o que separa um projeto que sobrevive 6 meses de um projeto que vira spaghetti depois da terceira mudança.

---

## Parte III. Padrões de implementação

> Aviso: a partir daqui o conteúdo fica mais técnico. Se você não programa, leia mesmo assim, mas pula os blocos de código. O importante é entender os **padrões mentais** que se repetem em qualquer projeto desse tipo. Quando você for usar Claude/ChatGPT pra construir o seu, vai conseguir descrever o que quer porque já viu o esqueleto aqui.

### Padrão 1. Helper de conexão a banco

A primeira camada de qualquer sistema desses é uma função reusável de conexão ao banco. Em vez de ficar repetindo "abrir conexão, rodar query, fechar conexão" toda hora, você esconde isso num arquivo único (o "helper") e o resto do código chama `query("SELECT ...")` direto.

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

Toda função que conversa com sistema externo (banco, API, Drive, etc) precisa de 3 comportamentos juntos:

1. **Tentar fazer o que tem que fazer**
2. **Capturar a falha sem matar o programa inteiro**
3. **Reportar a falha por outro canal (Slack, log, e-mail)**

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

Esse padrão garante que **uma fonte caindo não derruba o report inteiro**. O leitor vê o que tem (a maior parte) e um aviso visível do que faltou (a parte quebrada). Isso é muito melhor que o report não sair, e muito melhor que sair sem ninguém perceber que faltou um pedaço.

### Padrão 4. Período "visual" diferente do período "real" da consulta

Esse padrão é sutil mas importante. Reports executivos costumam falar de "a semana" como segunda a sexta (5 dias úteis). Mas dados (cadastros, vendas, mensagens) **chegam no fim de semana também**, e você não quer perdê-los.

**Solução:** o **rótulo exibido** no report é segunda a sexta (porque é o vocabulário do leitor), mas a **consulta SQL por trás** cobre sábado a sábado (7 dias). Assim o leitor vê o que esperar ver, mas o dado é completo.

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

### Padrão 5. Proteção dos painéis quando há dado pessoal

Se seus painéis exibem **dado pessoal** (nome de cliente, telefone, e-mail, valores financeiros), publicar em URL pública é violação de LGPD (no Brasil) ou GDPR/HIPAA (em outras jurisdições). Mesmo dentro da empresa, "URL pública mas com link só pra gente" é uma proteção falsa: o link pode vazar por print, por encaminhamento, por buscador.

**Opções:**

| Opção | Custo | Complexidade | Quando usar |
|---|---|---|---|
| Cloudflare Access (SSO) | Free com cartão | Média | Time grande, controle por usuário |
| Netlify password Pro | US$ 19/mês | Baixa | Senha única, pouca gente |
| Cifragem client-side AES-256 | Zero | Média | Pouca gente, sem cartão disponível |
| Behind VPN | Depende | Alta | Você já tem VPN corporativa |

A opção **cifragem no próprio navegador** ("client-side") é subutilizada e merece atenção. O conceito é simples: o painel é publicado em uma URL pública, mas o conteúdo dentro do arquivo HTML está embaralhado com criptografia forte. Quando alguém abre, vê uma tela pedindo senha. Ao digitar, o próprio navegador desembaralha o conteúdo localmente, sem nunca mandar a senha pra lugar nenhum. O servidor que hospeda o painel não sabe nem o que está dentro do próprio arquivo.

Tem uma fraqueza séria: se a senha vaza, perde tudo até você trocar e republicar todos os arquivos. Mas pra uma audiência pequena (10 a 30 pessoas) que recebe a senha por WhatsApp do gestor da área, é uma proteção razoável a custo zero.

### Padrão 6. Múltiplos formatos de saída a partir de uma fonte única

Um padrão que economiza muito trabalho: a mesma rodada de consulta no banco gera 3 ou 4 formatos diferentes de saída, cada um adaptado ao seu canal.

```python
stats = compute_all_stats()         # dict consolidado

slack_msg = format_executive_slack(stats)   # curto, pra Slack/WhatsApp
md_doc = format_googledoc_md(stats)         # markdown pra Google Doc
html_print = render_html(md_doc)            # HTML pra imprimir como PDF
```

A função `compute_all_stats()` é a parte custosa do processo (faz várias consultas no banco). Os 3 formatadores são baratos. Esse desenho faz sentido porque o leitor da mensagem do Slack/WhatsApp (executivo do board, lendo rapidão) é diferente do leitor do documento semanal (peers do board, lendo com mais calma) e do leitor do PDF arquivado (você daqui a 6 meses tentando lembrar como a empresa estava).

### Padrão 7. Como agendar o script pra rodar sozinho

Existem duas ferramentas equivalentes, uma pra cada sistema operacional.

**No Windows: Agendador de Tarefas (Task Scheduler).**

1. `Win+R` > `taskschd.msc`
2. Criar Tarefa Básica
3. Trigger: diário/semanal no horário desejado
4. Ação: rodar `.bat`
5. ✅ "Executar quanto antes após inicialização agendada perdida" (importante se o PC fica desligado)

**No Linux/Mac: cron.**

```cron
10 9 * * * /home/user/projeto/automacoes/diario.sh >> /home/user/projeto/log.txt 2>&1
0 13 * * 5 /home/user/projeto/automacoes/semanal.sh >> /home/user/projeto/log.txt 2>&1
```

**Cuidados práticos (válidos pra ambos):**

- Use sempre **caminho completo** nos comandos. O agendador roda em um contexto diferente do seu terminal interativo, e atalhos que funcionam pra você podem não funcionar pra ele
- **Redirecione a saída do script pra um arquivo de log** (`>> log.txt 2>&1`). Se o script falhar silenciosamente no meio da madrugada, você quer poder abrir o log e ver o que aconteceu
- **Nunca coloque senhas hardcoded no script** que você vai versionar. Use variáveis de ambiente do sistema operacional. Senha em código vai pro Git, e Git vaza
- No Windows, adicione duas linhas no início do `.bat` pra evitar erro de acentos: `set PYTHONIOENCODING=utf-8` e `chcp 65001 >nul 2>&1`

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

### Pegadinha 1. O formato dos dados externos muda sem te avisar

"Schema" é a estrutura/formato dos dados (quais campos têm, com quais nomes, em qual ordem). Aconteceu comigo num intervalo de poucos dias num arquivo JSON que outra rotina gravava no Google Drive: a estrutura inteira mudou (campos foram renomeados, hierarquia diferente). Meu script seguiu rodando, achando que tudo estava ok, mas extraindo dado errado ou nulo.

**Mitigação:** toda função de parse tem `_normalize()` que detecta versão antes de extrair:

```python
def _normalize(raw):
    if 'metadata' in raw and 'total_open_n3' in raw['metadata']:
        return _parse_v1(raw)
    if 'total_open' in raw:
        return _parse_v2(raw)
    raise ValueError("Schema desconhecido")
```

Lição mais ampla: **não confie no formato de dados que você não controla**. Sistemas externos vão mudar sem te avisar. Sempre tenha caminhos alternativos no código pra acomodar mudanças.

### Pegadinha 2. Datas no fuso horário errado

A maioria dos bancos de dados (Postgres, MySQL, etc) armazena horários em UTC (o fuso de referência, equivalente a Londres). O Brasil está em UTC-3. Se você fizer uma consulta tipo "registros desde dia 22 de junho", sem especificar o fuso, o banco vai entender "desde dia 22 de junho à meia-noite UTC", que é equivalente a **dia 21 de junho às 21h pra você**. Resultado: o report da "semana" inclui 3 horas do domingo anterior, sem você perceber.

**Mitigação:**

```sql
WHERE created_at AT TIME ZONE 'America/Sao_Paulo' >= '2026-06-22'
```

Ou converta no Python antes de mandar a query.

### Pegadinha 3. Acentos e emojis quebrando no Windows

Você roda o script no Mac, tudo funciona. Roda no PC do colega no Windows, dá erro estranho do tipo `UnicodeEncodeError: 'charmap' codec can't encode character '✓'`. O culpado é o Windows continuar usando uma codificação antiga por padrão (cp1252) em vez do UTF-8 moderno.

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

### Pegadinha 4. Outliers (valores extremos) destroem médias

Quando você publica "tempo médio de resposta", a média pode ficar completamente distorcida por um ou dois registros absurdos: um cadastro de 2023 que reabriu hoje e o sistema marcou como "tempo de resposta = 18 meses", um cliente que esqueceu o ticket aberto e fechou 6 meses depois. A média explode, e o número que você publica deixa de representar a experiência real.

**Solução:** publique a **mediana** como métrica principal (o valor que está bem no meio quando você ordena tudo), e mostre a média como informação secundária com um aviso ao lado:

> SLA aprovação: **59h** mediana · 1.865h média *(inflada por outliers, use mediana)*

Direcione o leitor pra mediana, mas não esconda a média. Esconder vira suspeita de manipulação de número.

### Pegadinha 5. A régua de comparação muda silenciosamente

Você compara "essa semana com a semana passada". Mas e se a semana passada teve feriado no meio? Ou um bug em produção? Ou uma campanha de marketing pontual? Toda comparação 1 vs 1 carrega um pressuposto invisível: "as duas semanas são equivalentes em tudo, exceto no que estou medindo". Esse pressuposto raramente é verdade.

**Solução:** sempre que possível, compare contra duas réguas ao mesmo tempo: a **semana imediatamente anterior** e a **mesma semana do mês anterior** (ou outras réguas semelhantes). Se as duas concordam que a métrica caiu, é sinal real. Se discordam, provavelmente é evento pontual e você não deveria tomar decisão estrutural com base nessa semana.

### Pegadinha 6. Numerador e denominador escondidos

"Conversão de 5,5%" é informação incompleta. Pode ser 1 em 18 (1 venda em 18 contatos) ou 100 em 1.800 (100 vendas em 1.800 contatos). O percentual é o mesmo, mas a robustez estatística é completamente diferente: o primeiro pode oscilar 100% na próxima semana e isso seria normal; o segundo dificilmente vai oscilar 30%.

**Solução:** publique sempre o número absoluto junto com o percentual, no formato `X em Y (X/Y%)`. Exemplo: "16 vendas em 290 contatos (5,5%)". O leitor olha e já entende a base sobre a qual o percentual foi calculado.

### Pegadinha 7. Painel que ninguém abre

Construiu o painel. Apresentou na reunião. Todo mundo achou legal. Passa o mês e você descobre que ninguém abriu mais, nem você. Esse é o sinal mais comum de fracasso silencioso de um report.

Quando acontece, é sintoma de uma de três coisas:

- Está no formato errado (deveria ser um alerta no Slack, não um link pra clicar)
- Está respondendo uma pergunta que ninguém faz no dia a dia
- Tem dado bonito mas que não muda nenhuma decisão real

**Solução:** depois de 30 dias rodando, faça uma retrospectiva honesta. Quais painéis você abriu nesse mês? Quais nunca abriu? Quais o time abriu? Mate sem dó o que ninguém está usando. Painel morto polui mais do que ajuda, porque dilui a credibilidade do painel vivo ao lado dele.

### Pegadinha 8. Senha compartilhada não tem como revogar individualmente

Quando você usa uma senha única compartilhada por WhatsApp pra proteger os painéis (Padrão 5 da Parte III), tem uma fragilidade: se um dos usuários vaza, sai da empresa ou simplesmente perde o celular, você não consegue "tirar o acesso dele" sozinho. Pra revogar de fato, precisa:

1. Trocar a senha
2. Re-criptografar todos os painéis com a senha nova
3. Republicar
4. Avisar todo mundo da senha nova

Sistemas com login individual (SSO, OAuth, conta de e-mail) não têm esse problema: você desliga só o usuário que saiu.

**Solução:** estabeleça uma cadência de rotação da senha mesmo sem incidente (trimestral, por exemplo) pra criar o hábito de fazer essa operação. E quando o time crescer pra mais de ~30 pessoas, planeje a migração pra um sistema de login individual.

### Pegadinha 9. A IA inventa código que parece real mas não existe

Modelos de IA (Claude, ChatGPT, Cursor) às vezes "alucinam": geram código que parece plausível mas que usa funções de biblioteca que simplesmente não existem (um método inventado, uma função com um parâmetro que não existe). Isso é mais comum em bibliotecas menos famosas ou em features muito recentes.

**Solução:** sempre rode o código antes de confiar nele. Não pegue um pedaço de código sugerido e publique direto. Se rodar e der erro do tipo "AttributeError" ou "function does not exist", provavelmente é alucinação. Pergunte de novo, mostre o erro pra IA, e ela costuma corrigir. Não conhecer a biblioteca em si não te impede de validar: o computador valida pra você na hora de rodar.

### Pegadinha 10. Não documentar o "porquê" das decisões

Daqui a 6 meses, você abre o projeto e não lembra mais por que escolheu criptografar os painéis em vez de usar uma ferramenta corporativa. Vai parecer uma decisão arbitrária, e você (ou outro PM que herdar) pode acabar gastando tempo refazendo do zero, sem perceber que você já tinha avaliado a alternativa.

**Solução:** mantenha um arquivo simples, geralmente chamado `DECISOES.md` (ou ADRs, "Architecture Decision Records", no jargão técnico), com as decisões importantes do projeto. Não precisa ser longo. Cada decisão precisa de quatro coisas: o que foi decidido, o que foi descartado, por que, e quando reabrir a discussão.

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

## Anexo C. Como ler esse guia se você nunca programou

Se você está chegando do mundo de Produto, Operações, Negócios, Marketing, RH ou qualquer área que não inclui escrever código, e ainda assim quer construir essa camada de observabilidade, eu sugiro essa sequência de aprendizado:

### Fase 1. Vire fluente em SQL (2 a 3 semanas)

SQL é a linguagem pra falar com bancos de dados. É a fundação de tudo: sem ela, você fica refém de quem extrai os dados pra você.

- Peça acesso de leitura no banco da sua empresa (acesso só pra consultar, não pra mudar nada)
- Refaça em SQL as métricas que hoje você puxa de planilha
- Aprenda os comandos essenciais: `SELECT`, `WHERE`, `JOIN`, `GROUP BY`, `WITH` (CTEs) e funções de janela básicas

**Recurso recomendado:** o livro *SQL for Data Analysis* (Cathy Tanimura, O'Reilly) é o melhor pra esse propósito. Curso prático, exemplos aplicados, sem teoria desnecessária.

### Fase 2. Adote uma IA como copiloto pra escrever código (1 mês)

Escolha uma (Claude, ChatGPT, Cursor) e use ativamente todo dia. A ideia não é aprender Python sozinho na marra; a ideia é aprender a **conversar com a IA pra construir software**.

- Comece com tarefas pequenas: "escreve um script Python que conecta no banco da minha empresa, roda essa consulta SQL, e salva o resultado em planilha"
- Quando der erro, cole o erro de volta na conversa
- Sempre pergunte "por que isso funciona?", não só "como faço?"

A maturidade técnica vem de **iterar com o copiloto** muitas vezes, não de tentar aprender programação isoladamente. Hoje, em 2026, esse é o caminho mais rápido pra um não-dev virar útil tecnicamente.

### Fase 3. Construa o seu primeiro report do zero (1 a 2 semanas)

- Escolha uma métrica que você publica manualmente toda semana, em planilha ou apresentação
- Use o que aprendeu nas fases 1 e 2 pra automatizar o cálculo dessa métrica
- Mantenha o cálculo manual rodando em paralelo durante 1 mês inteiro, e compare. Quando os dois resultados baterem todas as semanas, você pode confiar no automatizado e abandonar o manual

Esse é o momento de virar a chave. Você sai de "consigo perguntar pra alguém" pra "consigo construir eu mesmo".

### Fase 4. Conecte tudo e amplie (semanas em diante)

A partir daqui, é incremental:

- Adicione integração com Slack pra avisos automáticos
- Agende o script pra rodar sozinho com cron ou Task Scheduler
- Adicione uma segunda fonte de dado (Google Drive, CRM, planilha)
- Encadeie scripts pra que o output de um vire input de outro

Nesse ponto, você já não é mais "uma pessoa de Produto que sonha em programar". Você é uma pessoa de Produto com autonomia técnica suficiente pra montar a própria camada de observabilidade. O resultado não vai ser tão bonito quanto o que um time de 5 engenheiros entregaria. Mas vai **existir**, vai **rodar** e vai **gerar decisões reais**. Isso é o que importa.

---

## Anexo D. Os 10 princípios resumidos (pra imprimir e colar na parede)

1. **Fato é diferente de interpretação.** Se você não consegue provar a partir de uma consulta SQL crua, é opinião sua, não fato do dado.
2. **Numerador e denominador, sempre.** Um "5%" sem o `X em Y` ao lado é ruído.
3. **Reaproveite credenciais e código.** Não recria do zero o que já existe e funciona no seu ambiente.
4. **Manual primeiro, automatizado depois.** Automação é prêmio, não pré-requisito.
5. **A IA é copiloto, não motorista.** Você fica com o raciocínio sobre o negócio.
6. **Push pra urgência, Pull pra análise.** Cada cadência tem seu canal certo.
7. **1 report = 1 leitor + 1 decisão + 1 cadência.** Nada de dashboards centralizados genéricos.
8. **Mediana é melhor que média** quando há valores extremos (quase sempre há).
9. **Resiliência:** quando uma fonte cai, o resto continua rodando e avisa explicitamente o que faltou.
10. **Documente o porquê das decisões.** Daqui a 6 meses, você (ou outra pessoa) não vai lembrar.

---

## Fim

Esse guia foi escrito a partir de uma experiência real: uma pessoa de Produto, sem formação em engenharia, montando do zero uma camada de observabilidade séria sobre a operação de uma fintech. Nada disso foi planejado em uma especificação inicial. Cresceu por demanda: a cada problema concreto, uma camada nova. A cada camada nova, uma decisão arquitetural pequena.

O aprendizado mais importante, lá no fim, é que **você precisa de muito menos tecnologia do que pensa**. O que falta na maioria dos times não é ferramenta, é a disciplina de fazer perguntas certas, o vocabulário rigoroso pra falar de dado sem ambiguidade, e a disposição pra construir o que ainda ninguém na sua empresa construiu.

Em 2026, com as IAs disponíveis hoje, esse caminho ficou drasticamente mais curto. O que antes exigia 2 anos de formação técnica agora cabe em 3 meses de iteração com um copiloto. A barreira de entrada caiu. A barreira de **decisão** (sobre o que importa) continua exatamente onde sempre esteve, e é nessa fronteira que a sua experiência de Produto vira diferencial real.

Se esse material foi útil, compartilhe. Se tiver crítica, dúvida ou correção, abra uma issue no repositório do GitHub.

Bom report.

*Cadu Flora · Junho 2026*
