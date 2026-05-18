# ✅ Validações

Esta página explica como funcionam as validações do **Simulador de Escala de Trabalho**.

As validações são responsáveis por impedir que o sistema receba dados inválidos e apresente erros durante a execução.

---

## 📌 Por que validar entradas?

Quando o usuário digita uma informação no terminal, nem sempre ela vem no formato esperado.

Exemplos de problemas comuns:

| Entrada esperada | Entrada inválida |
|---|---|
| Uma opção do menu | `abc`, `9`, vazio |
| Uma data válida | `2026-05-18`, `18/5/26`, `abc` |
| Um número positivo | `0`, `-1`, `texto` |

Sem validação, o programa poderia quebrar ou gerar resultados incorretos.

> [!NOTE]
> Validar entradas deixa o sistema mais seguro, organizado e fácil de usar.

---

## 📋 Validação da opção do menu

O menu principal aceita apenas opções específicas.

Exemplo:

```text
1 - Consultar uma data
2 - Ver próximos dias
3 - Alterar escala
4 - Sair
```

Entradas válidas:

```text
1
2
3
4
```

Entradas inválidas:

```text
0
5
abc
```

A função responsável por essa validação é:

```text
ler_opcao_menu()
```

Ela verifica se a opção digitada está dentro da lista de opções permitidas.

---

## 📅 Validação de datas

O sistema trabalha com datas no formato:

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
abc
```

A função responsável por ler e validar datas é:

```text
ler_data()
```

Ela deve garantir que o usuário informe uma data válida antes de seguir com o cálculo da escala.

---

## 🔢 Validação de números

Algumas partes do sistema precisam receber números inteiros positivos.

Exemplo:

```text
Dias de trabalho: 6
Dias de folga: 3
```

Entradas válidas:

```text
1
2
3
6
10
```

Entradas inválidas:

```text
0
-1
abc
2.5
```

A função responsável por essa validação é:

```text
ler_numero()
```

Ela evita que o usuário informe valores impossíveis para uma escala.

---

## ⚙️ Onde as validações ficam?

As validações ficam concentradas no arquivo:

```text
validacoes.py
```

Esse arquivo existe para separar a responsabilidade de validação da lógica principal do programa.

| Arquivo | Responsabilidade |
|---|---|
| `main.py` | Controla o menu e o fluxo principal |
| `escala.py` | Calcula trabalho ou folga |
| `validacoes.py` | Valida entradas do usuário |

---

## 🧠 Benefícios dessa separação

Separar as validações em um arquivo próprio ajuda a:

- Evitar repetição de código
- Deixar o `main.py` mais limpo
- Facilitar manutenção futura
- Melhorar a organização do projeto
- Reutilizar as funções em outras partes do sistema

---

## 🧩 Exemplo de fluxo com validação

Fluxo esperado ao consultar uma data:

```text
Usuário escolhe a opção 1
↓
Sistema valida se a opção existe
↓
Sistema pede a data inicial
↓
Sistema valida a data inicial
↓
Sistema pede a data de consulta
↓
Sistema valida a data de consulta
↓
Sistema calcula o status
↓
Sistema mostra Trabalhando ou Folga
```

---

## ⚠️ Situações que a validação evita

| Problema | Como a validação ajuda |
|---|---|
| Usuário digita texto no lugar de número | Pede a entrada novamente |
| Usuário digita uma data inválida | Impede o cálculo incorreto |
| Usuário escolhe uma opção inexistente | Mantém o usuário no menu |
| Usuário informa escala com zero dias | Evita ciclo inválido |

---

## ✅ Boas práticas aplicadas

O projeto busca aplicar boas práticas como:

- Usar funções específicas para cada tipo de entrada
- Exibir mensagens claras para o usuário
- Não deixar o programa quebrar facilmente
- Separar validação da lógica principal
- Garantir que os dados cheguem corretos nas funções de cálculo

---

## 🚀 Melhorias futuras nas validações

Algumas melhorias que podem ser adicionadas depois:

| Melhoria | Objetivo |
|---|---|
| Validar datas anteriores à data inicial | Evitar consultas fora do ciclo esperado |
| Permitir confirmação antes de alterar escala | Evitar mudanças acidentais |
| Melhorar mensagens de erro | Deixar o sistema mais amigável |
| Criar testes para validações | Garantir que as funções funcionem corretamente |
| Limitar valores muito altos | Evitar entradas sem sentido |

---

## 🎯 Resumo

As validações são uma parte essencial do projeto.

Elas garantem que o sistema receba dados corretos antes de executar os cálculos da escala.

> [!TIP]
> Um sistema com boas validações passa mais confiança e mostra mais cuidado na construção do projeto.