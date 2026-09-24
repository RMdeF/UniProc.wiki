# UNIProc — Processador Didático de 8 bits

**Especificação Formal de Arquitetura e Implementação**

| Campo | Valor |
|---|---|
| **Projeto** | UNIProc (Unified Didactic Processor) |
| **Arquitetura** | Acumulador, 8 bits |
| **Referência Teórica** | SAP-1/SAP-2 (Malvino) |
| **Ambiente-Alvo** | Logisim Evolution |
| **Data do Documento** | 22 de setembro de 2026 |
| **Paradigma de Projeto** | Interface-Driven Design |

---

## 1. Estrutura do Projeto

O projeto do processador didático UNIProc está organizado em fases concorrentes, promovendo o ambiente de ensino/aprendizagem baseado em projeto (PjBL — Project Based Learning). A estrutura do documento reflete a sequência de desenvolvimento:

| Fase | Descrição | Entregáveis |
|---|---|---|
| 1 | Arquitetura do Processador Didático Flexível de 8 bits | Requisitos, diagrama de blocos de alto nível |
| 2 | Projeto da Arquitetura (Alto Nível) | Modelo de programação, formato das instruções, organização da memória |
| 3 | Projeto das Unidades Funcionais | Datapath, ULA, Unidade de Controle, interface de E/S |
| 4 | Projeto Lógico (Detalhado) | Esquemáticos, tabela de microprogramação |
| 5 | Projeto da Unidade de E/S | Interface memory-mapped I/O |
| 6 | Integração das Unidades Funcionais | Testes, simulação, documentação final |

Cada fase é acompanhada das etapas transversais de: **Implementação e Simulação**, **Testes** e **Documentação**.

---

## 2. Princípio de Projeto: Interface-Driven Design

O processador é decomposto em subsistemas desacoplados cujo comportamento externo é governado estritamente por contratos de temporização e de barramentos lógicos bem definidos. Essa abordagem garante a substituição modular de blocos estruturais sem necessidade de reengenharia ou alteração topológica dos subsistemas vizinhos.

Dois contratos de comunicação padronizados estruturam toda a arquitetura:

### 2.1. Contrato Processador ↔ Memória

Interface síncrona baseada em esquema de **dois portos lógicos**:

- **Porto de busca de instruções:** dedicado ao Program Counter (PC)
- **Porto de acesso a operandos de dados:** dedicado ao Memory Address Register (MAR)

Esse contrato universal viabiliza a alternância transparente entre organizações de armazenamento físico distintas (Von Neumann e Harvard).

### 2.2. Contrato Datapath ↔ Unidade de Controle

Interface ortogonal de sinais de controle, na qual a via de dados expõe apenas:

- Linhas de seleção de multiplexadores
- Habilitações de escrita em registradores
- Comandos da Unidade Lógica e Aritmética (ULA)

A Unidade de Controle gera esses sinais de forma indiferenciada — seja por lógica cablada ou microprogramada — permitindo intercambialidade total entre os dois métodos de controle.

---

## 3. Requisitos de Alto Nível

### 3.1. Objetivo Fundamental: Ferramenta Didática

O propósito primário do UNIProc não é desempenho, eficiência energética ou poder de computação. Seu objetivo é a **clareza pedagógica**. Em qualquer decisão de design onde houver conflito entre "ser mais rápido/eficiente" e "ser mais fácil de entender", a clareza deverá ser privilegiada.

O processador deve ser uma *white box*, permitindo que um estudante:

- **Visualize o fluxo de dados:** um dado saindo da memória, passando pelo barramento, entrando em um registrador, sendo processado pela ULA e o resultado sendo escrito de volta;
- **Compreenda os trade-offs:** por que a arquitetura Harvard pode ser mais rápida para certas tarefas que a Von Neumann, ou por que uma instrução mais complexa pode reduzir o tamanho do código às custas de um hardware mais complexo;
- **Conecte teoria e prática:** ler sobre o ciclo de busca-decodificação-execução em um livro e observá-lo acontecer, passo a passo, no simulador.

O sucesso do projeto é medido pela quantidade de explicações visuais e lúdicas que ele pode proporcionar, não em MIPS.

### 3.2. Requisitos Funcionais

#### RF01 — Arquitetura de dados de 8 bits

- Largura do barramento de dados: **8 bits**
- Largura do barramento de endereços: **8 bits** (endereça $$2^8 = 256$$ posições)
- Palavra de instrução: **12 bits** (4 bits de opcode + 8 bits de operando)

A escolha de 8 bits é deliberada para priorizar simplicidade cognitiva e complexidade de hardware gerenciável.

#### RF02 — Memória intercambiável: Von Neumann e Harvard

O processador deve suportar dois modos de arquitetura de memória, selecionáveis por sinal de modo (`ARCH_MODE`):

- **Modo Von Neumann (ARCH_MODE = 0):** memória unificada de 256 bytes para instruções e dados. Barramento único compartilhado, com contenção gerenciada por multiplexação temporal (fases de busca e execução).
- **Modo Harvard (ARCH_MODE = 1):** duas memórias logicamente separadas — IMEM (instruções, 256 palavras de 12 bits) e DMEM (dados, 256 bytes). Barramentos independentes, sem contenção estrutural.

A alternância deve ser implementada exclusivamente no módulo de memória, sem alterações no datapath.

#### RF03 — Controle intercambiável: Cablado e Microprogramado

O processador deve suportar dois métodos de geração de sinais de controle, selecionáveis por substituição física do módulo da Unidade de Controle:

- **Controle Cablado (Hardwired):** lógica combinacional com contador em anel de passos (T0, T1, T2, T3...). Decodificador binário $$4 \times 16$$ para o opcode. Sinais gerados por portas AND combinando linha de instrução ativa com tempo de clock correspondente.
- **Controle Microprogramado:** ROM de controle com palavras de 18 bits, microsequenciador (micro-PC) e ROM de despacho endereçada pelo opcode.

#### RF04 — Unidades Funcionais Mínimas

O processador deve conter todas as unidades funcionais principais, sem *black boxes*:

| Unidade | Função |
|---|---|
| Unidade de Controle (UC) | Buscar, decodificar e orquestrar a execução das instruções |
| Unidade Lógica e Aritmética (ULA) | Executar operações matemáticas e lógicas |
| Banco de Registradores | Memória de altíssima velocidade (rascunho da CPU) |
| Memória Principal (RAM) | Armazenar programa e dados |
| Entrada/Saída (E/S) | Interface com o mundo exterior (memory-mapped I/O) |

#### RF05 — Espaço de Endereçamento

Com barramento de endereços de 8 bits, a CPU acessa $$2^8 = 256$$ endereços únicos (0x00 a 0xFF). O mapa de memória deve ser particionável para programa, pilha, dados e periféricos de E/S.

### 3.3. Requisitos Não Funcionais

| ID | Requisito | Descrição |
|---|---|---|
| RNF01 | Didático | Estado interno (registradores, barramentos) deve ser observável durante a simulação |
| RNF02 | Modular | Cada unidade funcional deve ser um bloco distinto e substituível |
| RNF03 | Configurável | Modos de memória selecionáveis por sinal externo na inicialização |
| RNF04 | Simulável | Implementável em Logisim Evolution (ou VHDL/Verilog) |

---

## 4. Datapath e Organização Interna

### 4.1. Registradores

| Registrador | Largura | Função |
|---|---|---|
| **PC** (Program Counter) | 8 bits | Armazena o endereço da próxima instrução. Suporta incremento linear e carga paralela para desvios. |
| **IR** (Instruction Register) | 12 bits | Captura e retém a palavra de instrução durante decodificação e execução. |
| **ACC** (Accumulator) | 8 bits | Registrador primário de dados. Origem compulsória de um operando da ULA e destino do resultado. |
| **MAR** (Memory Address Register) | 8 bits | Interface de barramento: estabiliza o endereço físico para transações de memória. |
| **MDR** (Memory Data Register) | 8 bits | Buffer de interface: retém temporariamente o dado em trânsito de/para a memória. |
| **FLAGS** (Registrador de Estado) | 2 bits | **Z (Zero):** ativo se $$ACC = 0x00$$. **C (Carry):** monitora transporte no oitavo bit. |

### 4.2. Barramentos

| Barramento | Largura | Direção | Função |
|---|---|---|---|
| Barramento Interno de Dados | 8 bits | Bidirecional | Transporta dados entre registradores, ULA, MDR e periféricos |
| Barramento de Endereços | 8 bits | Unidirecional (CPU → Memória) | Especifica a posição de memória a ser acessada |
| Barramento de Controle | Múltiplos sinais | Unidirecional (UC → demais) | Sinais individuais de habilitação e seleção |

### 4.3. Formato da Instrução

Formato fixo de **12 bits**:

```
[ 11  10   9   8 |  7   6   5   4   3   2   1   0 ]
[     Opcode     |         Endereço / Dado        ]
```

- **Opcode:** 4 bits (bits 11–8) — codifica até 16 instruções distintas
- **Operando:** 8 bits (bits 7–0) — endereço de memória ou valor imediato

Para instruções intrínsecas (INP, OUT, HLT), os 8 bits inferiores devem ser zerados.

### 4.4. Ciclo de Instrução (Fetch-Decode-Execute)

O processador opera em organização multiciclo:

1. **Fase de Busca (Fetch):**
   - UC coloca o conteúdo do PC no MAR
   - UC ativa sinal de *Read* no barramento de controle
   - Memória coloca a instrução no barramento de dados
   - Dado viaja até o MDR
   - Conteúdo do MDR é copiado para o IR
   - UC incrementa o PC ($$PC \leftarrow PC + 1$$)

2. **Fase de Decodificação (Decode):**
   - UC analisa o opcode no IR
   - Com base no opcode, determina a sequência de execução

3. **Fase de Execução (Execute):**
   - UC gera sequência de sinais de controle para executar a instrução
   - Exemplo (ADD end): MAR recebe endereço → MDR recebe dado da memória → ULA soma ACC + MDR → resultado armazenado no ACC

---

## 5. Conjunto de Instruções (ISA)

### 5.1. Tabela de Instruções

| Instrução | Opcode | Descrição | Formato 12 bits | Hex |
|---|---|---|---|---|
| `LDA end` | 0000 | ACC ← mem[end] | `0000 aaaa aaaa` | `0x0AA` |
| `STA end` | 0001 | mem[end] ← ACC | `0001 aaaa aaaa` | `0x1AA` |
| `ADD end` | 0010 | ACC ← ACC + mem[end] | `0010 aaaa aaaa` | `0x2AA` |
| `SUB end` | 0011 | ACC ← ACC − mem[end] | `0011 aaaa aaaa` | `0x3AA` |
| `AND end` | 0100 | ACC ← ACC AND mem[end] | `0100 aaaa aaaa` | `0x4AA` |
| `OR end` | 0101 | ACC ← ACC OR mem[end] | `0101 aaaa aaaa` | `0x5AA` |
| `JMP end` | 0110 | PC ← end (desvio incondicional) | `0110 aaaa aaaa` | `0x6AA` |
| `JZ end` | 0111 | Se Z=1: PC ← end | `0111 aaaa aaaa` | `0x7AA` |
| `JNZ end` | 1000 | Se Z=0: PC ← end | `1000 aaaa aaaa` | `0x8AA` |
| `INP` | 1001 | ACC ← barramento de entrada | `1001 0000 0000` | `0x900` |
| `OUT` | 1010 | Barramento de saída ← ACC | `1010 0000 0000` | `0xA00` |
| `HLT` | 1111 | Interrompe o clock da máquina | `1111 0000 0000` | `0xF00` |

### 5.2. Codificação da ULA

A ULA é um circuito puramente combinacional. As operações são selecionadas pelos sinais `ALU_SEL[3:0]`:

| ALU_SEL[3:0] | Operação | Descrição |
|---|---|---|
| 0000 | `ACC + MDR` | Adição (ADD) |
| 0001 | `ACC − MDR` | Subtração (SUB) |
| 0010 | `ACC AND MDR` | Conjunção lógica (AND) |
| 0011 | `ACC OR MDR` | Disjunção lógica (OR) |
| 0100 | `ACC` | Transferência direta (LDA) |
| Outros | Reservado | — |

A ULA atualiza as flags Z e C a cada operação.

---

## 6. Memória Intercambiável

### 6.1. Contrato da Interface de Memória

Ambas as topologias compartilham a mesma pinagem externa:

| Terminal | Largura | Direção | Descrição |
|---|---|---|---|
| `BUS_END_BUSCA` | 8 bits | Entrada | Endereço de busca de instrução (oriundo do PC) |
| `BUS_END_DADOS` | 8 bits | Entrada | Endereço de acesso a dados (oriundo do MAR) |
| `DADO_ESCRITA` | 8 bits | Entrada | Dado a ser escrito na memória (oriundo do ACC/MDR) |
| `MEM_WE` | 1 bit | Entrada | Habilitação de escrita (ativo alto) |
| `FASE_SINAL` | 1 bit | Entrada | 0 = ciclo de busca; 1 = ciclo de dados |
| `INSTRUCAO` | 12 bits | Saída | Instrução lida (alimenta o IR) |
| `DADO_LIDO` | 8 bits | Saída | Dado lido (alimenta o MDR) |

### 6.2. Topologia Von Neumann (Subcircuito "Memória Unificada")

```
+--------------------------------------------------+
|              MEMÓRIA UNIFICADA                    |
|                                                   |
|  BUS_END_BUSCA ---->|       |                     |
|                      |  MUX  |----> RAM (256x12)  |
|  BUS_END_DADOS ---->|       |     |               |
|                      +-------+     |               |
|  FASE_SINAL ----> sel               |               |
|                                    |               |
|  DADO_ESCRITA -------------------->| (escrita)    |
|  MEM_WE -------------------------->| (habilitação)|
|                                    |               |
|  INSTRUCAO <-----------------------| (leitura)    |
|  DADO_LIDO <-----------------------|               |
+--------------------------------------------------+
```

- Único chip de RAM de 256 posições de 12 bits
- Multiplexador de endereços interno controlado por `FASE_SINAL`
- `MEM_WE` qualificada para operar apenas durante fase de execução

### 6.3. Topologia Harvard (Subcircuito "Memória Separada")

```
+--------------------------------------------------+
|              MEMÓRIA SEPARADA                     |
|                                                   |
|  BUS_END_BUSCA ----> IMEM (256x12) ----> INSTRUCAO|
|                                                   |
|  BUS_END_DADOS ----> DMEM (256x8) -----> DADO_LIDO|
|  DADO_ESCRITA ---->| (escrita DMEM)    |         |
|  MEM_WE ---------->| (habilitação)     |         |
+--------------------------------------------------+
```

- Dois blocos de RAM independentes