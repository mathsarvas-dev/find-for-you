# Find for You

Ferramenta que eu criei para procurar vaga. Eu descrevo minha experiência uma vez, o sistema transforma isso em embeddings, busca vagas em várias fontes, mostra as que mais combinam comigo e me ajuda a montar a candidatura. Quem envia é sempre eu.

![Find for You: vagas com nota, vaga aberta com a análise da IA, perfil e candidaturas](img/find-for-you.gif)

> Este repositório público tem **só a documentação**. O código-fonte é privado. As telas usam uma pessoa, empresas e vagas inventadas.

> **English summary.** Find for You is a job-search tool I built around a vectorized profile of my own experience. It collects jobs from 10 applicant tracking systems and 4 public feeds, filters them in SQL and scores each one with local multilingual embeddings (bge-m3, pgvector) plus explicit factors such as seniority, years and skills. The score never comes from an LLM. When I ask, the LLM explains a match and lists what is missing, and a validator rejects any sentence that cannot be traced back to the profile. Stack: Python, FastAPI, SQLAlchemy, PostgreSQL with pgvector, Next.js and TypeScript. The source code is private.

Feito por Matheus Mosconi Sarvas: [LinkedIn](https://www.linkedin.com/in/matheus-mosconi-sarvas/) · [portfólio](https://mathsarvas-dev.github.io/mathsarvas-dev/)

---

## De onde surgiu a ideia

Eu estava procurando vaga e gastava mais tempo lendo anúncio que não servia do que me candidatando. Muitos dos meus projetos nascem assim, de alguma coisa chata do meu dia a dia que dá para facilitar.

## Que problema resolve

Procurar vaga, ainda mais fora do Brasil, dá muito trabalho: abrir dezenas de páginas de carreira, ler descrições longas, adaptar o currículo para cada país e lembrar o que já enviei.

Busca por palavra-chave também erra bastante. Ela não percebe que "desenvolvedor full stack" e "software engineer, TypeScript" são quase a mesma vaga, e não entende "sem presencial".

## Objetivo

- Ler por mim as vagas que chegam e mostrar primeiro as que combinam.
- Explicar a nota, para eu poder discordar dela.
- Ajudar a preparar a candidatura **sem inventar nada** sobre mim.
- Custar perto de zero para rodar.

---

## Telas

### Recomendações com nota

Cada vaga chega com uma nota de 0 a 100. Dá para descrever o que procuro em uma frase, e ela vira filtros que posso editar.

![Lista de vagas recomendadas, cada uma com a nota](img/vagas.webp)

### Vaga aberta, com a análise da IA

À esquerda ficam os fatores que formam a nota. Embaixo, a análise que a IA escreve quando eu peço: justificativa, pontos fortes e lacunas. A análise não muda a nota.

![Vaga aberta com os fatores da nota, a justificativa da IA, pontos fortes e lacunas](img/analise.webp)

### Perfil preenchido

O currículo vira um perfil estruturado, que eu reviso antes de qualquer coisa ser vetorizada.

![Perfil preenchido com resumo, experiências, formação e competências](img/perfil.webp)

### Candidaturas

![Quadro de candidaturas por etapa: salva, preparando, aplicada, entrevista e oferta](img/candidaturas.webp)

---

## Como funciona

```
web (Next.js) ──▶ api (FastAPI) ──▶ PostgreSQL 16 + pgvector
                                         ▲
                  worker (Python) ───────┘
                    ├─▶ LLM (Groq, atrás de uma interface que dá para trocar)
                    └─▶ bge-m3 local (embeddings de 1024 dimensões)
```

| Parte | O que faz |
|---|---|
| `web` | Interface: início, vagas, candidaturas, perfil e ajustes |
| `api` | Regras de negócio, contas e sessões |
| `worker` | Tarefas em segundo plano: coleta, descoberta de empresas, embeddings e notas |
| `rumo_core` | Código compartilhado. O nome interno do projeto é Rumo |

### Perfil e embeddings

Eu envio o currículo (PDF ou DOCX), o texto é lido localmente e uma IA devolve um JSON validado por schema: dados básicos, resumo, experiências, formação, habilidades, idiomas, projetos e notas. Nada é vetorizado antes de eu revisar e confirmar.

Depois vem uma entrevista curta, com uma pergunta por vez, sobre o que ficou faltando, como uma conquista sem número ou um período sem descrição. Cada resposta vira uma sugestão de alteração que eu aceito ou ajusto.

O perfil é dividido em trechos, um por experiência, formação, projeto e assim por diante, e cada trecho tem um hash. Quando o perfil muda, só os trechos alterados são vetorizados de novo. Cada confirmação cria uma nova versão do perfil.

Os embeddings usam o **BAAI/bge-m3**, que é multilíngue, rodando localmente com sentence-transformers. A versão do modelo fica salva junto de cada vetor.

### Coleta de vagas

- **ATS:** Greenhouse, Lever, Ashby, SmartRecruiters, Breezy, Recruitee, Personio, Teamtailor, BambooHR e Pinpoint
- **Feeds públicos:** Remotive, RemoteOK, Arbeitnow e Himalayas
- **Páginas de carreira** com dados estruturados (JSON-LD) e importação por link

Alguns cuidados que tomei:

- LinkedIn e Indeed não são coletados automaticamente, porque os termos de uso proíbem. Para eles só existe importação por link.
- As requisições passam por um cliente HTTP próprio: só http e https nas portas 80 e 443, só endereços públicos, redirecionamento apenas dentro do mesmo domínio, limite de tamanho e de tempo, intervalo mínimo por host e leitura do `robots.txt`.
- Se uma fonte falha, as outras continuam, e a coleta tenta de novo com espera crescente.
- O conteúdo bruto de cada vaga fica guardado, então dá para reprocessar sem coletar de novo. Vagas repetidas são unificadas.

### Como a nota é formada

1. **Filtros no SQL:** país, modelo de trabalho, salário, senioridade, idioma e departamento. A vaga que não passa é guardada só como um registro mínimo e nunca chega à IA.
2. **Nota:** média ponderada da similaridade entre os vetores da vaga e do perfil com fatores que dão para conferir: senioridade, anos de experiência, competências, local, salário e idioma. Se a vaga não informa um dado, o fator sai da conta e o peso vai para os outros, em vez de virar punição.
3. **Análise por IA:** só quando eu clico. Explica a vaga e lista as lacunas.

Restrições como "sem presencial" viram filtro no SQL. Só o gosto que sobra vira consulta vetorial, porque embeddings erram com negação.

### Candidatura

Para uma vaga, o sistema extrai os requisitos, escolhe no perfil o que é mais relevante, reescreve no idioma da vaga e gera o PDF.

A regra principal é não inventar nada. Cada frase gerada aponta para o item do perfil de onde veio, e um validador rejeita a frase se ela:

- cita um item que não existe naquela versão do perfil;
- traz número, data ou mês que não está no item citado;
- usa um termo técnico ou nome próprio que não está no perfil;
- traz e-mail, link ou telefone que não é da pessoa;
- afirma anos de experiência ou nível sem base no perfil.

---

## Decisões e por quê

| Decisão | Por quê | O que abri mão |
|---|---|---|
| A nota não vem do LLM | No começo a IA dava a nota. Custava cota, demorava e não dava para explicar direito. Com uma conta, a mesma vaga recebe sempre a mesma nota | A conta entende menos nuance, então a análise por IA continua disponível sob demanda |
| Embeddings locais | Custo zero, e o perfil não sai da máquina para ser vetorizado | É mais lento em CPU: cerca de 0,4 texto por segundo no pior caso que medi |
| Filtro no SQL antes de tudo | É barato, previsível e fácil de testar | Exige normalizar bem os dados de cada fonte |
| PostgreSQL com pgvector | Vetores e dados no mesmo banco, com uma consulta só e um backup só | Um banco vetorial dedicado escalaria mais, e eu não preciso disso |
| Validador sem IA | Uma IA conferindo outra IA erra junto. Regras dão para testar | Às vezes rejeita uma frase verdadeira |
| Toda resposta do LLM passa por schema | Se vier inválida, tenta mais uma vez. Se falhar, nada é gravado como válido | Uma chamada a mais em alguns casos |
| `user_id` em tudo desde o início | Comecei sozinho, mas não quis refazer o banco quando outras pessoas entrassem. Hoje já tem conta e login | Um pouco mais de trabalho em cada consulta |

## Qualidade

Mais de 1.600 testes em Python e 900 na interface. As respostas reais de cada fonte ficam salvas, então os testes dos conectores não usam a internet, e o LLM é simulado. Existe também uma tela em que eu marco vagas como boas ou ruins para medir quantas das 10 primeiras eram boas (precision@10).

## Stack

Python 3.12 · FastAPI · SQLAlchemy 2 · Alembic · Pydantic · PostgreSQL 16 com pgvector · sentence-transformers (bge-m3) · WeasyPrint · Next.js · TypeScript · Vitest · Docker Compose · Groq

## Situação

Projeto pessoal em desenvolvimento. Já funcionam perfil, entrevista, coleta, nota, filtros por conversa, análise por IA, candidaturas, sugestões para o LinkedIn e contas de usuário. A interface está em português e inglês.
