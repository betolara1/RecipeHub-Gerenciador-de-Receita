<div align="center">

# 🍲 RecipeHub

**App de receitas para desktop e Android, feito em Python com KivyMD e SQLite. Funciona offline.**

[![CI RecipeHub](https://github.com/betolara1/RecipeHub-Gerenciador-de-Receita/actions/workflows/ci.yml/badge.svg)](https://github.com/betolara1/RecipeHub-Gerenciador-de-Receita/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Kivy](https://img.shields.io/badge/KivyMD-191A1B?style=flat-square&logo=kivy&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

</div>

---

## 📌 Sobre o projeto

O **RecipeHub** troca o caderno de receitas por um app que roda **sem internet**: as receitas ficam num banco SQLite no próprio aparelho, organizadas em 10 categorias, com interface Material Design.

> 💛 **Meu primeiro projeto em Python** (dez/2021 a mar/2022). Em 2026 voltei a ele para adicionar testes automatizados, CI no GitHub Actions e Docker, mantendo o código original como registro da minha evolução.

---

## 📸 Demonstração

| Tela inicial | Cadastro de receita |
|---|---|
| <img src="images/inicio.png" width="300" /> | <img src="images/cadastro.png" width="300" /> |

---

## ✨ Funcionalidades

- **10 categorias:** bebidas, doces, carnes, lanches, massas, peixes, especiais, saladas, sobremesas e sopas.
- **CRUD completo:** adicionar, ver, editar e excluir receitas (nome, descrição, ingredientes e modo de preparo).
- **Abas por categoria** com a lista das receitas.
- **Temas de cor** salvos entre uma sessão e outra.
- **Português e inglês**, com troca de idioma nas configurações.
- **100% offline**, com SQLite local.

---

## 🏗️ Arquitetura

```mermaid
graph LR
    U([Usuário]) --> UI[Telas KivyMD<br/>abas · formulários · opções]
    UI --> APP[main.py<br/>classe Aplicativo]
    APP <-->|SQL| DB[(SQLite<br/>1 tabela por categoria + config)]
```

| Decisão | Por quê |
|---|---|
| **KivyMD** | Uma única base de código para desktop e Android, com componentes Material |
| **SQLite local** | Funciona sem internet e sem servidor |
| **Tabela de configuração** | Guarda o tema e o idioma escolhidos |

---

## 🛠️ Tecnologias

| Camada | Tecnologia |
|---|---|
| Linguagem | Python |
| Interface | Kivy 2.3 · KivyMD |
| Banco | SQLite |
| Testes | Pytest |
| CI / Infra | GitHub Actions (flake8 + pytest) · Docker |

---

## 🚀 Como executar

```bash
git clone https://github.com/betolara1/RecipeHub-Gerenciador-de-Receita.git
cd RecipeHub-Gerenciador-de-Receita
python -m venv venv
venv\Scripts\activate          # Linux/macOS: source venv/bin/activate
pip install -r requirements.txt
python main.py
```

---

## 🧪 Testes e CI

5 testes com **Pytest**: criação das tabelas, número de categorias iniciais, inserção no banco, cores do tema e idioma inicial. Os testes usam um banco temporário, sem tocar no banco do app.

```bash
pytest tests/ -v

# ou isolado no Docker
docker build -t recipehub .
docker run --rm recipehub pytest tests/
```

A cada push e pull request o **GitHub Actions** roda o lint (flake8) e os testes.

---

## 📂 Estrutura

```
├── main.py              # telas, navegação e acesso ao banco
├── recipeDB.db          # banco SQLite de exemplo
├── tests/test_main.py   # testes Pytest
├── images/              # prints
├── Dockerfile           # ambiente de testes
└── .github/workflows/   # CI
```

---

## 🗺️ O que eu faria diferente hoje

Olhando para o meu primeiro código, estes são os pontos que eu refatoraria:

- [ ] **Uma tabela `receitas` com coluna `categoria`**, em vez de uma tabela por categoria
- [ ] **Consultas parametrizadas** em todos os comandos SQL (hoje algumas concatenam strings)
- [ ] Separar o `main.py` em telas, repositório e serviços
- [ ] Gerar o APK com Buildozer e publicar como release

---

## 👨‍💻 Autor

**Roberto Kantovitz Lara**, desenvolvedor Java Full Stack
[LinkedIn](https://www.linkedin.com/in/robertokantovitzlara) · [GitHub](https://github.com/betolara1)

Distribuído sob a licença [MIT](LICENSE).
