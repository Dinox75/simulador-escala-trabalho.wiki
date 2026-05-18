# ⚙️ Regras de Negócio

Esta página explica a lógica principal usada pelo **Simulador de Escala de Trabalho** para calcular se uma data será de **trabalho** ou de **folga**.

---

## 📌 O que é uma escala?

Uma escala representa a sequência de dias trabalhados e dias de folga.

Exemplo:

```text
6x3
```

Significa:

| Parte da escala | Quantidade |
|---|---:|
| Dias de trabalho | 6 |
| Dias de folga | 3 |

Ou seja, a pessoa trabalha **6 dias seguidos** e depois folga **3 dias seguidos**.

---

## 🔁 O que é o ciclo da escala?

O ciclo é a soma dos dias de trabalho com os dias de folga.

Exemplo em uma escala **6x3**:

```text
6 + 3 = 9
```

Logo, o ciclo completo possui **9 dias**.

| Escala | Dias de trabalho | Dias de folga | Ciclo total |
|---|---:|---:|---:|
| 6x3 | 6 | 3 | 9 |
| 5x2 | 5 | 2 | 7 |
| 4x2 | 4 | 2 | 6 |

---

## 📅 Como o sistema calcula o status?

O sistema precisa de duas datas:

| Data | Função |
|---|---|
| Data inicial | Marca o início da escala |
| Data de consulta | Data que o usuário quer verificar |

Exemplo:

```text
Data inicial: 01/05/2026
Data de consulta: 07/05/2026
```

O sistema calcula quantos dias se passaram entre essas duas datas.

---

## 🧮 Diferença entre as datas

Se a data inicial for `01/05/2026` e a data consultada for `07/05/2026`, passaram-se:

```text
6 dias
```

Esse valor é usado para descobrir a posição da data dentro do ciclo da escala.

---

## ➗ Uso do operador %

O operador `%` retorna o **resto da divisão**.

No projeto, ele é usado para descobrir em qual posição do ciclo a data consultada está.

Exemplo:

```text
dias_passados % ciclo
```

Em uma escala 6x3:

```text
6 % 9 = 6
```

Isso significa que a data consultada está na posição **6** do ciclo.

---

## ✅ Regra para definir trabalho ou folga

A regra principal é:

```text
Se a posição no ciclo for menor que os dias de trabalho:
    Status = Trabalhando
Senão:
    Status = Folga
```

Em uma escala **6x3**, os dias de trabalho ocupam as posições:

```text
0, 1, 2, 3, 4, 5
```

E os dias de folga ocupam as posições:

```text
6, 7, 8
```

---

## 📊 Tabela da escala 6x3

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

---

## 🧠 Exemplo prático

Escala atual:

```text
6x3
```

Data inicial:

```text
01/05/2026
```

Data consultada:

```text
07/05/2026
```

Cálculo:

```text
dias_passados = 6
ciclo = 9
posicao_ciclo = 6 % 9
posicao_ciclo = 6
```

Como a posição `6` não é menor que `6`, o resultado será:

```text
Folga
```

---

## ⚠️ Cuidados importantes

> [!WARNING]
> A data inicial precisa estar correta. Se o usuário informar uma data inicial errada, todo o cálculo da escala será afetado.

---

## 💡 Resumo da lógica

| Etapa | O que acontece |
|---|---|
| 1 | O usuário informa a data inicial |
| 2 | O usuário informa a data de consulta |
| 3 | O sistema calcula os dias passados |
| 4 | O sistema calcula o ciclo da escala |
| 5 | O sistema encontra a posição dentro do ciclo |
| 6 | O sistema retorna Trabalhando ou Folga |

---

## 🧩 Conceitos de Python praticados

Esta parte do projeto trabalha conceitos importantes como:

- Manipulação de datas
- Operador módulo `%`
- Condicionais `if` e `else`
- Funções
- Cálculos com números inteiros
- Separação da regra de negócio em arquivo próprio