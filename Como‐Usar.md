# 🧭 Como Usar

Esta página explica como executar e utilizar o **Simulador de Escala de Trabalho** pelo terminal.

---

## ▶️ Executando o projeto

Para iniciar o sistema, abra o terminal na pasta do projeto e execute:

```bash
python main.py
```

> [!NOTE]
> O projeto funciona pelo terminal. Todas as interações acontecem por meio de perguntas e respostas no console.

---

## 📋 Menu principal

Ao iniciar o programa, o usuário verá um menu parecido com este:

```text
==== SIMULADOR DE ESCALAS ====
Escala atual: 6x3

1 - Consultar uma data
2 - Ver próximos dias
3 - Alterar escala
4 - Sair
```

---

## 🔎 Opção 1 - Consultar uma data

Esta opção serve para verificar se uma pessoa estará **trabalhando** ou de **folga** em uma data específica.

O sistema solicita duas informações:

| Informação solicitada | Exemplo |
|---|---|
| Data inicial da escala | 01/05/2026 |
| Data que deseja consultar | 07/05/2026 |

Exemplo de resultado:

```text
Status: Folga
```

---

## 📅 Opção 2 - Ver próximos dias

Esta opção mostra uma sequência de dias futuros com o status de cada dia.

Exemplo:

```text
01/05/2026 - Trabalhando
02/05/2026 - Trabalhando
03/05/2026 - Trabalhando
04/05/2026 - Trabalhando
05/05/2026 - Trabalhando
06/05/2026 - Trabalhando
07/05/2026 - Folga
08/05/2026 - Folga
09/05/2026 - Folga
```

---

## ⚙️ Opção 3 - Alterar escala

Esta opção permite alterar a escala atual do sistema.

Exemplo:

```text
Dias de trabalho: 5
Dias de folga: 2
```

A escala passa a ser:

```text
5x2
```

> [!TIP]
> Essa funcionalidade deixa o projeto mais flexível, porque ele não fica preso somente à escala 6x3.

---

## 🚪 Opção 4 - Sair

Esta opção finaliza o programa.

---

## ✅ Formato correto de data

As datas devem ser digitadas no formato:

```text
dd/mm/aaaa
```

Exemplo válido:

```text
18/05/2026
```

Exemplos inválidos:

```text
2026/05/18
18-05-2026
18/5/26
```

---

## ⚠️ Cuidados ao usar

Antes de consultar uma data, confira se a data inicial da escala está correta.

Boas práticas ao usar o sistema:

| Cuidado | Motivo |
|---|---|
| Digitar datas no formato correto | Evita erro na conversão da data |
| Usar apenas opções do menu | Evita entradas inválidas |
| Informar números positivos na escala | Evita ciclos impossíveis |
| Conferir a escala atual | Garante que o cálculo use a regra correta |

---

## 📌 Exemplo completo de uso

Exemplo de consulta em uma escala **6x3**:

```text
Data inicial da escala: 01/05/2026
Data consultada: 07/05/2026
Resultado: Folga
```

Explicação:

A escala 6x3 possui um ciclo de 9 dias. Os primeiros 6 dias são de trabalho e os 3 dias seguintes são de folga.

---

## 🧠 O que essa parte do projeto pratica

Esta parte do projeto ajuda a praticar:

- Entrada de dados
- Validação de informações
- Manipulação de datas
- Uso de funções
- Estrutura de menu
- Organização do fluxo do programa