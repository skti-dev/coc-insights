# CoC Insights

Assistente de Clash of Clans: você pergunta (e, se quiser, envia o print de uma vila) e recebe informações e estratégias de ataque.

![Python 3.10+](https://img.shields.io/badge/Python-3.10+-3776ab?logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-interface-ff4b4b?logo=streamlit&logoColor=white)
![LangChain 0.3](https://img.shields.io/badge/LangChain-0.3-1c3c3c?logo=langchain&logoColor=white)
[![Licença MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-blue)](LICENSE)

![Chat respondendo como atacar a vila do print enviado](docs/images/ataque.png)

[Ver outros projetos no hub](https://skti-dev.github.io/portfolio-vue-3/)

## Sobre

Chat em Streamlit para jogadores de Clash of Clans, com LangChain, modelos da OpenAI e uma base montada por web scraping. Roda na sua máquina e precisa de uma chave da API da OpenAI (o uso é cobrado pela OpenAI).

| Facilidade de uso | Status |
|---|---|
| Roda com uma chave | Funcional |

## Funcionalidades

- Classifica cada pergunta (ataque, centro de vila, atualizações ou outro assunto) e a envia para uma chain específica.
- Analisa o print de uma vila (até 2 MB) para montar a estratégia.
- Responde sobre atualizações e eventos lendo o blog oficial do jogo.
- Recusa perguntas fora do tema.
- Mostra a resposta em streaming.
- Guarda o histórico por nome de jogador em SQLite, com botão para limpar.
- Páginas de avisos e de referências das fontes usadas.

## Imagens

| Dano de uma tropa | Últimas notícias |
|---|---|
| ![Resposta sobre o dano de uma arqueira no CV 9](docs/images/vila.png) | ![Lista das notícias recentes do jogo](docs/images/noticias.png) |
| **Pergunta fora do tema** | **Referências** |
| ![Assistente recusando uma receita de bolo](docs/images/fora-do-tema.png) | ![Página com as fontes usadas no scraping](docs/images/referencias.png) |
| **Avisos** | **Traces no LangSmith** |
| ![Página de avisos importantes](docs/images/avisos.png) | ![Trace de uma pergunta no LangSmith](docs/images/langsmith.png) |
| **Histórico no SQLite** | |
| ![Tabela de mensagens do histórico](docs/images/historico.png) | |

## Como usar

### Rodar localmente

Requisitos: [Python](https://www.python.org/) 3.10 ou mais novo, pip e uma [chave da API da OpenAI](https://platform.openai.com/api-keys).

```bash
git clone https://github.com/skti-dev/coc-insights.git
cd coc-insights
python -m venv .venv
source .venv/bin/activate   # no Windows: .venv\Scripts\activate
pip install -r requirements.txt

cp env-example.txt .env     # preencha OPENAI_API_KEY

# gera a base de dados em data/ (rode a partir da raiz)
python scripts/army_buildings.py
python scripts/army.py
python scripts/defenses.py

streamlit run Home.py
```

Abra http://localhost:8501.

As versões das dependências ficam fixas em `requirements.txt`. Para os testes e o lint, instale também `requirements-dev.txt` e rode `pytest`.

| Comando | O que faz |
|---|---|
| `python scripts/army_buildings.py` | Coleta os dados das construções do exército |
| `python scripts/army.py` | Coleta tropas, heróis e feitiços |
| `python scripts/defenses.py` | Coleta as defesas |
| `streamlit run Home.py` | Inicia o chat |
| `pytest` | Roda os testes (precisa de `requirements-dev.txt`) |

## Configuração

```bash
cp env-example.txt .env
```

| Variável | Obrigatória | Para que serve |
|---|---|---|
| `OPENAI_API_KEY` | Sim | Acesso aos modelos `gpt-4o` e `gpt-4o-mini` |
| `STREAMLIT_SERVER_MAX_UPLOAD_SIZE` | Não | Limite de upload do Streamlit, em MB (padrão: 2) |
| `LANGSMITH_TRACING` | Não | `true` envia os traces ao LangSmith |
| `LANGSMITH_ENDPOINT` | Não | Endpoint da API do LangSmith |
| `LANGSMITH_API_KEY` | Não | Chave do LangSmith |
| `LANGSMITH_PROJECT` | Não | Nome do projeto no LangSmith |

## Stack

- [Streamlit](https://streamlit.io/)
- [LangChain](https://www.langchain.com/) com modelos da [OpenAI](https://openai.com/)
- SQLite (histórico)
- BeautifulSoup (scraping) e Pillow (imagens)

## Estrutura

```
Home.py        # chat principal
pages/         # avisos e referências
chains/        # classificação da pergunta e chains de resposta
utils/         # banco, análise de imagem, validação, logs e interface
services/      # cache e sessão
config/        # configurações lidas do .env
constants/     # constantes do app
models/        # modelos de domínio
exceptions/    # exceções do app
scripts/       # scraping que gera a base em data/
tests/         # testes com pytest
```

## Créditos e avisos

- Dados do jogo: [Clash of Clans Fandom Wiki](https://clashofclans.fandom.com), sob os termos de uso da fonte; notícias: [blog oficial do Clash of Clans](https://supercell.com/en/games/clashofclans/pt/blog/).
- Este é um projeto de fã, sem fins comerciais, e **não é afiliado, endossado, patrocinado ou aprovado pela Supercell**. Clash of Clans e todos os nomes, imagens e marcas relacionados são propriedade da Supercell. Veja a [Política de Conteúdo de Fãs da Supercell](https://supercell.com/en/fan-content-policy/).
- As respostas são geradas por IA e podem conter erros.

## Licença

Código sob a licença MIT. Veja [`LICENSE`](LICENSE). Marcas, imagens e dados do jogo não são cobertos por essa licença.

---

Feito por [Augusto Seabra](https://github.com/skti-dev) · parte do [hub de projetos](https://skti-dev.github.io/portfolio-vue-3/)
