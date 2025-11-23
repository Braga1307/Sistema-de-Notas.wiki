## 📖 Wiki do Projeto: Sistema Básico de Notas Escolares em Python

### 1. Visão Geral do Projeto

O **Sistema Básico de Notas Escolares** é um script Python de linha de comando (CLI) projetado para simular o processo fundamental de gestão de notas de um único aluno. O objetivo principal é demonstrar o uso de estruturas de dados e controle básicas do Python, como dicionários, listas, *loops* e tratamento de exceções, para realizar cálculos e tomar decisões lógicas.

Este projeto é ideal para iniciantes que buscam entender como manipular dados inseridos pelo usuário, realizar cálculos matemáticos e apresentar resultados formatados.

---

### 2. Arquitetura e Estrutura do Código

O projeto é contido em um único arquivo (`sistema_notas.py`) e utiliza uma abordagem modular baseada em função.

#### Estrutura Principal

| Elemento | Descrição | Propósito |
| :--- | :--- | :--- |
| **`def sistema_notas():`** | A função principal que engloba toda a lógica do sistema. | Isolar e organizar o fluxo de execução do programa. |
| **`aluno = {}`** | Um dicionário Python central. | Armazenar de forma estruturada os dados do aluno (nome, notas, média, situação). |
| **`notas = []`** | Uma lista Python. | Armazenar sequencialmente todas as notas inseridas pelo usuário. |
| **Tratamento de Exceções** | Blocos `try...except ValueError`. | Garantir que o programa não quebre ao receber entradas não-numéricas do usuário. |

#### 2.1. Fluxo de Execução

1.  **Início:** A função `sistema_notas()` é chamada.
2.  **Coleta de Nome:** O nome do aluno é solicitado e armazenado na chave `'nome'` do dicionário `aluno`.
3.  **Determinação da Quantidade de Notas:** O sistema solicita quantas notas o usuário deseja inserir.
4.  **Coleta de Notas:** Um *loop* solicita cada nota individualmente.
    * Cada entrada é validada para garantir que seja um número (`try...except`) e esteja no intervalo **entre 0 e 10**.
    * As notas válidas são adicionadas à lista `notas`.
5.  **Cálculo da Média:**
    $$\text{Média} = \frac{\sum \text{Notas}}{\text{Quantidade de Notas}}$$
    A média é calculada usando `sum(notas) / len(notas)` e arredondada para duas casas decimais.
6.  **Avaliação da Situação:**
    * Se a média for **maior ou igual a 7.0**, a situação é definida como "APROVADO(A) ✅".
    * Caso contrário, a situação é definida como "REPROVADO(A) ❌".
7.  **Relatório Final:** As informações completas do dicionário `aluno` são impressas de forma clara e formatada no console.

---

### 3. Requisitos e Instalação

#### Requisitos de Software

O único requisito para executar este projeto é ter uma instalação funcional do **Python 3.x**.

#### Instalação

Não há etapas de instalação complexas ou dependências de terceiros.

1.  Salve o código fornecido em um arquivo chamado `sistema_notas.py`.
2.  Abra o terminal ou prompt de comando.
3.  Navegue até o diretório onde você salvou o arquivo.
4.  Execute o script:
    ```bash
    python sistema_notas.py
    ```

---

### 4. Critérios de Avaliação e Regras de Negócio

| Regra de Negócio | Implementação no Código |
| :--- | :--- |
| **Média de Aprovação** | Média $\ge 7.0$ (variável `media_aprovacao = 7.0`). |
| **Intervalo de Notas Válido** | $0 \le \text{Nota} \le 10$. O *loop* solicita a nota novamente se estiver fora deste intervalo. |
| **Tratamento de Dados** | Conversão para `float` e validação com `try...except` para entrada não-numérica. |
| **Formato do Nome** | O nome do aluno é formatado usando `.strip().title()` para remover espaços e capitalizar as iniciais. |

---

### 5. Possíveis Extensões e Melhorias

O projeto atual é um excelente ponto de partida. Aqui estão algumas sugestões para quem deseja expandir a funcionalidade:

* **Gerenciamento de Múltiplos Alunos:**
    * Mudar a estrutura de dados principal para uma lista de dicionários, onde cada dicionário representa um aluno.
* **Persistência de Dados (Armazenamento):**
    * Implementar funções para salvar e carregar dados em arquivos (`.csv`, `.json` ou `pickle`) para que as informações não sejam perdidas após o encerramento do programa.
* **Interface de Usuário (GUI):**
    * Utilizar bibliotecas como **Tkinter** ou **PyQt** para criar uma interface gráfica amigável em vez de apenas texto no console.
* **Ponderação de Notas:**
    * Permitir que o usuário atribua pesos diferentes a cada nota (ex: Prova Final vale 60%, Trabalhos valem 40%).
* **Relatórios Avançados:**
    * Adicionar estatísticas como a maior e a menor nota inserida.
