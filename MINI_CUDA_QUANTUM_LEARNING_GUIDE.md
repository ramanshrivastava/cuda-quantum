# Mini CUDA-Quantum Design Guide
## Based on CUDA-Q Codebase Analysis

> A comprehensive, historically-grounded learning framework for understanding and implementing a quantum-classical compiler from scratch

---

## Quick Reference

### What's in CUDA-Quantum (Full Version)
- **Total Code:** ~240,000 lines (C++/Python)
- **Main Components:** 4 (Frontend, Optimizer, Runtime, Tools)
- **MLIR Dialects:** 2 (Quake, CC)
- **Optimization Passes:** 62
- **Quantum Backends:** 6+ (cuStateVec, cuTensorNet, cuDensityMat, QPP, Stim, etc.)
- **Platforms:** 8+ (Local, MQPU, Orca, QuEra, Pasqal, FermionIQ, etc.)

### What Your Mini Version Should Have
- **Target Size:** 15,000-25,000 lines of C++
- **Core Components:** 4 (Lexer, Parser, Compiler, VM/Simulator)
- **Basic Quantum Gates:** 10-15 (H, X, Y, Z, CNOT, T, S, RX, RY, RZ, etc.)
- **Qubits:** 5-10 (state vector simulation)
- **Measurement:** Basic computational basis
- **Classical Integration:** Simple variable support
- **Memory:** Simple malloc/free (no GC initially)

---

## Architecture Overview

```
C++ Quantum Source Code
         ↓
    LEXER/TOKENIZER      (500-800 lines)
         ↓
    PARSER               (2,000-3,000 lines)
         ↓
    AST
         ↓
    IR BUILDER           (3,000-5,000 lines)
  ├─ Quantum IR (Quake-like)
  ├─ Classical IR
  └─ Type System
         ↓
    OPTIMIZER            (2,000-3,000 lines)
  ├─ Circuit Simplification
  ├─ Gate Fusion
  └─ Constant Propagation
         ↓
    Quantum IR
         ↓
    SIMULATOR/VM         (4,000-6,000 lines)
  ├─ State Vector Simulator
  ├─ Measurement
  └─ Classical Execution
         ↓
    Results
```

---

## Component Design Details

### 1. LEXER/TOKENIZER (500-800 lines)

**Purpose:** Convert quantum C++ source → token stream

**Tokens to recognize:**

**Keywords:**
- Quantum: `__qpu__`, `kernel`, `qubit`, `qreg`, `measure`
- Classical: `int`, `float`, `double`, `void`, `return`, `if`, `else`, `for`, `while`
- Control: `ctrl`, `adjoint`

**Quantum Gates:**
- Single-qubit: `h`, `x`, `y`, `z`, `t`, `s`, `rx`, `ry`, `rz`
- Two-qubit: `cnot`, `cx`, `cz`, `swap`
- Custom: User-defined gates

**Operators:**
- Arithmetic: `+`, `-`, `*`, `/`
- Comparison: `==`, `!=`, `<`, `>`, `<=`, `>=`
- Assignment: `=`
- Quantum apply: `<`gate`>(`qubit`)`

**Delimiters:**
- `(`, `)`, `{`, `}`, `[`, `]`, `;`, `,`, `.`

**Simplified Implementation:**
```cpp
enum TokenType {
    // Keywords
    TOK_KERNEL, TOK_QUBIT, TOK_QREG, TOK_MEASURE,
    TOK_INT, TOK_FLOAT, TOK_RETURN,
    TOK_IF, TOK_ELSE, TOK_FOR, TOK_WHILE,

    // Quantum Gates
    TOK_H, TOK_X, TOK_Y, TOK_Z, TOK_CNOT,
    TOK_RX, TOK_RY, TOK_RZ,

    // Literals
    TOK_IDENTIFIER, TOK_NUMBER, TOK_STRING,

    // Operators
    TOK_PLUS, TOK_MINUS, TOK_MULT, TOK_DIV,
    TOK_ASSIGN, TOK_EQ, TOK_NE,

    // Delimiters
    TOK_LPAREN, TOK_RPAREN, TOK_LBRACE, TOK_RBRACE,
    TOK_SEMICOLON, TOK_COMMA,

    TOK_EOF
};

struct Token {
    TokenType type;
    std::string value;
    int line;
    int column;
};

class Lexer {
    const char* source;
    size_t pos;
    int line;
    int column;

public:
    Token nextToken();
    Token peekToken();
    bool isKeyword(const std::string& str);
    bool isGate(const std::string& str);
};
```

**Key function:** `tokenize(source_code) → vector<Token>`

**Reference:** `/home/user/cuda-quantum/lib/Frontend/nvqpp/` (AST traversal starts here)

---

### 2. PARSER (2,000-3,000 lines)

**Purpose:** Convert tokens → Abstract Syntax Tree (AST)

**Parse top-level constructs:**

**Quantum Constructs:**
```cpp
// Quantum kernel definition
__qpu__ void bellPair() {
    qubit q1, q2;
    h(q1);
    cx(q1, q2);
}

// Quantum register
qreg<4> qubits;

// Measurement
auto result = measure(q);
```

**Classical Constructs:**
```cpp
// Variable declaration
int count = 0;
float angle = 3.14;

// Control flow
if (count > 0) { ... }
for (int i = 0; i < n; i++) { ... }
while (condition) { ... }
```

**Mixed Quantum-Classical:**
```cpp
__qpu__ void grover(int iterations) {
    qreg<4> qubits;

    // Superposition
    for (int i = 0; i < 4; i++) {
        h(qubits[i]);
    }

    // Grover iterations
    for (int iter = 0; iter < iterations; iter++) {
        // Oracle
        oracle(qubits);

        // Diffusion
        diffusion(qubits);
    }

    // Measurement
    auto results = measure(qubits);
}
```

**AST Node Types:**

```cpp
enum NodeType {
    // Quantum nodes
    NODE_KERNEL,        // Quantum kernel definition
    NODE_QUBIT_DECL,    // qubit declaration
    NODE_QREG_DECL,     // qreg declaration
    NODE_GATE_APPLY,    // Gate application
    NODE_MEASURE,       // Measurement
    NODE_CTRL,          // Controlled gate
    NODE_ADJOINT,       // Adjoint gate

    // Classical nodes
    NODE_VAR_DECL,      // Variable declaration
    NODE_ASSIGN,        // Assignment
    NODE_BINARY_OP,     // Binary operation
    NODE_CALL,          // Function call
    NODE_IF,            // If statement
    NODE_FOR,           // For loop
    NODE_WHILE,         // While loop
    NODE_RETURN,        // Return statement

    // Expressions
    NODE_IDENTIFIER,    // Variable reference
    NODE_LITERAL,       // Constant value
    NODE_SUBSCRIPT,     // Array indexing (qubits[i])
};

class ASTNode {
public:
    NodeType type;
    virtual ~ASTNode() = default;
};

class KernelNode : public ASTNode {
public:
    std::string name;
    std::vector<std::pair<std::string, Type>> params;
    std::vector<std::unique_ptr<ASTNode>> body;
};

class QubitDeclNode : public ASTNode {
public:
    std::string name;
    int size;  // 1 for single qubit, >1 for register
};

class GateApplyNode : public ASTNode {
public:
    std::string gateName;
    std::vector<std::unique_ptr<ASTNode>> targets;  // Target qubits
    std::vector<std::unique_ptr<ASTNode>> params;   // Gate parameters (angles)
};

class MeasureNode : public ASTNode {
public:
    std::unique_ptr<ASTNode> target;  // Qubit to measure
};
```

**Simplified approach:**
- Use **recursive descent parsing**
- Simple operator precedence (precedence climbing)
- No complex error recovery initially

**Key functions:**
```cpp
class Parser {
    std::vector<Token> tokens;
    size_t pos;

public:
    std::unique_ptr<ASTNode> parse();
    std::unique_ptr<ASTNode> parseKernel();
    std::unique_ptr<ASTNode> parseStatement();
    std::unique_ptr<ASTNode> parseExpression();
    std::unique_ptr<ASTNode> parseGateApply();
    std::unique_ptr<ASTNode> parseMeasure();
};
```

**Reference:** `/home/user/cuda-quantum/lib/Frontend/nvqpp/ConvertStmt.cpp`, `ConvertExpr.cpp`

---

### 3. IR BUILDER (3,000-5,000 lines)

**Purpose:** Walk AST, generate Quantum IR (similar to Quake MLIR)

**Quantum IR Design (Inspired by Quake):**

```
// High-level Quake-like IR

// Quantum types
!qubit = type                    // Single qubit reference
!qreg<N> = type                  // Register of N qubits
!measure_result = type           // Measurement result

// Quantum operations
%q0 = quake.alloca !qubit                          // Allocate qubit
%qr = quake.alloca !qreg<4>                        // Allocate 4-qubit register
%q1 = quake.extract %qr[0] : !qreg<4> -> !qubit    // Extract qubit from register

quake.h %q0                                        // Hadamard gate
quake.x %q1                                        // Pauli-X gate
quake.cx %q0, %q1                                  // CNOT gate
quake.rx(%angle) %q0                               // Rotation-X gate

%result = quake.mz %q0 : !measure_result           // Measure in Z basis

quake.dealloc %q0                                  // Deallocate qubit
```

**IR Data Structures:**

```cpp
enum IROpcode {
    // Quantum memory
    IR_ALLOC_QUBIT,      // Allocate qubit
    IR_DEALLOC_QUBIT,    // Deallocate qubit
    IR_EXTRACT_QUBIT,    // Extract from register

    // Single-qubit gates
    IR_GATE_H,           // Hadamard
    IR_GATE_X,           // Pauli-X
    IR_GATE_Y,           // Pauli-Y
    IR_GATE_Z,           // Pauli-Z
    IR_GATE_S,           // S gate
    IR_GATE_T,           // T gate
    IR_GATE_RX,          // Rotation-X
    IR_GATE_RY,          // Rotation-Y
    IR_GATE_RZ,          // Rotation-Z

    // Two-qubit gates
    IR_GATE_CNOT,        // CNOT
    IR_GATE_CZ,          // Controlled-Z
    IR_GATE_SWAP,        // SWAP

    // Measurement
    IR_MEASURE,          // Measure qubit

    // Classical operations
    IR_LOAD,             // Load variable
    IR_STORE,            // Store variable
    IR_ADD,              // Addition
    IR_SUB,              // Subtraction
    IR_MUL,              // Multiplication
    IR_DIV,              // Division

    // Control flow
    IR_JUMP,             // Unconditional jump
    IR_BRANCH,           // Conditional branch
    IR_RETURN,           // Return from kernel
};

struct IRInstruction {
    IROpcode opcode;
    int target;          // Target qubit ID
    int control;         // Control qubit ID (for controlled gates)
    double param;        // Gate parameter (for rotations)
    int result;          // Result register (for measurements)
};

class IRBuilder {
    std::vector<IRInstruction> instructions;
    std::map<std::string, int> qubitMap;      // Name -> qubit ID
    std::map<std::string, int> variableMap;   // Name -> variable slot
    int nextQubitID;
    int nextVarID;

public:
    void visit(ASTNode* node);
    void emitInstruction(IROpcode op, int target, int control = -1, double param = 0.0);

    // Quantum operations
    int allocQubit(const std::string& name);
    void emitGate(const std::string& gate, int target, double param = 0.0);
    void emitCNOT(int control, int target);
    int emitMeasure(int target);

    // Classical operations
    void emitLoad(const std::string& varName);
    void emitStore(const std::string& varName, double value);

    std::vector<IRInstruction> getIR() { return instructions; }
};
```

**Key functions:**
```cpp
void IRBuilder::visit(ASTNode* node) {
    switch (node->type) {
        case NODE_KERNEL:
            visitKernel(static_cast<KernelNode*>(node));
            break;
        case NODE_QUBIT_DECL:
            visitQubitDecl(static_cast<QubitDeclNode*>(node));
            break;
        case NODE_GATE_APPLY:
            visitGateApply(static_cast<GateApplyNode*>(node));
            break;
        case NODE_MEASURE:
            visitMeasure(static_cast<MeasureNode*>(node));
            break;
        // ... other node types
    }
}
```

**Reference:** `/home/user/cuda-quantum/include/cudaq/Optimizer/Dialect/Quake/QuakeOps.td`

---

### 4. OPTIMIZER (2,000-3,000 lines)

**Purpose:** Optimize quantum circuits and classical code

**Essential Optimization Passes (vs 62 in CUDA-Q):**

**Phase 1: Basic Optimizations (5 passes)**

1. **Gate Cancellation**
   - Remove adjacent inverse gates: `X-X`, `H-H`, `CNOT-CNOT`
   ```
   Before: H - X - X - H
   After:  (removed, net identity)
   ```

2. **Constant Propagation**
   - Fold constant classical expressions
   ```
   Before: int x = 2 + 3; ry(x * 0.1, q);
   After:  ry(0.5, q);
   ```

3. **Dead Code Elimination**
   - Remove unused qubits and variables
   ```
   Before: qubit q0, q1; h(q0);  // q1 unused
   After:  qubit q0; h(q0);
   ```

4. **Single-Qubit Gate Fusion**
   - Combine consecutive single-qubit rotations
   ```
   Before: RZ(a, q) - RX(b, q) - RZ(c, q)
   After:  U3(a, b, c, q)  // Single universal gate
   ```

5. **Measurement Deferral**
   - Move measurements to end of circuit
   ```
   Before: mz(q0); h(q1); mz(q1);
   After:  h(q1); mz(q0); mz(q1);
   ```

**Optimization Data Structures:**

```cpp
class CircuitOptimizer {
    std::vector<IRInstruction>& ir;

public:
    CircuitOptimizer(std::vector<IRInstruction>& instructions)
        : ir(instructions) {}

    // Optimization passes
    void gateCancellation();
    void constantPropagation();
    void deadCodeElimination();
    void gateCommutation();
    void measurementDeferral();

    // Helper methods
    bool areInverse(IROpcode op1, IROpcode op2);
    bool canCommute(const IRInstruction& a, const IRInstruction& b);
    std::vector<int> findLiveQubits();

    void optimize() {
        gateCancellation();
        constantPropagation();
        gateCommutation();
        deadCodeElimination();
        measurementDeferral();
    }
};
```

**Example Optimization:**

```cpp
void CircuitOptimizer::gateCancellation() {
    std::vector<IRInstruction> optimized;

    for (size_t i = 0; i < ir.size(); i++) {
        // Check if next instruction cancels this one
        if (i + 1 < ir.size() &&
            areInverse(ir[i].opcode, ir[i+1].opcode) &&
            ir[i].target == ir[i+1].target) {
            // Skip both instructions
            i++;
            continue;
        }
        optimized.push_back(ir[i]);
    }

    ir = std::move(optimized);
}

bool CircuitOptimizer::areInverse(IROpcode op1, IROpcode op2) {
    // Self-inverse gates
    if (op1 == op2 && (op1 == IR_GATE_H || op1 == IR_GATE_X ||
                       op1 == IR_GATE_Y || op1 == IR_GATE_Z ||
                       op1 == IR_GATE_CNOT)) {
        return true;
    }
    return false;
}
```

**Reference:** `/home/user/cuda-quantum/lib/Optimizer/Transforms/` (62 optimization passes)

---

### 5. SIMULATOR/VM (4,000-6,000 lines)

**Purpose:** Execute quantum circuits via state vector simulation

**State Vector Simulation:**

For N qubits, maintain a state vector of size 2^N complex amplitudes:
```
|ψ⟩ = α₀|000⟩ + α₁|001⟩ + α₂|010⟩ + ... + α₇|111⟩
```

**Core Data Structures:**

```cpp
#include <complex>
#include <vector>
#include <map>

using Complex = std::complex<double>;

class QuantumSimulator {
    int numQubits;
    std::vector<Complex> stateVector;  // Size: 2^numQubits
    std::map<int, int> qubitMap;       // Logical qubit ID -> physical index
    std::map<std::string, double> classicalVars;

public:
    QuantumSimulator(int nQubits) : numQubits(nQubits) {
        stateVector.resize(1 << nQubits);
        stateVector[0] = 1.0;  // Initialize to |000...0⟩
    }

    // Quantum operations
    void applyH(int qubit);
    void applyX(int qubit);
    void applyY(int qubit);
    void applyZ(int qubit);
    void applyRX(int qubit, double theta);
    void applyRY(int qubit, double theta);
    void applyRZ(int qubit, double theta);
    void applyCNOT(int control, int target);

    // Measurement
    int measure(int qubit);
    std::map<std::string, int> measureAll();

    // Execution
    void execute(const std::vector<IRInstruction>& ir);

    // State access
    const std::vector<Complex>& getState() const { return stateVector; }
    double getProbability(int basis_state) const;
};
```

**Gate Implementation (Single-Qubit):**

```cpp
void QuantumSimulator::applyH(int qubit) {
    const double invSqrt2 = 1.0 / std::sqrt(2.0);

    for (int i = 0; i < stateVector.size(); i++) {
        // Check if qubit is in |0⟩ or |1⟩ for this basis state
        if ((i & (1 << qubit)) == 0) {
            // Qubit is |0⟩
            int j = i | (1 << qubit);  // Corresponding |1⟩ state

            Complex alpha = stateVector[i];
            Complex beta = stateVector[j];

            stateVector[i] = invSqrt2 * (alpha + beta);
            stateVector[j] = invSqrt2 * (alpha - beta);
        }
    }
}

void QuantumSimulator::applyX(int qubit) {
    for (int i = 0; i < stateVector.size(); i++) {
        if ((i & (1 << qubit)) == 0) {
            int j = i | (1 << qubit);
            std::swap(stateVector[i], stateVector[j]);
        }
    }
}

void QuantumSimulator::applyRZ(int qubit, double theta) {
    Complex phase0 = std::exp(Complex(0, -theta / 2.0));
    Complex phase1 = std::exp(Complex(0, theta / 2.0));

    for (int i = 0; i < stateVector.size(); i++) {
        if ((i & (1 << qubit)) == 0) {
            stateVector[i] *= phase0;
        } else {
            stateVector[i] *= phase1;
        }
    }
}
```

**Gate Implementation (Two-Qubit):**

```cpp
void QuantumSimulator::applyCNOT(int control, int target) {
    for (int i = 0; i < stateVector.size(); i++) {
        // Check if control qubit is |1⟩
        if ((i & (1 << control)) != 0) {
            // If so, flip target qubit
            if ((i & (1 << target)) == 0) {
                int j = i | (1 << target);
                std::swap(stateVector[i], stateVector[j]);
            }
        }
    }
}
```

**Measurement:**

```cpp
int QuantumSimulator::measure(int qubit) {
    // Calculate probability of measuring |0⟩
    double prob0 = 0.0;
    for (int i = 0; i < stateVector.size(); i++) {
        if ((i & (1 << qubit)) == 0) {
            prob0 += std::norm(stateVector[i]);
        }
    }

    // Measure (collapse state)
    double random = (double)rand() / RAND_MAX;
    int result = (random < prob0) ? 0 : 1;

    // Collapse state vector
    double norm = 0.0;
    for (int i = 0; i < stateVector.size(); i++) {
        bool qubitIsResult = ((i & (1 << qubit)) >> qubit) == result;
        if (!qubitIsResult) {
            stateVector[i] = 0.0;
        } else {
            norm += std::norm(stateVector[i]);
        }
    }

    // Renormalize
    double normFactor = 1.0 / std::sqrt(norm);
    for (auto& amplitude : stateVector) {
        amplitude *= normFactor;
    }

    return result;
}
```

**Execution Loop:**

```cpp
void QuantumSimulator::execute(const std::vector<IRInstruction>& ir) {
    for (const auto& instr : ir) {
        switch (instr.opcode) {
            case IR_GATE_H:
                applyH(instr.target);
                break;
            case IR_GATE_X:
                applyX(instr.target);
                break;
            case IR_GATE_Y:
                applyY(instr.target);
                break;
            case IR_GATE_Z:
                applyZ(instr.target);
                break;
            case IR_GATE_RX:
                applyRX(instr.target, instr.param);
                break;
            case IR_GATE_RY:
                applyRY(instr.target, instr.param);
                break;
            case IR_GATE_RZ:
                applyRZ(instr.target, instr.param);
                break;
            case IR_GATE_CNOT:
                applyCNOT(instr.control, instr.target);
                break;
            case IR_MEASURE:
                classicalVars["result_" + std::to_string(instr.target)] = measure(instr.target);
                break;
            // ... handle classical operations
        }
    }
}
```

**Reference:** `/home/user/cuda-quantum/runtime/nvqir/` (QIR implementation and simulators)

---

### 6. TYPE SYSTEM (500-1,000 lines)

**Purpose:** Type checking and type inference

**Quantum Types:**

```cpp
enum TypeKind {
    TYPE_VOID,
    TYPE_INT,
    TYPE_FLOAT,
    TYPE_DOUBLE,
    TYPE_QUBIT,        // Single qubit
    TYPE_QREG,         // Quantum register
    TYPE_MEASURE_RESULT,
};

class Type {
public:
    TypeKind kind;
    int size;  // For qreg: number of qubits

    Type(TypeKind k) : kind(k), size(1) {}
    Type(TypeKind k, int s) : kind(k), size(s) {}

    bool isQuantum() const {
        return kind == TYPE_QUBIT || kind == TYPE_QREG;
    }

    bool isClassical() const {
        return kind == TYPE_INT || kind == TYPE_FLOAT || kind == TYPE_DOUBLE;
    }
};

class TypeChecker {
    std::map<std::string, Type> symbolTable;

public:
    void declareVariable(const std::string& name, Type type);
    Type getType(const std::string& name);
    bool checkType(ASTNode* node);
    void inferTypes(ASTNode* ast);
};
```

**Type Checking Rules:**

```cpp
bool TypeChecker::checkGateApplication(GateApplyNode* node) {
    // Check that gate arguments are qubits
    for (const auto& target : node->targets) {
        Type t = getType(target);
        if (!t.isQuantum()) {
            throw TypeError("Gate can only be applied to qubits");
        }
    }

    // Check gate-specific requirements
    if (node->gateName == "cnot") {
        if (node->targets.size() != 2) {
            throw TypeError("CNOT requires exactly 2 qubits");
        }
    }

    return true;
}
```

**Reference:** `/home/user/cuda-quantum/include/cudaq/Optimizer/Dialect/Quake/QuakeTypes.td`

---

### 7. RUNTIME LIBRARY (1,000-2,000 lines)

**Purpose:** Provide quantum operations API for compiled code

**Header-only API (mini_cudaq.h):**

```cpp
#ifndef MINI_CUDAQ_H
#define MINI_CUDAQ_H

#include <complex>
#include <vector>
#include <map>

namespace mini_cudaq {

// Quantum types
class qubit {
    int id;
    friend class QuantumRuntime;
public:
    qubit();
    ~qubit();
    qubit(const qubit&) = delete;  // No copying!
    qubit& operator=(const qubit&) = delete;
};

template<int N>
class qreg {
    std::vector<qubit> qubits;
public:
    qreg() : qubits(N) {}
    qubit& operator[](int i) { return qubits[i]; }
    int size() const { return N; }
};

// Measurement result
struct measure_result {
    int value;  // 0 or 1
};

// Quantum gates
void h(qubit& q);
void x(qubit& q);
void y(qubit& q);
void z(qubit& q);
void s(qubit& q);
void t(qubit& q);

void rx(double theta, qubit& q);
void ry(double theta, qubit& q);
void rz(double theta, qubit& q);

void cnot(qubit& control, qubit& target);
void cx(qubit& control, qubit& target);  // Alias
void cz(qubit& control, qubit& target);

// Measurement
measure_result mz(qubit& q);

// Sampling
template<typename Kernel>
auto sample(Kernel&& kernel, int shots = 1000);

}  // namespace mini_cudaq

#endif
```

**Implementation (mini_cudaq.cpp):**

```cpp
#include "mini_cudaq.h"
#include "simulator.h"

namespace mini_cudaq {

static QuantumSimulator* runtime = nullptr;

void h(qubit& q) {
    if (!runtime) runtime = new QuantumSimulator(10);  // Max 10 qubits
    runtime->applyH(q.id);
}

void x(qubit& q) {
    if (!runtime) runtime = new QuantumSimulator(10);
    runtime->applyX(q.id);
}

void cnot(qubit& control, qubit& target) {
    if (!runtime) runtime = new QuantumSimulator(10);
    runtime->applyCNOT(control.id, target.id);
}

measure_result mz(qubit& q) {
    if (!runtime) runtime = new QuantumSimulator(10);
    int result = runtime->measure(q.id);
    return {result};
}

}  // namespace mini_cudaq
```

**Reference:** `/home/user/cuda-quantum/runtime/cudaq/` (CUDA-Q runtime API)

---

## Implementation Roadmap

### Phase 1: Basic Quantum Circuit Execution (Week 1-2, ~5,000 lines)

**Deliverables:**
1. Lexer (recognize quantum gates, qubits)
2. Parser (parse simple quantum circuits)
3. AST (basic node types)
4. IR Builder (emit gate sequences)
5. Simulator (5-qubit state vector)
6. Basic gates (H, X, Y, Z, CNOT)

**Test:**
```cpp
__qpu__ void bellPair() {
    qubit q0, q1;
    h(q0);
    cnot(q0, q1);
    mz(q0);
    mz(q1);
}
```

**Success Criteria:** Execute Bell pair, measure correlated results

---

### Phase 2: Classical-Quantum Integration (Week 2-3, +3,000 lines)

**Deliverables:**
1. Classical variable support (int, float)
2. Control flow (if, for, while)
3. Parameterized gates (RX, RY, RZ)
4. Classical-quantum mixed kernels

**Test:**
```cpp
__qpu__ void qft(int n) {
    qreg<4> qubits;

    for (int i = 0; i < n; i++) {
        h(qubits[i]);
        for (int j = i + 1; j < n; j++) {
            double angle = M_PI / (1 << (j - i));
            // Controlled rotation
            crz(angle, qubits[j], qubits[i]);
        }
    }
}
```

**Success Criteria:** Execute QFT, verify Fourier transform properties

---

### Phase 3: Optimization Passes (Week 3-4, +2,500 lines)

**Deliverables:**
1. Gate cancellation
2. Constant propagation
3. Dead code elimination
4. Gate commutation
5. Measurement deferral

**Test:**
```cpp
__qpu__ void optimizableCircuit() {
    qubit q0;
    h(q0);
    h(q0);  // Should be eliminated
    x(q0);
    x(q0);  // Should be eliminated
    z(q0);  // Only this gate should remain
}
```

**Success Criteria:** Optimized circuit has 1 gate (Z) instead of 5

---

### Phase 4: Advanced Features (Week 4-5, +3,000 lines)

**Deliverables:**
1. Controlled gates (general control)
2. Adjoint operations
3. Sampling (multiple shots)
4. Measurement statistics
5. Observable expectations

**Test:**
```cpp
__qpu__ void vqe() {
    qreg<4> qubits;

    // State preparation
    ry(theta[0], qubits[0]);
    ry(theta[1], qubits[1]);
    cnot(qubits[0], qubits[1]);

    // Measure Hamiltonian expectation
    auto energy = observe(hamiltonian, qubits);
}
```

**Success Criteria:** Estimate ground state energy of H₂ molecule

---

### Phase 5: Multi-Qubit Algorithms (Week 5-6, +2,000 lines)

**Deliverables:**
1. Grover's algorithm
2. Quantum Phase Estimation
3. Shor's algorithm (simplified)
4. Error mitigation (basic)

**Test:**
```cpp
__qpu__ void grover(int target) {
    qreg<4> qubits;

    // Superposition
    for (int i = 0; i < 4; i++) h(qubits[i]);

    // Grover iterations
    for (int iter = 0; iter < 3; iter++) {
        oracle(qubits, target);
        diffusion(qubits);
    }

    auto result = measure(qubits);
}
```

**Success Criteria:** Find target with >90% probability

---

### Phase 6: Performance & Advanced Simulation (Phase 2+)

**Deliverables:**
1. GPU acceleration (CUDA kernel for gates)
2. Tensor network simulation (for >20 qubits)
3. Noise modeling
4. Error correction (basic codes)

---

## Key Design Decisions for Mini Version

### 1. Simulation Approach
- **CUDA-Q uses:** cuQuantum (GPU-accelerated), Quantum++, Stim, TensorNet
- **Recommendation:** Start with CPU state vector (Eigen library), add GPU later

### 2. IR Design
- **CUDA-Q uses:** MLIR (Quake + CC dialects)
- **Recommendation:** Simplified custom IR (no MLIR dependency initially)

### 3. Optimization Strategy
- **CUDA-Q has:** 62 optimization passes
- **Recommendation:** 5-10 essential passes (gate cancellation, constant prop, etc.)

### 4. Type System
- **CUDA-Q uses:** Full MLIR type system
- **Recommendation:** Simple type checker (quantum vs classical)

### 5. Backend Support
- **CUDA-Q supports:** 8+ platforms (QPUs, simulators)
- **Recommendation:** Single local simulator initially

### 6. Language Support
- **CUDA-Q supports:** C++ and Python
- **Recommendation:** C++ only, add Python bindings later

---

## File Organization for Mini CUDA-Quantum

```
mini-cuda-quantum/
├── src/
│   ├── lexer/
│   │   ├── lexer.h              (Token definitions)
│   │   └── lexer.cpp            (500 lines)
│   │
│   ├── parser/
│   │   ├── ast.h                (AST node definitions)
│   │   ├── parser.h             (Parser interface)
│   │   └── parser.cpp           (2,500 lines)
│   │
│   ├── ir/
│   │   ├── ir.h                 (IR instruction definitions)
│   │   ├── builder.h            (IR builder)
│   │   └── builder.cpp          (3,500 lines)
│   │
│   ├── optimizer/
│   │   ├── optimizer.h          (Optimization passes)
│   │   └── optimizer.cpp        (2,500 lines)
│   │
│   ├── simulator/
│   │   ├── simulator.h          (Quantum simulator)
│   │   ├── statevector.cpp      (3,000 lines)
│   │   └── gates.cpp            (2,000 lines)
│   │
│   ├── runtime/
│   │   ├── mini_cudaq.h         (Public API)
│   │   ├── runtime.cpp          (1,500 lines)
│   │   └── builtins.cpp         (500 lines)
│   │
│   ├── type/
│   │   ├── type.h               (Type system)
│   │   └── typechecker.cpp      (1,000 lines)
│   │
│   └── main.cpp                 (Compiler driver, 500 lines)
│
├── include/
│   └── mini_cudaq/
│       ├── quantum.h            (User-facing quantum API)
│       └── types.h              (Public type definitions)
│
├── tests/
│   ├── unit/
│   │   ├── test_lexer.cpp
│   │   ├── test_parser.cpp
│   │   ├── test_optimizer.cpp
│   │   └── test_simulator.cpp
│   │
│   ├── integration/
│   │   ├── test_bell_pair.cpp
│   │   ├── test_qft.cpp
│   │   ├── test_grover.cpp
│   │   └── test_vqe.cpp
│   │
│   └── benchmarks/
│       ├── bench_simulator.cpp
│       └── bench_gates.cpp
│
├── examples/
│   ├── 01_bell_pair.cpp
│   ├── 02_ghz_state.cpp
│   ├── 03_qft.cpp
│   ├── 04_grover.cpp
│   ├── 05_vqe.cpp
│   └── 06_qpe.cpp
│
├── docs/
│   ├── adrs/                    (Architecture Decision Records)
│   │   ├── 001-ir-design.md
│   │   ├── 002-simulator-choice.md
│   │   └── ...
│   │
│   ├── comparisons/
│   │   ├── ir-comparison.md     (Mini vs CUDA-Q IR)
│   │   └── simulator-comparison.md
│   │
│   ├── references/
│   │   ├── cuda-q-refs.md       (CUDA-Q codebase references)
│   │   └── papers.md            (Academic papers)
│   │
│   └── checkpoints/
│       ├── phase1-checkpoint.md
│       └── ...
│
├── tools/
│   ├── visualizer/              (Circuit visualization)
│   ├── debugger/                (Step-through quantum debugger)
│   └── profiler/                (Performance profiler)
│
├── CMakeLists.txt
├── README.md
└── LEARNING_GUIDE.md
```

---

## Technology Stack

### Core Dependencies
```cmake
find_package(Eigen3 REQUIRED)           # Linear algebra
find_package(GoogleTest REQUIRED)      # Testing
```

### Optional Dependencies (Phase 2+)
```cmake
find_package(CUDA)                      # GPU acceleration
find_package(pybind11)                  # Python bindings
find_package(MLIR)                      # For advanced IR (optional)
```

---

## Testing Strategy

### Unit Tests (Per Component)
```cpp
TEST(LexerTest, TokenizeQuantumGates) {
    Lexer lexer("h(q0); cnot(q0, q1);");
    auto tokens = lexer.tokenize();
    EXPECT_EQ(tokens[0].type, TOK_H);
    EXPECT_EQ(tokens[3].type, TOK_CNOT);
}

TEST(SimulatorTest, BellPairEntanglement) {
    QuantumSimulator sim(2);
    sim.applyH(0);
    sim.applyCNOT(0, 1);

    // Expect state: 1/√2(|00⟩ + |11⟩)
    auto state = sim.getState();
    EXPECT_NEAR(std::abs(state[0]), 1.0/sqrt(2), 1e-10);
    EXPECT_NEAR(std::abs(state[3]), 1.0/sqrt(2), 1e-10);
}
```

### Integration Tests
```cpp
TEST(IntegrationTest, GroverAlgorithm) {
    const char* code = R"(
        __qpu__ void grover() {
            qreg<2> qubits;
            h(qubits[0]);
            h(qubits[1]);

            // Oracle for |11⟩
            cz(qubits[0], qubits[1]);

            // Diffusion
            h(qubits[0]);
            h(qubits[1]);
            x(qubits[0]);
            x(qubits[1]);
            cz(qubits[0], qubits[1]);
            x(qubits[0]);
            x(qubits[1]);
            h(qubits[0]);
            h(qubits[1]);
        }
    )";

    auto result = compile_and_run(code);
    EXPECT_GT(result.counts["11"], 800);  // Should find |11⟩ >80% of time
}
```

---

## Performance Expectations

### Simulation Performance
- **CUDA-Q (cuStateVec):** 10M gates/sec (GPU)
- **CUDA-Q (Quantum++):** 100K gates/sec (CPU)
- **Mini version:** 10K-50K gates/sec (CPU, Eigen)

### Qubit Capacity
- **CUDA-Q (cuStateVec):** 30-35 qubits
- **CUDA-Q (cuTensorNet):** 100+ qubits
- **Mini version:** 10-15 qubits (state vector)

Focus on **correctness first, performance later**.

---

## Common Pitfalls to Avoid

1. **Complex number precision**
   - Use `std::complex<double>`, not `float`
   - Watch for numerical instabilities

2. **State vector indexing**
   - Bit ordering matters! MSB vs LSB
   - Test thoroughly with known states

3. **Gate matrices**
   - Verify gate definitions against standard references
   - Test unitarity: U†U = I

4. **Measurement**
   - Proper state collapse and renormalization
   - Random number generation seed

5. **Optimization correctness**
   - Each pass should preserve semantics
   - Test with oracle circuits

6. **Memory management**
   - State vectors grow as O(2^N)
   - Watch for memory leaks in qubit allocation

---

## References

All paths are absolute paths to `/home/user/cuda-quantum`:

**To understand Frontend (AST → IR):**
- `/home/user/cuda-quantum/lib/Frontend/nvqpp/ASTBridge.cpp`
- `/home/user/cuda-quantum/lib/Frontend/nvqpp/ConvertStmt.cpp`
- `/home/user/cuda-quantum/lib/Frontend/nvqpp/ConvertExpr.cpp`

**To understand Quake IR:**
- `/home/user/cuda-quantum/include/cudaq/Optimizer/Dialect/Quake/QuakeOps.td`
- `/home/user/cuda-quantum/include/cudaq/Optimizer/Dialect/Quake/QuakeTypes.td`

**To understand Optimizations:**
- `/home/user/cuda-quantum/lib/Optimizer/Transforms/` (62 passes)
- Key passes: `DelayCanonicalize.cpp`, `LambdaLifting.cpp`, `LoopNormalize.cpp`

**To understand Simulation:**
- `/home/user/cuda-quantum/runtime/nvqir/` (QIR implementation)
- `/home/user/cuda-quantum/runtime/nvqir/custatevec/` (State vector simulator)

**To understand Runtime API:**
- `/home/user/cuda-quantum/runtime/cudaq/` (CUDA-Q API)
- `/home/user/cuda-quantum/include/cudaq/` (Public headers)

**To understand Compilation Pipeline:**
- `/home/user/cuda-quantum/tools/nvqpp/nvq++.in` (Compiler driver)
- `/home/user/cuda-quantum/tools/cudaq-quake/` (Frontend tool)
- `/home/user/cuda-quantum/tools/cudaq-opt/` (Optimizer tool)

---

## Historical Context & Evolution

### Quantum Computing Milestones
- **1982:** Feynman proposes quantum computers
- **1994:** Shor's algorithm (factoring)
- **1996:** Grover's algorithm (search)
- **2001:** First 7-qubit quantum computer (IBM)
- **2019:** Quantum supremacy (Google, 53 qubits)
- **2021:** CUDA Quantum development begins (NVIDIA)
- **2023:** CUDA Quantum open-sourced

### CUDA-Q Design Evolution
- **Early 2021:** Initial design (cuQuantum integration)
- **Mid 2021:** MLIR adoption decision (Quake dialect)
- **Late 2021:** Python API development
- **2022:** Multi-platform support (QPU backends)
- **2023:** Open-source release
- **2024:** Advanced features (noise modeling, error correction)

### Key Design Decisions (from CUDA-Q)

**1. Why MLIR?**
- Multi-level IR enables gradual lowering
- Reuse LLVM infrastructure
- Extensible dialect system

**2. Why Quake dialect?**
- Memory-semantics: Natural for C++ programmers
- Value-semantics: Enables optimizations
- Hybrid: Best of both worlds

**3. Why QIR?**
- Hardware-agnostic
- Industry standard
- LLVM compatibility

**4. Why cuQuantum?**
- NVIDIA GPU acceleration
- Production-grade performance
- Tensor network support for large circuits

---

## Phased Timeline with Historical Context

### Phase 1: Basic Quantum Circuit Simulation (Est. 2 weeks, ~5,000 lines)
**Historical Context:** Mimics early quantum simulators (QuTiP 2012, ProjectQ 2016)

| Commit | Feature | LOC | Learning Focus |
|--------|---------|-----|----------------|
| 1.1 | Lexer + basic tokens | 500 | Quantum gate tokenization |
| 1.2 | Parser + AST | 1,500 | Quantum circuit AST |
| 1.3 | IR builder | 1,500 | Gate sequence generation |
| 1.4 | State vector simulator | 1,500 | Quantum state evolution |

**Checkpoint 1:** Implement and verify Bell pair

---

### Phase 2: Classical-Quantum Integration (Est. 2 weeks, +3,000 lines)
**Historical Context:** Inspired by QCL (2000), Quipper (2013)

| Commit | Feature | LOC | Learning Focus |
|--------|---------|-----|----------------|
| 2.1 | Classical variables | 800 | Hybrid computing |
| 2.2 | Control flow | 1,000 | Loop unrolling |
| 2.3 | Parameterized gates | 800 | Gate parameters |
| 2.4 | Quantum registers | 400 | Multi-qubit management |

**Checkpoint 2:** Implement QFT

---

### Phase 3: Optimization (Est. 2 weeks, +2,500 lines)
**Historical Context:** Based on circuit optimization research (2010-2020)

| Commit | Feature | LOC | Learning Focus |
|--------|---------|-----|----------------|
| 3.1 | Gate cancellation | 500 | Identity elimination |
| 3.2 | Constant propagation | 600 | Classical optimization |
| 3.3 | Gate commutation | 700 | Quantum circuit rewriting |
| 3.4 | Measurement deferral | 700 | Deferred measurement principle |

**Checkpoint 3:** Verify optimization correctness

---

### Phase 4: Advanced Features (Est. 2 weeks, +3,000 lines)
**Historical Context:** Modern quantum algorithms (2015-2023)

| Commit | Feature | LOC | Learning Focus |
|--------|---------|-----|----------------|
| 4.1 | Controlled gates | 800 | Multi-qubit control |
| 4.2 | Sampling | 800 | Statistical measurement |
| 4.3 | Observable expectations | 800 | Hamiltonian measurement |
| 4.4 | VQE algorithm | 600 | Variational quantum eigensolver |

**Checkpoint 4:** Estimate H₂ ground state

---

### Phase 5: Algorithms (Est. 2 weeks, +2,000 lines)
**Historical Context:** Classic quantum algorithms

| Commit | Feature | LOC | Learning Focus |
|--------|---------|-----|----------------|
| 5.1 | Grover's algorithm | 600 | Amplitude amplification |
| 5.2 | QPE | 700 | Phase estimation |
| 5.3 | Shor's algorithm (simplified) | 700 | Quantum factoring |

**Checkpoint 5:** Factor 15 using Shor's

---

### Phase 6: Performance (Advanced)
**Historical Context:** GPU quantum simulation (2018-present)

| Commit | Feature | LOC | Learning Focus |
|--------|---------|-----|----------------|
| 6.1 | CUDA GPU kernels | 1,500 | GPU acceleration |
| 6.2 | Tensor networks | 2,000 | Large-scale simulation |
| 6.3 | Noise modeling | 1,000 | Realistic simulation |

---

## ADR Template (Each Major Commit Includes One)

```markdown
# ADR-XXX: [Decision Title]

**Status:** Accepted
**Date:** 2025-XX-XX
**Commit:** [hash]
**CUDA-Q Reference:** [file:line]

## Context
What problem are we solving?

## Decision
What approach did we choose?

### Code Example
```cpp
// Our mini-cuda-quantum implementation
[code snippet]
```

## Rationale

### Why This Approach?
1. Reason 1
2. Reason 2

### Alternatives Considered
- **Alternative A:** [why rejected]
- **Alternative B:** [why rejected]

## CUDA-Q Comparison

### What CUDA-Q Does
[Explanation + file references]

### What We're Doing Differently
[Simplifications + rationale]

## Historical Evolution
- **Early quantum simulators (2000s):** [approach]
- **Modern simulators (2015+):** [improvements]
- **CUDA-Q (2023):** [current state]

## Trade-offs

### Benefits
✅ Benefit 1
✅ Benefit 2

### Limitations
❌ Limitation 1
❌ Limitation 2

## Learning Outcomes
After this commit, you should understand:
1. [Concept 1]
2. [Concept 2]
3. [Concept 3]

## References
- CUDA-Q: `/home/user/cuda-quantum/[file]:[lines]`
- Paper: [Quantum computing paper]
- Algorithm: [Original paper/description]

## Exercises
1. [Hands-on exercise]
2. [Extension challenge]
3. [Debugging task]
```

---

## Learning Checkpoint Template

```markdown
# Phase X Checkpoint: [Phase Name]

## Self-Assessment Quiz

### Conceptual Understanding
1. **Question:** What is a quantum state vector?
   - **Answer:** A complex vector of dimension 2^N representing quantum state
   - **Reference:** `simulator.cpp:45`

2. **Question:** Why do we need gate optimization?
   - **Answer:** Reduce circuit depth, minimize errors, improve performance

### Code Comprehension
1. **Question:** How does CNOT gate work?
   ```cpp
   void QuantumSimulator::applyCNOT(int control, int target) {
       // ...
   }
   ```
   - **Answer:** Flips target qubit if control qubit is |1⟩

## Hands-On Exercises

### Exercise 1: Implement a New Gate
**Task:** Add the Toffoli (CCX) gate
**Difficulty:** ⭐⭐⭐☆☆
**Estimated Time:** 45 minutes
**Learning Goal:** Understand multi-controlled gates

**Hints:**
- Reference CNOT implementation
- Toffoli flips target if both controls are |1⟩

### Exercise 2: Debug the Code
**Task:** This quantum circuit produces wrong results. Find and fix the bug.
```cpp
void QuantumSimulator::applyH(int qubit) {
    const double invSqrt2 = 1.0 / sqrt(2.0);
    for (int i = 0; i < stateVector.size(); i += 2) {  // BUG!
        // ...
    }
}
```

## Comparative Analysis

### Mini vs CUDA-Q

| Aspect | Mini CUDA-Quantum | CUDA-Q | Why Different? |
|--------|-------------------|--------|----------------|
| IR | Custom IR | MLIR (Quake) | Learning focus, no MLIR dependency |
| Simulator | Eigen CPU | cuQuantum GPU | Simpler, CPU-only initially |
| Optimizations | 5 passes | 62 passes | Core optimizations only |

## Performance Benchmark
Run `make benchmark-phase-X`:

**Expectation:** 10K gates/sec on CPU
**Bottleneck:** State vector allocation
**CUDA-Q's Solution:** GPU acceleration (cuStateVec)

## Next Steps
Before Phase X+1, ensure you can:
- [ ] Explain quantum state evolution
- [ ] Implement a new quantum gate
- [ ] Optimize a simple circuit
- [ ] Measure and interpret results
```

---

## Tools for Learning

### 1. Circuit Visualizer
```bash
./tools/visualizer/show_circuit.py examples/bell_pair.cpp
# Shows: circuit diagram, state vector evolution, measurement statistics
```

### 2. Interactive Debugger
```bash
./tools/debugger/step_sim.py examples/grover.cpp
# Step through gate-by-gate execution, inspect state
```

### 3. Performance Profiler
```bash
./tools/profiler/compare.py examples/qft.cpp
# Compare with CUDA-Q cuStateVec performance
```

---

## Summary

Building a mini quantum compiler is a journey through:
- **Compiler design** (lexer, parser, IR, optimization)
- **Quantum computing** (gates, circuits, algorithms)
- **Numerical simulation** (state vectors, linear algebra)
- **Software engineering** (testing, profiling, optimization)

**Start small, test thoroughly, and gradually add complexity.**

The insights you'll gain about quantum-classical computing are invaluable!

---

## Recommended Reading Order

1. **Week 1:** Quantum computing basics (Nielsen & Chuang, Ch. 1-2)
2. **Week 2:** Quantum gates and circuits (Nielsen & Chuang, Ch. 4)
3. **Week 3:** Quantum algorithms (Grover, Shor, QFT)
4. **Week 4:** Compiler design (Dragon Book, Ch. 1-3)
5. **Week 5:** MLIR and IR design (MLIR documentation)
6. **Week 6:** Quantum simulation (Quantum++ documentation)

---

## Academic References

### Quantum Computing
- **Nielsen & Chuang:** "Quantum Computation and Quantum Information" (2000)
- **Grover's Algorithm:** L. Grover, "A fast quantum mechanical algorithm for database search" (1996)
- **Shor's Algorithm:** P. Shor, "Polynomial-Time Algorithms for Prime Factorization and Discrete Logarithms" (1994)
- **VQE:** A. Peruzzo et al., "A variational eigenvalue solver on a photonic quantum processor" (2014)

### Quantum Simulation
- **State Vector Simulation:** R. Raussendorf & H. Briegel, "A One-Way Quantum Computer" (2001)
- **Tensor Networks:** G. Vidal, "Efficient Classical Simulation of Slightly Entangled Quantum Computations" (2003)
- **cuQuantum:** NVIDIA cuQuantum documentation (2021)

### Quantum Languages & Compilers
- **QCL:** B. Ömer, "Quantum Programming in QCL" (2000)
- **Quipper:** A. Green et al., "Quipper: A Scalable Quantum Programming Language" (2013)
- **QIR:** "Quantum Intermediate Representation Specification" (2021)
- **MLIR:** C. Lattner et al., "MLIR: A Compiler Infrastructure for the End of Moore's Law" (2020)

### Circuit Optimization
- **Gate Cancellation:** A. Barenco et al., "Elementary gates for quantum computation" (1995)
- **Circuit Synthesis:** V. Shende et al., "Synthesis of quantum logic circuits" (2006)

---

## Good Luck!

Building a quantum-classical compiler from scratch is one of the most rewarding learning experiences in computer science. You'll gain deep insights into:
- How quantum computers work at the hardware level
- How compilers translate high-level code to executable instructions
- How to design and optimize domain-specific languages
- How to build production-grade simulation infrastructure

**Start with the basics, test extensively, and don't be afraid to simplify.**

The journey is as valuable as the destination! 🚀
