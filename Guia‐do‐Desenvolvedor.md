# 👨‍💻 Guia do Desenvolvedor

Esta página orienta quem deseja entender, executar, modificar ou evoluir o **Simulador de Escala de Trabalho**.

O objetivo é deixar claro como o projeto está organizado e quais boas práticas devem ser seguidas durante o desenvolvimento.

---

## 📌 Requisitos

Para executar e modificar o projeto, é recomendado ter:

| Ferramenta | Uso |
|---|---|
| Python | Executar o sistema |
| Git | Controlar versões do projeto |
| GitHub | Armazenar e documentar o projeto |
| VS Code | Editar o código com mais facilidade |

---

## ▶️ Como executar o projeto

Abra o terminal na pasta do projeto e execute:

```bash
python main.py
```

Caso esteja usando Linux, macOS ou algum ambiente onde o comando `python` não funcione, tente:

```bash
python3 main.py
```

---

## 🗂️ Organização dos arquivos

A estrutura principal do projeto é:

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

## 📄 Responsabilidade de cada arquivo

| Arquivo | Responsabilidade |
|---|---|
| `main.py` | Controla o menu e o fluxo principal do programa |
| `escala.py` | Contém a lógica de cálculo da escala |
| `validacoes.py` | Valida entradas do usuário |
| `README.md` | Apresenta o projeto no GitHub |
| `.gitignore` | Ignora arquivos desnecessários no Git |

---

## 🧠 Regra principal do projeto

A regra central do sistema está no cálculo da posição da data dentro do ciclo da escala.

Exemplo:

```text
dias_passados % ciclo
```

Em uma escala `6x3`, o ciclo possui 9 dias:

```text
6 dias de trabalho + 3 dias de folga = 9 dias
```

Se a posição dentro do ciclo estiver dentro dos dias de trabalho, o sistema retorna:

```text
Trabalhando
```

Caso contrário, retorna:

```text
Folga
```

---

## ✅ Boas práticas recomendadas

Durante o desenvolvimento, tente seguir estas práticas:

- Criar funções pequenas e objetivas
- Evitar repetir código
- Separar responsabilidades entre arquivos
- Nomear variáveis e funções de forma clara
- Testar o sistema após cada alteração
- Fazer commits pequenos e bem descritos
- Manter o README e a Wiki atualizados

> [!TIP]
> Um projeto simples, mas bem organizado, passa uma imagem muito mais profissional no GitHub.

---

## 🌱 Fluxo sugerido de desenvolvimento

Uma forma organizada de evoluir o projeto é:

```text
1. Escolher uma melhoria
2. Criar ou alterar uma função
3. Testar manualmente
4. Corrigir possíveis erros
5. Fazer commit
6. Enviar para o GitHub
7. Atualizar a documentação, se necessário
```

---

## 🌿 Uso de branches

Para treinar um fluxo mais profissional, você pode criar branches para novas melhorias.

Exemplo:

```bash
git checkout -b feature/exportar-resultados
```

Depois de fazer as alterações:

```bash
git add .
git commit -m "feat: adiciona exportacao de resultados"
git push origin feature/exportar-resultados
```

---

## 💬 Padrão de commits sugerido

Use mensagens simples, objetivas e padronizadas.

| Tipo | Quando usar | Exemplo |
|---|---|---|
| `feat` | Nova funcionalidade | `feat: adiciona alteracao de escala` |
| `fix` | Correção de erro | `fix: corrige validacao de data` |
| `refactor` | Reorganização sem mudar comportamento | `refactor: reorganiza fluxo do menu` |
| `docs` | Documentação | `docs: atualiza wiki do projeto` |
| `test` | Testes | `test: adiciona testes da escala` |

---

## 🧪 Testes manuais recomendados

Antes de fazer commit, teste situações como:

| Teste | Resultado esperado |
|---|---|
| Consultar data válida | Retornar Trabalhando ou Folga |
| Digitar data inválida | Pedir nova data |
| Digitar opção inválida no menu | Pedir nova opção |
| Alterar escala para 5x2 | Atualizar escala atual |
| Ver próximos dias | Exibir sequência correta |

---

## 🚀 Melhorias futuras para desenvolvedores

Algumas melhorias técnicas que podem ser adicionadas depois:

- Criar testes automatizados
- Separar configurações em um arquivo próprio
- Exportar resultados para `.txt` ou `.csv`
- Criar uma interface gráfica simples
- Criar uma versão web
- Salvar a última escala usada
- Melhorar mensagens no terminal

---

## 📌 Cuidados importantes

> [!WARNING]
> Sempre teste a lógica da escala depois de alterar funções ligadas a datas, ciclos ou validações.

Alterações pequenas em funções como `calcular_status()` podem mudar completamente o resultado do sistema.

---

## 🎯 Objetivo deste guia

Este guia existe para ajudar o desenvolvedor a entender o projeto com mais facilidade e manter uma evolução organizada.

Ele também mostra que o projeto foi pensado com foco em:

- Organização
- Clareza
- Aprendizado
- Portfólio
- Boas práticas
- Evolução futura