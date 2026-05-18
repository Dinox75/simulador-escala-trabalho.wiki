# Visão Geral

O **Simulador de Escala de Trabalho** é uma aplicação de terminal feita em Python para calcular dias de trabalho e dias de folga com base em uma escala cíclica.

O sistema recebe uma data inicial da escala e uma data de consulta. A partir disso, calcula quantos dias se passaram entre essas datas e identifica a posição atual dentro do ciclo da escala.

---

## Exemplo simples

Considere uma escala 6x3:

- 6 dias trabalhando
- 3 dias de folga
- Total do ciclo: 9 dias

Se a pessoa começou a escala em 01/05/2026, o sistema consegue responder se ela estará trabalhando ou de folga em qualquer outra data.

---

## Problema que o projeto resolve

Muitas pessoas trabalham em escalas que não seguem o padrão de segunda a sexta.

Em escalas como 6x3, 4x2 ou 12x36, consultar manualmente os dias de trabalho pode gerar confusão.

Este projeto automatiza esse cálculo.

---

## O que o sistema faz

O sistema permite:

- Consultar uma data específica
- Ver os próximos dias da escala
- Alterar a quantidade de dias trabalhados e dias de folga
- Validar entradas inválidas
- Retornar mensagens claras para o usuário

---

## Público-alvo

Este projeto pode ser útil para:

- Trabalhadores com escala fixa
- Estudantes aprendendo Python
- Pessoas montando portfólio de programação
- Desenvolvedores iniciantes praticando lógica com datas