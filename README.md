# Insurance

### Sistema Web para Análise de Dados de Seguros

Projeto acadêmico desenvolvido em Python, com o objetivo de construir uma aplicação web interativa para análise, consulta e visualização de dados relacionados a seguros de saúde.

O desenvolvimento será realizado de forma incremental, utilizando ferramentas de Inteligência Artificial como apoio à aprendizagem, implementação e compreensão dos códigos.

> **Status:** Em desenvolvimento 🚧

---

## Objetivo do Projeto

Desenvolver uma aplicação web utilizando Python que permita explorar uma base de dados de seguros de saúde, apresentando informações relevantes por meio de tabelas, indicadores e gráficos interativos.

O projeto também tem como finalidade aplicar conceitos de desenvolvimento de software com o auxílio de Inteligência Artificial, priorizando a compreensão do código e a evolução gradual da aplicação.

## Tecnologias Utilizadas

| Tecnologia   | Finalidade                               |
| ------------ | ---------------------------------------- |
| Python 3.12  | Linguagem principal                      |
| Streamlit    | Desenvolvimento da interface web         |
| Pandas       | Manipulação e análise dos dados          |
| Plotly       | Criação de gráficos interativos          |
| Git e GitHub | Versionamento e gerenciamento do projeto |

 [Opcional]| Anaconda     | Ambiente de desenvolvimento              |
 [Opcional]| WSL Ubuntu   | Ambiente de desenvolvimento              |

## Funcionalidades Planejadas

A aplicação será desenvolvida gradualmente e deverá contemplar:

- **Página inicial:** apresentação do projeto e contextualização da base de dados.
- **Consulta de dados:** visualização e filtragem dos registros.
- **Dashboard analítico:** apresentação de indicadores e gráficos interativos.
- **Cadastro de registros:** inclusão de novos beneficiários na base de dados.
- **Análise exploratória:** identificação de padrões, distribuições e possíveis relações entre variáveis.

*As funcionalidades acima representam o planejamento inicial e ainda não estão implementadas.*

## Estrutura do Projeto

A estrutura será ampliada conforme o desenvolvimento avançar.

```text
projeto_insurence/
│
├── dados/
│   └── insurance.csv
│
├── app.py
│
├── requirements.txt
│
├── README.md
│
└── .gitignore
```

## Ambiente de Desenvolvimento

O projeto será desenvolvido utilizando Python/Anaconda e um ambiente virtual para gerenciamento das dependências.

### Instalação

Clone o repositório:

```bash
git clone URL_DO_REPOSITORIO
cd projeto_insurence
```

Crie o ambiente virtual:

```bash
python3 -m venv .venv
```

Ative o ambiente:

```bash
source .venv/bin/activate
```

Instale as dependências:

```bash
pip install -r requirements.txt
```

### Executar a aplicação

Após a implementação da aplicação, execute:

```bash
streamlit run app.py
```
Se optar por fazer o projeto com o Conda para gerenciamento do ambiente virtual e das dependências.
Crie o ambiente Conda:

```bash
conda create -n insurance python=3.12
```

Ative o ambiente:

```bash
conda activate insurance
```

Instale as dependências:

```bash
pip install -r requirements.txt
```

### Executar a aplicação

Após a implementação da aplicação, execute:

```bash
streamlit run app.py
```

## Metodologia de Desenvolvimento com IA

O projeto seguirá uma abordagem didática e incremental, utilizando Inteligência Artificial como ferramenta de apoio ao desenvolvimento.

Cada etapa deverá contemplar:

1. Definição do objetivo da funcionalidade.
2. Elaboração de um prompt para a Inteligência Artificial.
3. Implementação do código.
4. Explicação dos conceitos e recursos utilizados.
5. Execução e validação da implementação.
6. Registro dos conhecimentos adquiridos.

A proposta é utilizar a IA não apenas para gerar código, mas também para auxiliar na compreensão dos conceitos de programação e das tecnologias utilizadas.

## Evolução do Projeto

O desenvolvimento seguirá etapas progressivas:

- [ ] Configuração do ambiente Python.
- [ ] Criação da primeira aplicação Streamlit.
- [ ] Carregamento da base de dados com Pandas.
- [ ] Apresentação dos dados em tabelas.
- [ ] Implementação de filtros interativos.
- [ ] Criação de gráficos com Plotly.
- [ ] Desenvolvimento do dashboard analítico.
- [ ] Implementação das funcionalidades de cadastro e consulta.
- [ ] Melhorias na organização e estrutura do código.
- [ ] Publicação da aplicação.

---

**Projeto acadêmico — Desenvolvimento de Interfaces Web com Python e Inteligência Artificial.**

