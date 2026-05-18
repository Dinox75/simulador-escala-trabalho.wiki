# 🗂️ Estrutura do Projeto

Esta página explica como o **Simulador de Escala de Trabalho** está organizado internamente.

A ideia principal da estrutura é separar o projeto em arquivos com responsabilidades diferentes, evitando deixar toda a lógica concentrada apenas no `main.py`.

---

## 📌 Estrutura atual

A estrutura principal do projeto é semelhante a esta:

```text
simulador-escala/
│
├── main.py
├── escala.py
├── validacoes.py
├── README.md
└── .gitignore
```

---

## 🧠 Por que separar os arquivos?

Separar o código em arquivos diferentes deixa o projeto mais organizado, mais fácil de entender e mais fácil de manter.

| Arquivo | Responsabilidade |
|---|---|
| `main.py` | Controla o fluxo principal do programa |
| `escala.py` | Guarda a lógica da escala de trabalho |
| `validacoes.py` | Valida entradas digitadas pelo usuário |
| `README.md` | Apresenta o projeto no GitHub |
| `.gitignore` | Define arquivos que o Git deve ignorar |

---

## ▶️ main.py

O arquivo `main.py` é o ponto de entrada do sistema.

Ele é responsável por:

- Exibir o menu principal
- Receber a opção escolhida pelo usuário
- Controlar o loop do programa
- Chamar as funções de validação
- Chamar as funções de cálculo da escala
- Exibir os resultados no terminal

Exemplo de responsabilidades do `main.py`:

```text
Mostrar menu
Ler opção do usuário
Executar a ação escolhida
Voltar ao menu ou encerrar o programa
```

> [!NOTE]
> O `main.py` não deve concentrar toda a regra do projeto. Ele deve apenas organizar o fluxo principal.

---

## 📅 escala.py

O arquivo `escala.py` concentra a lógica principal da escala.

Ele é responsável por:

- Converter datas
- Calcular se uma data é dia de trabalho ou folga
- Gerar os próximos dias da escala
- Trabalhar com o ciclo da escala

Funções principais:

```text
converter_data()
calcular_status()
gerar_proximos_dias()
```

---

## ✅ validacoes.py

O arquivo `validacoes.py` cuida da entrada de dados do usuário.

Ele é responsável por evitar que o sistema quebre quando o usuário digita algo inválido.

Exemplos de validação:

| Função | Objetivo |
|---|---|
| `ler_opcao_menu()` | Garante que o usuário escolha uma opção válida |
| `ler_data()` | Garante que a data esteja no formato correto |
| `ler_numero()` | Garante que o usuário informe um número válido |

---

## 📄 README.md

O arquivo `README.md` é a apresentação principal do projeto no GitHub.

Ele deve mostrar rapidamente:

- Nome do projeto
- Objetivo
- Funcionalidades
- Tecnologias usadas
- Como executar
- Exemplos de uso
- Autor

> [!TIP]
> O README é a vitrine do projeto. A Wiki é a documentação mais completa.

---

## 🚫 .gitignore

O arquivo `.gitignore` informa ao Git quais arquivos ou pastas não devem ser enviados para o GitHub.

Exemplos comuns:

```text
__pycache__/
.venv/
venv/
.env
```

Esses arquivos geralmente são ignorados porque são temporários, locais ou sensíveis.

---

## 🧩 Organização por responsabilidade

A separação do projeto pode ser entendida assim:

| Camada | Arquivo | Função |
|---|---|---|
| Interface do terminal | `main.py` | Conversa com o usuário |
| Regra de negócio | `escala.py` | Calcula trabalho ou folga |
| Validação | `validacoes.py` | Garante entradas corretas |
| Documentação | `README.md` e Wiki | Explicam o projeto |

---

## 💡 Benefícios dessa estrutura

Organizar o projeto dessa forma ajuda a:

- Evitar repetição de código
- Facilitar correções futuras
- Melhorar a leitura do projeto
- Deixar o código mais profissional
- Treinar boas práticas de programação
- Preparar o projeto para crescer no futuro

---

## 🚀 Possíveis melhorias futuras na estrutura

Com a evolução do projeto, a estrutura poderá crescer para algo como:

```text
simulador-escala/
│
├── main.py
├── escala.py
├── validacoes.py
├── config.py
├── exportador.py
├── tests/
│   └── test_escala.py
├── README.md
└── .gitignore
```

Possíveis novos arquivos:

| Arquivo/Pasta | Função futura |
|---|---|
| `config.py` | Guardar configurações padrão |
| `exportador.py` | Exportar resultados para `.txt` ou `.csv` |
| `tests/` | Guardar testes automatizados |
| `test_escala.py` | Testar a lógica da escala |

---

## 🧠 Conceitos praticados

Esta parte do projeto ajuda a praticar:

- Modularização
- Separação de responsabilidades
- Organização de projeto
- Boas práticas com GitHub
- Documentação técnica
- Estruturação para portfólio