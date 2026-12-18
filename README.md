# Gerador de Cardápio

![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-3.0.3-000000?logo=flask&logoColor=white)
![Pillow](https://img.shields.io/badge/Pillow-10.3.0-4B8BBE)
![Docker](https://img.shields.io/badge/Docker-compose.yaml-2496ED?logo=docker&logoColor=white)

Aplicação web em Flask que transforma texto de cardápio semanal em imagens PNG (`1236x1600`) prontas para envio e impressão. Foi feita para automatizar a montagem visual de múltiplos cardápios na mesma semana (como Integral, Parcial e cardápios individuais) sem precisar editar artes manualmente.

O parser (`parser.py`) lê o texto em formato Markdown simples, separa cada cardápio por dia da semana e refeição e passa os dados para o gerador em Pillow (`image_generator.py`), que posiciona logo, fontes locais (`static/fonts/`), grade colorida e avisos padrão.

## Sumário

- [Demonstração](#demonstração)
- [Pré-requisitos](#pré-requisitos)
- [Instalação e execução](#instalação-e-execução)
- [Uso](#uso)
- [Estrutura do projeto](#estrutura-do-projeto)

## Demonstração

Exemplo gerado e salvo em `static/output/integral_v2.png`:

![Exemplo de cardápio integral gerado](static/output/integral_v2.png)

## Pré-requisitos

- Python 3.11 ou superior (para execução local)
- Docker e Docker Compose (para execução em container)

Dependências Python declaradas em `requirements.txt`: `Flask==3.0.3`, `Pillow==10.3.0` e `gunicorn==22.0.0`.

## Instalação e execução

### Local com Python

1. Clone o repositório e entre na pasta:

```bash
git clone https://github.com/leostuker/gerador_cardapio.git
cd gerador_cardapio
```

2. Crie um ambiente virtual e instale as dependências:

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

3. Suba o servidor de desenvolvimento:

```bash
python app.py
```

Acesse `http://localhost:5000`.

### Com Docker

1. Clone o repositório e suba o container:

```bash
git clone https://github.com/leostuker/gerador_cardapio.git
cd gerador_cardapio
docker compose up -d --build
```

O `compose.yaml` expõe a aplicação na porta `1519` (mapeada para `5000` no container) usando Gunicorn com 4 workers e monta `./static/output` como volume. Acesse `http://localhost:1519`.

## Uso

1. Abra a página inicial (`/`). O campo de período já vem preenchido automaticamente com a próxima segunda a sexta-feira (`SEMANA DE ...`).
2. Cole o texto do cardápio no formato aceito pelo `parser.py`:

```markdown
**Cardápio Integral**

**Segunda-feira**

Lanche
* Leite com chocolate
* Biscoito de Leite
* Fruta

Almoço
* Arroz
* Lentilha
* Salada
* Fruta
```

3. Envie o formulário. As imagens antigas em `static/output/` são limpas e cada bloco `Cardápio ...` gera um PNG próprio, exibido na tela de resultado com link de download via `/download/<filename>`.

Para gerar imagens direto via terminal usando os dados de exemplo:

```bash
python run_local.py
```

## Estrutura do projeto

```text
gerador_cardapio/
├── app.py
├── parser.py
├── image_generator.py
├── run_local.py
├── test_gen.py
├── check_img.py
├── download_fonts.py
├── requirements.txt
├── Dockerfile
├── compose.yaml
├── templates/
│   ├── index.html
│   └── result.html
└── static/
    ├── fonts/
    ├── logo.png
    └── output/
```
