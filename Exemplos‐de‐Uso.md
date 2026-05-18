# 📌 Exemplos de Uso

Esta página apresenta exemplos práticos de uso do **Simulador de Escala de Trabalho**.

O objetivo é mostrar como o sistema funciona em situações reais, usando datas, escalas e resultados esperados.

---

## 🧭 Exemplo 1 - Consultar uma data na escala 6x3

Escala atual:

```text
6x3
```

Data inicial da escala:

```text
01/05/2026
```

Data consultada:

```text
07/05/2026
```

Resultado esperado:

```text
Folga
```

---

## 🧠 Explicação do exemplo 1

A escala **6x3** funciona assim:

| Posição no ciclo | Status |
|---:|---|
| 0 | Trabalhando |
| 1 | Trabalhando |
| 2 | Trabalhando |
| 3 | Trabalhando |
| 4 | Trabalhando |
| 5 | Trabalhando |
| 6 | Folga |
| 7 | Folga |
| 8 | Folga |

Entre `01/05/2026` e `07/05/2026`, passaram-se **6 dias**.

Como a posição `6` está dentro do período de folga, o resultado é:

```text
Folga
```

---

## 🔎 Exemplo 2 - Consultar uma data de trabalho

Escala atual:

```text
6x3
```

Data inicial da escala:

```text
01/05/2026
```

Data consultada:

```text
03/05/2026
```

Resultado esperado:

```text
Trabalhando
```

---

## 🧠 Explicação do exemplo 2

Entre `01/05/2026` e `03/05/2026`, passaram-se **2 dias**.

Na escala **6x3**, as posições de `0` até `5` representam dias de trabalho.

Como a posição `2` está dentro desse intervalo, o resultado é:

```text
Trabalhando
```

---

## 📅 Exemplo 3 - Ver próximos dias

Entrada simulada:

```text
Data inicial da escala: 01/05/2026
Quantidade de dias: 9
```

Resultado esperado:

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

## ⚙️ Exemplo 4 - Alterar escala

O sistema começa com a escala padrão:

```text
6x3
```

O usuário altera para:

```text
Dias de trabalho: 5
Dias de folga: 2
```

Nova escala:

```text
5x2
```

A partir desse momento, os próximos cálculos passam a usar a escala **5x2**.

---

## ❌ Exemplo 5 - Entrada inválida no menu

Entrada digitada:

```text
9
```

Resultado esperado:

```text
Opção inválida. Tente novamente.
```

Explicação:

O menu aceita apenas as opções disponíveis, como:

```text
1
2
3
4
```

---

## ❌ Exemplo 6 - Data inválida

Entrada digitada:

```text
2026-05-01
```

Resultado esperado:

```text
Data inválida. Digite no formato dd/mm/aaaa.
```

Formato correto:

```text
01/05/2026
```

---

## ❌ Exemplo 7 - Número inválido ao alterar escala

Entrada digitada:

```text
Dias de trabalho: 0
```

Resultado esperado:

```text
Número inválido. Digite um valor maior que zero.
```

Explicação:

Uma escala precisa ter pelo menos **1 dia de trabalho** e **1 dia de folga** para formar um ciclo válido.

---

## ✅ Resumo dos exemplos

| Situação | Entrada | Resultado |
|---|---|---|
| Consultar 07/05/2026 em escala 6x3 | Data inicial 01/05/2026 | Folga |
| Consultar 03/05/2026 em escala 6x3 | Data inicial 01/05/2026 | Trabalhando |
| Alterar escala | 5 dias trabalho / 2 folga | Escala 5x2 |
| Menu inválido | 9 | Solicita nova opção |
| Data inválida | 2026-05-01 | Solicita nova data |
| Número inválido | 0 | Solicita novo número |

---

## 🎯 Objetivo desta página

Esta página ajuda o usuário a entender o comportamento do sistema antes mesmo de executar o projeto.

Ela também mostra que o projeto possui:

- Regras claras
- Validação de entrada
- Cálculo baseado em datas
- Flexibilidade para diferentes escalas
- Exemplos práticos de uso

> [!TIP]
> Bons exemplos deixam a documentação mais profissional e facilitam a compreensão de quem visita o repositório.