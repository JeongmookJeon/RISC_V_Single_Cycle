# RV32I Single-Cycle CPU Design and Verification

본 프로젝트는 RISC-V의 기본 32비트 정수 명령어 집합인 **RV32I ISA(Instruction Set Architecture)**를 기반으로 하는 **Single-Cycle 프로세서**를 하드웨어 기술 언어(HDL)로 설계하고 시뮬레이션을 통해 기능 검증을 완료한 결과물입니다. 하나의 클록 사이클 내에 명령어 인출(Fetch), 해독(Decode), 실행(Execute), 메모리 접근(Memory Access), 쓰기 되돌림(Write-Back)이 모두 완료되도록 데이터패스와 제어 유닛을 정석적으로 구현했습니다.

---

## 1. RISC-V 및 RV32I 개요

RISC-V는 축소 명령어 집합 컴퓨터(RISC) 기반의 개방형 오픈소스 명령집합 구조입니다. 구조가 단순하고 확장성이 뛰어나 프로세서 설계 교육 및 상용 칩 개발에 널리 활용됩니다.

본 설계에서 채택한 **RV32I**는 가장 기본이 되는 32비트 정수 기반 명령어 집합으로, 고정된 32비트 길이의 명령어를 가집니다. 레지스터 파일은 32개의 범용 레지스터(`x0` ~ `x31`)로 구성되며, 이 중 `x0` 레지스터는 하드웨어적으로 상수가 0으로 고정되어 있습니다. 메모리 주소 공간은 바이트 단위로 정렬된 32비트 주소 체계를 따릅니다.

---

## 2. 전체 블록 다이어그램 (Overall Block Diagram)

프로세서의 전체 구조는 하드웨어 모듈 간의 단방향/양방향 데이터 흐름과 이를 제어하기 위한 Control Unit의 제어 신호 버스로 구성됩니다.

![Overall Block Diagram](./images/Overall_Block_Diagram.png)

| 하드웨어 컴포넌트 | 핵심 기능 요약 |
| :--- | :--- |
| **Program Counter (PC)** | 현재 실행 중인 명령어의 주소를 저장하고, 매 클록 상승 에지마다 다음 명령어 주소(기본 PC+4 또는 분기/점프 주소)로 갱신됩니다. |
| **Instruction Memory** | PC가 가리키는 주소의 32비트 기계어 명령어를 인출(Fetch)합니다. |
| **Control Unit** | 명령어의 Opcode, funct3, funct7 필드를 입력받아 ALU Control, RegWrite, ALUSrc, MemRead, MemWrite, MemtoReg, Branch 등의 하드웨어 제어 신호를 생성합니다. |
| **Register File** | 2개의 읽기 포트와 1개의 쓰기 포트를 지원하며, 지정된 레지스터 주소의 데이터를 동시에 읽고 쓸 수 있습니다. |
| **Immediate Generator (Imm Gen)** | 명령어 타입별로 상이하게 분산된 즉치값 필드들을 추출하여 32비트 부호 확장(Sign Extension) 데이터로 재조합합니다. |
| **ALU (Arithmetic Logic Unit)** | 제어 신호에 따라 산술 연산, 논리 연산, 대소 비교 등을 수행합니다. |
| **Data Memory** | Load/Store 명령어 실행 시 데이터의 읽기 및 쓰기 동작이 일어나는 외부 데이터 저장소입니다. |

---

## 3. 명령어 타입별 데이터패스 상세 분석 및 시뮬레이션

### 3.1 R-Type Instructions
R-Type 명령어는 레지스터와 레지스터 간의 산술 및 논리 연산을 수행하는 구조입니다. 대표적인 명령어로 `ADD`, `SUB`, `SLL`, `SLT`, `SLTU`, `XOR`, `SRL`, `SRA`, `OR`, `AND`가 있습니다.

#### 데이터패스(Datapath) 메커니즘

![R-Type Datapath](./images/Rtype_1.png)

| 진행 단계 | 동작 명칭 | 상세 하드웨어 동작 |
| :---: | :--- | :--- |
| **1** | **Instruction Fetch** | PC 주소에 해당하는 명령어가 Instruction Memory에서 인출됩니다. |
| **2** | **Decode & Register Read** | 인출된 명령어의 `rs1`(bits 19:15) 및 `rs2`(bits 24:20) 주소가 Register File로 입력되어 두 개의 32비트 소스 데이터(`Read Data 1`, `Read Data 2`)가 출력됩니다. 동시에 `rd`(bits 11:7) 주소는 쓰기 레지스터 주소로 인계됩니다. |
| **3** | **Control Signal Activation**| Opcode(`0110011`)를 통해 `ALUSrc`는 0(ALU의 두 번째 입력으로 Register 데이터 채택)으로 설정되고, `RegWrite`는 1로 활성화됩니다. `MemtoReg`는 0으로 설정되어 ALU 결과가 레지스터로 되돌아가도록 제어합니다. |
| **4** | **Execution (ALU)** | `funct3`와 `funct7`을 기반으로 ALU Control 모듈이 정확한 연산 코드(예: ADD의 경우 가산 연산)를 생성하여 ALU가 연산을 처리합니다. |
| **5** | **Write-Back** | ALU의 출력 결과가 Register File의 `Write Data` 포트로 입력되어 클록 에지에서 `rd` 레지스터에 저장됩니다. |

#### 시뮬레이션 결과 및 파형 분석

![R-Type Simulation](./images/Rtype_2.png)

| 검증 그룹 | 세부 검증 항목 | 파형 분석 결과 및 하드웨어 동작 |
| :--- | :--- | :--- |
| **산술 연산** | ADD / SUB 데이터 무결성 | `rs1`과 `rs2` 버스의 데이터가 ALU로 인가된 후, 설정된 클록 주기 내에 가산/감산 연산이 완료됨. 산출된 결과값이 `wdata` 버스를 통해 확인됨. |
| **논리/시프트 연산** | AND / OR / SLL 동작 확인 | ALU Control 신호에 따라 논리 연산 및 지정된 비트 수만큼의 시프트 동작이 수행되며, 출력 지연(Delay) 없이 타깃 레지스터로 전달됨. |
| **제어 신호** | RegWrite 동기화 | `RegWrite=1`이 유지되는 구간 동안 클록의 상승 에지(Rising Edge)에 맞추어 `rd` 레지스터 내부 데이터가 정상 갱신됨을 검증함. |

---

### 3.2 I-Type Instructions (Arithmetic & Load)
I-Type 명령어는 레지스터의 데이터와 명령어 내에 포함된 12비트 즉치값(Immediate)을 연산하거나, 메모리로부터 데이터를 로드할 때 사용됩니다. (`ADDI`, `ANDI`, `LW` 등)

#### 데이터패스(Datapath) 메커니즘

![I-Type Datapath](./images/Itype_1.png)

| 진행 단계 | 동작 명칭 | 상세 하드웨어 동작 |
| :---: | :--- | :--- |
| **1** | **Immediate Generation** | 명령어의 상위 12비트(bits 31:20)를 추출하여 32비트로 부호 확장합니다. |
| **2** | **ALU Input Selection** | `ALUSrc` 제어 신호가 1로 활성화되어, ALU의 두 번째 입력으로 `Read Data 2` 대신 부호 확장된 32비트 즉치값이 선택됩니다. |
| **3** | **Arithmetic Execution** | `rs1` 데이터와 즉치값 간의 연산이 ALU에서 수행됩니다. |
| **4** | **Load Operation** | (LW의 경우) ALU 연산 결과가 Data Memory의 주소(`Address`)로 입력됩니다. `MemRead` 신호가 활성화되어 해당 주소의 데이터가 메모리 밖으로 출력됩니다. |
| **5** | **Write-Back** | `MemtoReg` 신호가 1(Load의 경우) 또는 0(일반 연산의 경우)으로 제어되어 최종 값이 `rd` 레지스터에 저장됩니다. |

#### 시뮬레이션 결과 및 파형 분석

![I-Type Simulation 1](./images/Itype_2.png)
![I-Type Simulation 2](./images/Itype_3.png)

| 검증 그룹 | 세부 검증 항목 | 파형 분석 결과 및 하드웨어 동작 |
| :--- | :--- | :--- |
| **즉치값 연산** | ADDI 부호 확장 정합성 | 12비트 즉치값이 음수/양수에 따라 정확히 32비트 부호 확장(Sign Extension)되어 `ALUSrc` 멀티플렉서를 통과, 정상적인 산술 연산이 수행됨. |
| **즉치값 시프트** | SLLI 동작 시 `shamt` 추출 | 12비트 즉치값 중 하위 5비트(`shamt`)만을 추출하여 ALU 시프트 연산의 입력으로 적용, 논리 좌측 시프트 결과가 레지스터에 기입됨. |
| **메모리 접근** | LW (Load Word) 읽기 지연 | 산출된 주소(`rs1 + imm`)가 Data Memory의 `addr` 포트에 인가됨. `MemRead=1` 활성화 후 메모리 내부 데이터가 출력 버스로 전송되며, `MemtoReg=1`에 의해 레지스터에 정상 기입됨. |

---

### 3.3 S-Type Instructions (Store)
S-Type 명령어는 레지스터에 저장된 데이터를 외부 Data Memory에 기입하기 위한 구조입니다. 대표적인 명령어로 `SW` (Store Word)가 있습니다.

#### 데이터패스(Datapath) 메커니즘

![S-Type Datapath](./images/Stype_1.png)

| 진행 단계 | 동작 명칭 | 상세 하드웨어 동작 |
| :---: | :--- | :--- |
| **1** | **Address Calculation** | 명령어 내에 분산되어 있는 즉치값 필드(bits 31:25 및 bits 11:7)를 Imm Gen 모듈이 취합하여 32비트 부호 확장 주소 오프셋을 생성합니다. ALU는 `rs1`에서 읽어온 기저 주소(Base Address)와 이 오프셋을 더하여 최종 메모리 타깃 주소를 계산합니다. |
| **2** | **Data Path Routing** | `rs2`(bits 24:20) 필드를 통해 레지스터 파일에서 읽어온 `Read Data 2` 값이 Data Memory의 `Write Data` 버스로 직접 연결됩니다. |
| **3** | **Control Signals** | `MemWrite` 신호가 1로 활성화되어 클록 에지에서 데이터가 메모리에 영구 기록되도록 유도합니다. 해당 타입은 레지스터 쓰기를 수행하지 않으므로 `RegWrite` 신호는 하드웨어적으로 0으로 차단됩니다. |

#### 시뮬레이션 결과 및 파형 분석

![S-Type Simulation](./images/Stype_2.png)

| 검증 그룹 | 세부 검증 항목 | 파형 분석 결과 및 하드웨어 동작 |
| :--- | :--- | :--- |
| **주소 연산** | 베이스 주소 + 오프셋 검증 | 분산된 즉치값 필드가 정확히 조합되어 `rs1` 베이스 주소와 가산되며, 타깃 메모리 주소가 `addr` 포트에 흔들림 없이 인가됨. |
| **메모리 기입** | MemWrite 타이밍 및 정합성 | `MemWrite` 신호가 High 레벨인 사이클 구간에서 클록 에지에 동기화되어 `rs2` 버스의 데이터가 해당 메모리 주소 영역에 정확히 오버라이트(Overwrite)됨. |
| **보안 유지** | RegWrite 차단 확인 | Store 명령어 실행 중 `RegWrite` 신호가 Low(0) 상태를 완벽히 유지하여, Register File 내부 데이터의 의도치 않은 오염을 방지함. |

---

### 3.4 B-Type Instructions (Branch)
B-Type 명령어는 조건에 따라 프로그램의 실행 흐름을 제어하는 조건부 분기 명령어입니다. (`BEQ`, `BNE`, `BLT`, `BGE` 등)

#### 데이터패스(Datapath) 메커니즘

![B-Type Datapath](./images/Btype_1.png)

| 진행 단계 | 동작 명칭 | 상세 하드웨어 동작 |
| :---: | :--- | :--- |
| **1** | **Branch Target Address Calculation** | 현재 PC 값과 명령어에서 추출된 12비트 즉치값(1비트 왼쪽 시프트 및 부호 확장 적용)을 별도의 가산기를 통해 합산하여 분기 목적지 주소(`PC + Imm`)를 생성합니다. |
| **2** | **Condition Evaluation** | Register File에서 인출된 `Read Data 1`과 `Read Data 2`를 ALU로 입력시켜 가산/감산을 통해 두 값이 같은지 혹은 대소 관계가 어떠한지 판별합니다. 조건이 성립되면 ALU의 `Zero` 플래그 또는 내부 비교 신호가 활성화됩니다. |
| **3** | **Next PC Selection** | Control Unit의 `Branch` 제어 신호와 ALU의 조건 성립 신호가 AND 게이트를 통과하여 `PCSrc` 신호를 형성합니다. 조건이 참(`btaken = 1`)이면 다음 PC 값으로 `PC + Imm` 주소가 멀티플렉서(MUX)를 통해 선택되고, 거짓이면 `PC + 4`가 선택됩니다. |

#### 시뮬레이션 결과 및 파형 분석

![B-Type Simulation](./images/Btype_2.png)

| 검증 그룹 | 세부 검증 항목 | 파형 분석 결과 및 하드웨어 동작 |
| :--- | :--- | :--- |
| **조건 판별** | ALU 비교 로직 및 플래그 | `rs1`과 `rs2` 데이터의 ALU 내부 감산 결과에 따라 분기 성립 여부를 결정하는 `btaken`(또는 `Zero`) 플래그 신호가 즉각적으로 전이됨을 확인함. |
| **분기 점프** | PC 비연속 갱신 (Taken) | 조건이 참일 때 `PCSrc=1`로 제어되어, PC 레지스터가 `PC + 4`로 증가하지 않고 `PC + imm`으로 산출된 목적지 주소로 비연속 점프(Jump)하는 현상이 검증됨. |
| **분기 무시** | 순차 실행 유지 (Not Taken) | 조건이 거짓일 때 `PCSrc=0`이 유지되며, 분기 주소를 무시하고 정상적으로 순차적 `PC + 4` 주소의 다음 명령어를 인출함. |

---

### 3.5 U-Type Instructions (LUI / AUIPC)
U-Type 명령어는 상위 20비트 대형 즉치값 데이터를 다루기 위해 할당된 특수 구조입니다.

#### 데이터패스(Datapath) 메커니즘

| 명령어 | 상세 하드웨어 동작 |
| :--- | :--- |
| **LUI (Load Upper Immediate)** | 명령어의 bits 31:12에 위치한 20비트 즉치값을 32비트 데이터의 상위 20비트로 배치하고 하위 12비트는 0으로 채운 뒤, ALU 연산을 우회하거나 그대로 통과시켜 목적지 레지스터 `rd`에 직접 로드합니다. |
| **AUIPC (Add Upper Immediate to PC)** | 상위 20비트 즉치값을 형성한 뒤, 현재 가리키고 있는 PC 값과 합산하여 주소를 계산하고 그 결과를 `rd`에 저장하여 상대 주소 지정을 가능하게 합니다. |

#### 시뮬레이션 결과 및 파형 분석

![U-Type Simulation](./images/Utype_2.png)

| 검증 그룹 | 세부 검증 항목 | 파형 분석 결과 및 하드웨어 동작 |
| :--- | :--- | :--- |
| **상위 데이터 래치** | LUI 즉치값 로드 상태 | 20비트 즉치값이 상위 비트(31:12) 버스 라인에 적재되고, 하위 12비트는 명확히 0으로 클리어된 상태로 타깃 레지스터 `rd`에 기입됨. |
| **PC 오프셋 연산** | AUIPC 상대 주소 계산 | 상위 비트에 배치된 즉치값과 현재 명령어가 실행되는 `PC` 값이 전용 가산기(혹은 ALU)를 거쳐 오차 없이 합산되며, 산출된 주소값이 `rd`에 기록됨. |

---

### 3.6 Jump Instructions (JAL / JALR)

점프 명령어는 프로그램 카운터(PC)를 비연속적인 주소로 갱신하여 무조건 분기 및 서브루틴 호출을 수행하며, 동시에 복귀 주소(`PC + 4`)를 레지스터에 저장(Link)하는 동작을 단일 사이클 내에 수행합니다. 

#### 1. JAL (Jump and Link) 명령어
J-Type 포맷을 사용하며, 현재 PC 값을 기준으로 오프셋을 더해 상대적인 타깃 주소를 계산합니다.

![JAL Datapath](./images/JAL_Datapath.png)

| 동작 파트 | 데이터패스 상세 메커니즘 |
| :--- | :--- |
| **타깃 주소 연산** | 명령어에 인코딩된 20비트 즉치값(imm[20\|10:1\|11\|19:12])을 Immediate Generator 모듈에서 32비트로 부호 확장(Sign-Extension)합니다. 이 오프셋 값과 현재 PC 값을 전용 가산기(Adder)를 통해 합산하여 최종 타깃 주소(`PC + imm`)를 산출합니다. |
| **Link 동작 (복귀 주소 저장)** | 점프가 수행되기 전, 원래 다음으로 실행되어야 할 명령어의 주소인 `PC + 4` 값을 별도의 가산기에서 계산하여 Register File의 목적지 레지스터(`rd`)에 기입합니다. 이때 `RegWrite` 제어 신호가 1로 활성화됩니다. |
| **PC 갱신** | Control Unit의 `Jump` 신호가 1로 활성화되어, 다음 클록 상승 에지(Rising Edge)에서 멀티플렉서(MUX)를 거친 타깃 주소(`PC + imm`)가 PC 레지스터에 래치(Latch)됩니다. |

---

#### 2. JALR (Jump and Link Register) 명령어
I-Type 포맷을 사용하며, 레지스터에 저장된 베이스 주소(Base Address)를 바탕으로 오프셋을 더해 절대 주소로 분기합니다.

![JALR Datapath](./images/JALR_Datapath.png)

| 동작 파트 | 데이터패스 상세 메커니즘 |
| :--- | :--- |
| **타깃 주소 연산** | 명령어의 상위 12비트 즉치값을 추출해 부호 확장합니다. Register File에서 인출한 `rs1` 데이터 값과 부호 확장된 즉치값을 ALU로 전달하여 덧셈(`rs1 + imm`) 연산을 수행합니다. RISC-V 규격에 맞추어 연산된 주소의 최하위 비트(LSB)는 하드웨어적으로 0으로 마스킹(Masking) 처리됩니다. |
| **Link 동작 (복귀 주소 저장)** | JAL과 동일하게 `PC + 4` 값을 Register File의 `rd` 레지스터에 저장합니다. 순수 분기 목적으로만 사용할 경우 `rd`를 0번 레지스터(`x0`)로 지정하여 쓰기 동작을 무효화합니다. |
| **PC 갱신** | ALU의 연산 결과(`rs1 + imm`)가 PC 입력 멀티플렉서(MUX)를 거쳐 다음 클록 에지에 PC 레지스터로 업데이트됩니다. |

#### JAL / JALR 시뮬레이션 결과 및 파형 분석 종합

![JALR Simulation](./images/JALR_Simulation.png)

| 검증 그룹 | 세부 검증 항목 | 파형 분석 결과 및 하드웨어 동작 |
| :--- | :--- | :--- |
| **타깃 주소 전이** | 제어 신호 및 MUX 동작 | `Jump` 제어 신호가 High(1) 레벨로 인가될 때, PC 입력 멀티플렉서가 즉각 절체되어 다음 클록 사이클에 가산기에서 연산된 타깃 주소로 `pc`가 전이됨을 확인. |
| **복귀 주소 래치** | Link(PC+4) 기입 동작 | 점프 발생과 동시에 Register File의 쓰기 데이터 버스(`wdata`)에 `PC + 4` 값이 인가됨. `RegWrite=1` 제어에 의해 서브루틴 종료 후 되돌아올 주소가 지정된 레지스터(`rd`)에 안전하게 저장됨. |
| **절대 주소 연산** | JALR 베이스 및 오프셋 가산 | `rs1` 버스에 실린 동적 베이스 주소와 부호 확장된 즉치값 오프셋이 ALU를 거쳐 올바른 타깃 절대 주소로 산출되어 출력되는 데이터 흐름을 검증함. |
| **단일 사이클 병렬성** | 타깃 갱신 및 Link 기록 동시성 | 계산된 타깃 주소의 PC 갱신 동작과 `PC + 4` 주소의 레지스터 기록(Write-Back) 동작이 하드웨어 충돌이나 딜레이 없이 단일 클록 에지에서 동시에 병렬 완료됨을 설계 규격에 맞게 입증함. |

---

## 4. 개발 환경 및 검증 방법 (Environment & Verification)

* **설계 언어:** SystemVerilog / Verilog HDL
* **합성 및 시뮬레이션 도구:** AMD Xilinx Vivado Design Suite
* **검증 방식:** 테스트벤치(Testbench) 내에 기계어 코드로 변환된 프로그램 바이너리를 Instruction Memory에 프리로드(Pre-load)한 뒤, 시간 흐름에 따른 레지스터 파일 내부 상태 전이 및 데이터 메모리의 I/O 변화를 관찰하는 기능적 검증(Functional Verification)을 수행했습니다.