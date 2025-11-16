# Mini CUDA-Quantum: Proposed Project Structure

> Comprehensive directory structure, file organization, and documentation framework for building a quantum-classical compiler from scratch

---

## Complete Directory Tree

```
mini-cuda-quantum/
├── README.md                           # Project overview
├── LEARNING_GUIDE.md                   # How to use this project
├── HISTORICAL_TIMELINE.md              # Historical context mapping
├── CMakeLists.txt                      # Build configuration
├── LICENSE                             # Apache 2.0
├── .gitignore
│
├── docs/                               # Documentation
│   ├── adrs/                           # Architecture Decision Records
│   │   ├── README.md                   # ADR index
│   │   ├── 001-ir-design.md
│   │   ├── 002-simulator-architecture.md
│   │   ├── 003-optimization-passes.md
│   │   ├── 004-type-system.md
│   │   ├── 005-quantum-gates.md
│   │   ├── 006-measurement-strategy.md
│   │   ├── 007-classical-integration.md
│   │   ├── 008-memory-management.md
│   │   ├── 009-gpu-acceleration.md
│   │   └── 010-error-handling.md
│   │
│   ├── comparisons/                    # Mini vs CUDA-Q comparisons
│   │   ├── ir-comparison.md
│   │   ├── simulator-comparison.md
│   │   ├── optimization-comparison.md
│   │   ├── type-system-comparison.md
│   │   └── performance-comparison.md
│   │
│   ├── diagrams/                       # Architecture diagrams
│   │   ├── compilation-pipeline.svg
│   │   ├── ir-structure.svg
│   │   ├── simulator-architecture.svg
│   │   ├── gate-implementation.svg
│   │   └── optimization-flow.svg
│   │
│   ├── checkpoints/                    # Learning checkpoints
│   │   ├── phase1-checkpoint.md
│   │   ├── phase2-checkpoint.md
│   │   ├── phase3-checkpoint.md
│   │   ├── phase4-checkpoint.md
│   │   ├── phase5-checkpoint.md
│   │   └── phase6-checkpoint.md
│   │
│   ├── references/                     # External references
│   │   ├── cuda-q-codebase.md          # CUDA-Q file references
│   │   ├── papers.md                   # Academic papers
│   │   ├── quantum-computing.md        # QC resources
│   │   └── compiler-design.md          # Compiler resources
│   │
│   └── api/                            # API documentation
│       ├── lexer-api.md
│       ├── parser-api.md
│       ├── ir-api.md
│       ├── optimizer-api.md
│       ├── simulator-api.md
│       └── runtime-api.md
│
├── include/                            # Public headers
│   └── mini_cudaq/
│       ├── quantum.h                   # User-facing quantum API
│       ├── types.h                     # Public type definitions
│       ├── gates.h                     # Quantum gate declarations
│       ├── algorithms.h                # Quantum algorithms API
│       └── version.h                   # Version info
│
├── src/                                # Implementation
│   ├── lexer/                          # Phase 1.1
│   │   ├── lexer.h
│   │   ├── lexer.cpp               (~500 lines)
│   │   ├── token.h                 (~100 lines)
│   │   └── README.md               (Component guide)
│   │
│   ├── parser/                         # Phase 1.2
│   │   ├── ast.h                   (~300 lines)
│   │   ├── parser.h                (~200 lines)
│   │   ├── parser.cpp              (~2,000 lines)
│   │   ├── ast_visitor.h           (~150 lines)
│   │   ├── ast_printer.cpp         (~300 lines)
│   │   └── README.md
│   │
│   ├── ir/                             # Phase 1.3
│   │   ├── ir.h                    (~400 lines)
│   │   ├── instruction.h           (~200 lines)
│   │   ├── builder.h               (~300 lines)
│   │   ├── builder.cpp             (~3,000 lines)
│   │   ├── ir_printer.cpp          (~400 lines)
│   │   ├── ir_verifier.cpp         (~500 lines)
│   │   └── README.md
│   │
│   ├── type/                           # Phase 1.3
│   │   ├── type.h                  (~200 lines)
│   │   ├── type_system.h           (~150 lines)
│   │   ├── typechecker.h           (~200 lines)
│   │   ├── typechecker.cpp         (~1,000 lines)
│   │   └── README.md
│   │
│   ├── optimizer/                      # Phase 3
│   │   ├── optimizer.h             (~200 lines)
│   │   ├── pass.h                  (~150 lines)
│   │   ├── passes/
│   │   │   ├── gate_cancellation.cpp   (~500 lines)
│   │   │   ├── constant_prop.cpp       (~600 lines)
│   │   │   ├── dead_code_elim.cpp      (~400 lines)
│   │   │   ├── gate_commutation.cpp    (~700 lines)
│   │   │   └── measure_defer.cpp       (~700 lines)
│   │   ├── pass_manager.cpp        (~400 lines)
│   │   └── README.md
│   │
│   ├── simulator/                      # Phase 1.4
│   │   ├── simulator.h             (~300 lines)
│   │   ├── statevector.h           (~200 lines)
│   │   ├── statevector.cpp         (~2,500 lines)
│   │   ├── gates/
│   │   │   ├── single_qubit.cpp        (~1,000 lines)
│   │   │   ├── two_qubit.cpp           (~800 lines)
│   │   │   ├── parameterized.cpp       (~600 lines)
│   │   │   └── custom.cpp              (~300 lines)
│   │   ├── measurement.cpp         (~500 lines)
│   │   ├── executor.cpp            (~800 lines)
│   │   └── README.md
│   │
│   ├── runtime/                        # Phase 1.4
│   │   ├── runtime.h               (~200 lines)
│   │   ├── runtime.cpp             (~1,200 lines)
│   │   ├── qubit.h                 (~100 lines)
│   │   ├── qubit.cpp               (~200 lines)
│   │   ├── qreg.h                  (~150 lines)
│   │   ├── builtins.cpp            (~500 lines)
│   │   ├── sampling.cpp            (~400 lines)
│   │   └── README.md
│   │
│   ├── algorithms/                     # Phase 4-5
│   │   ├── vqe.h                   (~150 lines)
│   │   ├── vqe.cpp                 (~600 lines)
│   │   ├── grover.h                (~100 lines)
│   │   ├── grover.cpp              (~600 lines)
│   │   ├── qft.h                   (~100 lines)
│   │   ├── qft.cpp                 (~400 lines)
│   │   ├── qpe.h                   (~100 lines)
│   │   ├── qpe.cpp                 (~700 lines)
│   │   └── README.md
│   │
│   ├── gpu/                            # Phase 6 (optional)
│   │   ├── cuda_simulator.h        (~200 lines)
│   │   ├── cuda_simulator.cu       (~1,500 lines)
│   │   ├── kernels/
│   │   │   ├── single_qubit.cu         (~500 lines)
│   │   │   ├── two_qubit.cu            (~600 lines)
│   │   │   └── measurement.cu          (~400 lines)
│   │   └── README.md
│   │
│   ├── utils/                          # Utilities
│   │   ├── logger.h                (~100 lines)
│   │   ├── logger.cpp              (~200 lines)
│   │   ├── error.h                 (~100 lines)
│   │   ├── error.cpp               (~150 lines)
│   │   ├── math_utils.h            (~150 lines)
│   │   └── string_utils.h          (~100 lines)
│   │
│   └── main.cpp                        # Compiler driver (~500 lines)
│
├── tests/                              # Test suite
│   ├── unit/                           # Unit tests
│   │   ├── test_lexer.cpp          (~300 lines)
│   │   ├── test_parser.cpp         (~500 lines)
│   │   ├── test_ir_builder.cpp     (~400 lines)
│   │   ├── test_typechecker.cpp    (~300 lines)
│   │   ├── test_optimizer.cpp      (~600 lines)
│   │   ├── test_simulator.cpp      (~800 lines)
│   │   ├── test_gates.cpp          (~600 lines)
│   │   └── test_runtime.cpp        (~400 lines)
│   │
│   ├── integration/                    # Integration tests
│   │   ├── test_bell_pair.cpp      (~200 lines)
│   │   ├── test_ghz_state.cpp      (~200 lines)
│   │   ├── test_qft.cpp            (~300 lines)
│   │   ├── test_grover.cpp         (~400 lines)
│   │   ├── test_vqe.cpp            (~500 lines)
│   │   ├── test_qpe.cpp            (~400 lines)
│   │   └── test_optimization.cpp   (~600 lines)
│   │
│   ├── benchmarks/                     # Performance tests
│   │   ├── bench_simulator.cpp     (~300 lines)
│   │   ├── bench_gates.cpp         (~250 lines)
│   │   ├── bench_optimizer.cpp     (~200 lines)
│   │   └── bench_compiler.cpp      (~300 lines)
│   │
│   ├── fixtures/                       # Test data
│   │   ├── simple_circuit.qc
│   │   ├── optimizable_circuit.qc
│   │   ├── grover_circuit.qc
│   │   └── vqe_circuit.qc
│   │
│   └── CMakeLists.txt
│
├── examples/                           # Example quantum programs
│   ├── 01_hello_quantum.cpp        # Bell pair
│   ├── 02_ghz_state.cpp            # GHZ state
│   ├── 03_qft.cpp                  # Quantum Fourier Transform
│   ├── 04_grover.cpp               # Grover's algorithm
│   ├── 05_deutsch.cpp              # Deutsch algorithm
│   ├── 06_bernstein_vazirani.cpp   # BV algorithm
│   ├── 07_simon.cpp                # Simon's algorithm
│   ├── 08_qpe.cpp                  # Quantum Phase Estimation
│   ├── 09_vqe_h2.cpp               # VQE for H2 molecule
│   ├── 10_qaoa.cpp                 # QAOA
│   ├── 11_shor.cpp                 # Shor's algorithm (simplified)
│   └── README.md
│
├── tools/                              # Developer tools
│   ├── visualizer/                     # Circuit visualization
│   │   ├── visualize.py
│   │   ├── circuit_drawer.py
│   │   ├── statevector_plot.py
│   │   └── README.md
│   │
│   ├── debugger/                       # Interactive debugger
│   │   ├── debugger.py
│   │   ├── step_executor.cpp
│   │   ├── breakpoints.cpp
│   │   └── README.md
│   │
│   ├── profiler/                       # Performance profiler
│   │   ├── profiler.py
│   │   ├── gate_counter.cpp
│   │   ├── time_profiler.cpp
│   │   └── README.md
│   │
│   └── ir_dump/                        # IR inspection
│       ├── ir_dump.cpp
│       └── README.md
│
├── scripts/                            # Build/utility scripts
│   ├── build.sh                    # Build script
│   ├── test.sh                     # Test runner
│   ├── benchmark.sh                # Benchmark runner
│   ├── format.sh                   # Code formatter
│   ├── lint.sh                     # Linter
│   └── setup_env.sh                # Environment setup
│
└── third_party/                        # External dependencies
    ├── eigen/                          # Linear algebra
    ├── googletest/                     # Testing framework
    └── CLI11/                          # Command-line parsing
```

---

## Total Line Count Estimate

| Component | Files | Lines of Code | Percentage |
|-----------|-------|--------------|------------|
| **Lexer** | 4 | 800 | 3.8% |
| **Parser** | 6 | 2,950 | 14.0% |
| **IR Builder** | 7 | 4,600 | 21.8% |
| **Type System** | 5 | 1,550 | 7.3% |
| **Optimizer** | 7 | 3,300 | 15.6% |
| **Simulator** | 9 | 5,500 | 26.0% |
| **Runtime** | 7 | 2,600 | 12.3% |
| **Algorithms** | 9 | 2,700 | 12.8% |
| **GPU (Optional)** | 5 | 3,000 | 14.2% |
| **Utilities** | 6 | 800 | 3.8% |
| **Main Driver** | 1 | 500 | 2.4% |
| **Tests** | 20 | 6,950 | 32.9% |
| **Examples** | 11 | 2,200 | 10.4% |
| **Tools** | 10 | 1,500 | 7.1% |
| **TOTAL (no GPU)** | ~70 | **21,100** | 100% |
| **TOTAL (with GPU)** | ~75 | **24,100** | 114.2% |

---

## ADR Template Structure

Each ADR follows this structure:

```markdown
# ADR-XXX: [Decision Title]

**Status:** Accepted | Rejected | Superseded
**Date:** 2025-XX-XX
**Phase:** X.Y
**Commit:** [git hash]
**CUDA-Q Reference:** [/path/to/file.cpp:lines]

## Context

### Problem Statement
[Clear description of the problem]

### Constraints
- Constraint 1
- Constraint 2

### Historical Background
[How has this problem been solved historically?]

## Decision

### Chosen Approach
[What did we decide to do?]

### Code Example
```cpp
// Our implementation
[Code snippet showing the decision]
```

## Alternatives Considered

### Alternative 1: [Name]
**Description:** [...]
**Pros:**
- Pro 1
- Pro 2

**Cons:**
- Con 1
- Con 2

**Why Rejected:** [...]

### Alternative 2: [Name]
[Same structure]

## Rationale

### Why This Approach?
1. **Reason 1:** [Detailed explanation]
2. **Reason 2:** [...]

### What Makes It Better?
- Advantage 1
- Advantage 2

## CUDA-Q Comparison

### CUDA-Q Implementation
**File:** `/home/user/cuda-quantum/[path]`
**Lines:** [X-Y]

**Key Differences:**
| Aspect | CUDA-Q | Mini | Reason |
|--------|--------|------|--------|
| IR | MLIR | Custom | Simpler, educational |
| LOC | 5000 | 500 | MVP focus |

### What CUDA-Q Does Better
- Feature 1: [Why]
- Feature 2: [Why]

### What We Simplify
- Simplification 1: [Rationale]
- Simplification 2: [Rationale]

## Historical Evolution

### 2000: QCL
[How QCL approached this]

### 2014: ProjectQ
[How ProjectQ improved it]

### 2023: CUDA-Q
[Modern approach]

### 2025: Our Approach
[How we're learning from history]

## Implementation Details

### Data Structures
```cpp
[Key data structures]
```

### Algorithms
```cpp
[Key algorithms]
```

### API
```cpp
[Public API]
```

## Trade-offs

### Benefits
✅ **Correctness:** [...]
✅ **Simplicity:** [...]
✅ **Performance:** [...]

### Limitations
❌ **Scalability:** [...]
❌ **Features:** [...]

### Future Improvements
🔮 **Phase 2:** [What we'll add later]
🔮 **Phase 3:** [...]

## Testing Strategy

### Unit Tests
- Test 1: [Description]
- Test 2: [...]

### Integration Tests
- Test 1: [...]

### Benchmarks
- Benchmark 1: [Expected performance]

## Learning Outcomes

After implementing this decision, you should understand:

1. **Concept 1:** [Detailed learning goal]
2. **Concept 2:** [...]
3. **Concept 3:** [...]

## References

### CUDA-Q Source
- `/home/user/cuda-quantum/[file1]:[lines]`
- `/home/user/cuda-quantum/[file2]:[lines]`

### Academic Papers
- [Paper 1]: [Citation]
- [Paper 2]: [...]

### Online Resources
- [Resource 1]: [URL]
- [Resource 2]: [...]

## Exercises

### Exercise 1: Extend the Implementation
**Task:** Add support for [feature]
**Difficulty:** ⭐⭐⭐☆☆
**Estimated Time:** 1 hour
**Learning Goal:** [...]

**Hints:**
- Hint 1
- Hint 2

### Exercise 2: Debug
**Task:** Find and fix the bug in [code]
**Difficulty:** ⭐⭐☆☆☆

### Exercise 3: Optimize
**Task:** Improve performance by [method]
**Difficulty:** ⭐⭐⭐⭐☆

## Discussion Questions

1. Why did we choose [decision] over [alternative]?
2. What are the trade-offs of [approach]?
3. How would you extend this to support [feature]?

---

**Next ADR:** [ADR-XXX+1]: [Title]
**Previous ADR:** [ADR-XXX-1]: [Title]
```

---

## Checkpoint Template Structure

```markdown
# Phase X Checkpoint: [Phase Name]

**Completed Date:** 2025-XX-XX
**Total LOC:** [X,XXX]
**Commits:** [X.1 - X.Y]
**Duration:** [X weeks]

## Phase Summary

### Goals
- [ ] Goal 1
- [ ] Goal 2
- [ ] Goal 3

### Achievements
✅ Achievement 1
✅ Achievement 2
✅ Achievement 3

### Key Learnings
1. Learning 1
2. Learning 2
3. Learning 3

## Self-Assessment Quiz

### Conceptual Understanding (10 questions)

#### Question 1: [Topic]
**Q:** [Question text]

**A:** [Expected answer]

**Reference:** [ADR-XXX, file:line]

**Difficulty:** ⭐⭐☆☆☆

[Repeat for 10 questions]

### Code Comprehension (5 questions)

#### Question 1: Code Reading
**Q:** What does this code do?
```cpp
[Code snippet]
```

**A:** [Explanation]

**Difficulty:** ⭐⭐⭐☆☆

[Repeat for 5 questions]

### Problem Solving (3 questions)

#### Question 1: Design Challenge
**Q:** How would you implement [feature]?

**Expected approach:**
1. Step 1
2. Step 2

**Key considerations:**
- Consideration 1
- Consideration 2

[Repeat for 3 questions]

## Hands-On Exercises

### Exercise 1: [Title]
**Type:** Extension
**Difficulty:** ⭐⭐⭐☆☆
**Estimated Time:** 2 hours
**Learning Goal:** [...]

**Task Description:**
[Detailed task]

**Starting Code:**
```cpp
[Starter code]
```

**Hints:**
1. Hint 1
2. Hint 2

**Solution Reference:**
See `docs/checkpoints/solutions/phase-X-ex1.cpp`

**Validation:**
```bash
make test-phase-X-ex1
```

### Exercise 2: Debug Challenge
[Same structure]

### Exercise 3: Optimization Challenge
[Same structure]

## Comparative Analysis

### Mini CUDA-Quantum vs Real CUDA-Q

| Aspect | Mini (Phase X) | CUDA-Q | Difference |
|--------|----------------|--------|------------|
| **LOC** | [X,XXX] | [YY,YYY] | [Z]x simpler |
| **Features** | [N] | [M] | Subset |
| **Performance** | [X gates/sec] | [Y gates/sec] | [Z]x slower |

### What We Learned from CUDA-Q
1. Learning 1: [How CUDA-Q influenced our design]
2. Learning 2: [...]

### What We Simplified
1. Simplification 1: [Rationale]
2. Simplification 2: [...]

## Performance Benchmark

### Test Cases

#### Benchmark 1: [Name]
**Input:** [Description]
**Expected Output:** [...]

**Performance:**
```
Mini CUDA-Quantum: [X] gates/sec
CUDA-Q (cuStateVec): [Y] gates/sec
Ratio: [Y/X]x faster (acceptable)
```

#### Benchmark 2: [Name]
[Same structure]

### Bottleneck Analysis

**Primary Bottleneck:** [Identified bottleneck]

**CUDA-Q's Solution:** [How they solve it]

**Our Future Solution:** [Phase 6 GPU acceleration]

## Code Quality Metrics

### Code Coverage
- **Unit Tests:** [X]%
- **Integration Tests:** [Y]%
- **Overall:** [Z]%

### Static Analysis
- **Warnings:** [N]
- **Errors:** 0 (required)
- **Code Smells:** [M]

### Performance
- **Compilation Time:** [X] sec
- **Test Execution Time:** [Y] sec

## Next Steps

### Before Phase X+1

**Required:**
- [ ] All tests passing
- [ ] Code review completed
- [ ] Documentation updated
- [ ] ADRs written

**Recommended:**
- [ ] Complete all exercises
- [ ] Read referenced papers
- [ ] Review CUDA-Q source code
- [ ] Benchmark performance

### Phase X+1 Preview

**Goals:**
1. Goal 1
2. Goal 2

**Estimated Effort:** [X weeks]

**New Concepts:**
- Concept 1
- Concept 2

## Resources

### CUDA-Q References
- [File 1]: [/path/to/file]
- [File 2]: [...]

### Papers to Read
- [Paper 1]: [Citation + link]
- [Paper 2]: [...]

### Additional Resources
- [Resource 1]: [URL]
- [Resource 2]: [...]

## Retrospective

### What Went Well
- Success 1
- Success 2

### What Was Challenging
- Challenge 1
- Challenge 2

### What We'd Do Differently
- Improvement 1
- Improvement 2

## Appendix

### Code Statistics

```bash
$ cloc src/
Language     files   blank   comment    code
C++            [N]    [X]      [Y]      [Z]
C/C++ Header   [M]    [A]      [B]      [C]
```

### Commit History
- **Commit X.1:** [Hash] - [Message]
- **Commit X.2:** [Hash] - [Message]
- [...]

---

**Next Checkpoint:** [Phase X+1]
**Previous Checkpoint:** [Phase X-1]
```

---

## File Header Template

Every source file includes:

```cpp
/*******************************************************************************
 * Copyright (c) 2025 Mini CUDA-Quantum Contributors
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 ******************************************************************************/

/**
 * @file [filename]
 * @brief [Brief description]
 *
 * @details
 * [Detailed description of what this file does]
 *
 * **Phase:** Phase [X.Y]
 * **Commit:** [hash]
 * **ADR:** ADR-XXX
 *
 * **CUDA-Q Reference:**
 * - `/home/user/cuda-quantum/[file]:[lines]`
 *
 * **Historical Context:**
 * [Brief note on historical inspiration]
 *
 * **Learning Goals:**
 * - [Goal 1]
 * - [Goal 2]
 *
 * @author Mini CUDA-Quantum Contributors
 * @date 2025-XX-XX
 */

#pragma once

// Includes...
```

---

## README.md Template (Per Component)

```markdown
# [Component Name]

> [One-line description]

## Overview

[2-3 paragraph overview of the component]

## Architecture

[Architectural diagram or description]

## Key Concepts

### Concept 1
[Explanation]

### Concept 2
[Explanation]

## Implementation Details

### Data Structures
```cpp
[Key data structures with comments]
```

### Algorithms
[Description of key algorithms]

## API Reference

### Public API
```cpp
[Public interface]
```

### Usage Example
```cpp
[Example code]
```

## CUDA-Q Comparison

| Aspect | CUDA-Q | Mini | Notes |
|--------|--------|------|-------|
| [Aspect 1] | [Value] | [Value] | [Note] |

**CUDA-Q Files:**
- `/home/user/cuda-quantum/[file1]`
- `/home/user/cuda-quantum/[file2]`

## Testing

### Unit Tests
- `test_[component].cpp` - [Description]

### Integration Tests
- `test_integration_[feature].cpp` - [Description]

## Performance

**Complexity:**
- Time: O([...])
- Space: O([...])

**Benchmarks:**
- [Benchmark 1]: [X] operations/sec

## Future Improvements

**Phase 2:**
- Improvement 1
- Improvement 2

**Phase 3:**
- Advanced feature 1

## References

- **ADR:** [ADR-XXX]
- **CUDA-Q:** [Files]
- **Papers:** [Citations]

## Contributors

[List of contributors]
```

---

## Commit Message Format

```
[Phase X.Y] Title - Historical Context

Brief description of what this commit implements (1-2 sentences).

Implementation Details:
- Detail 1: [What was implemented]
- Detail 2: [How it works]
- Detail 3: [Key algorithms/data structures]

CUDA-Q Reference:
- File: /home/user/cuda-quantum/[path]
- Lines: [X-Y]
- Component: [Component name]

Historical Context:
[1-2 sentences on historical inspiration]

Related:
- PEP/Paper: [Citation if applicable]
- Algorithm: [Original paper if applicable]

Design Decisions:
- Decision 1: [Rationale]
- Decision 2: [Rationale]

Trade-offs:
- Simplified [X] because [Y]
- Kept [A] to preserve [B]

Testing:
- Unit tests: [N] tests added
- Integration tests: [M] tests added
- Coverage: [X]%

Learning Outcomes:
1. [Concept 1]
2. [Concept 2]
3. [Concept 3]

ADR: docs/adrs/ADR-XXX.md

Files Changed:
- src/[component]/[file1]: [+X/-Y lines]
- src/[component]/[file2]: [+A/-B lines]
- tests/unit/test_[component].cpp: [+C lines]

---

See HISTORICAL_TIMELINE.md for context on [historical reference].
See docs/checkpoints/phase-X-checkpoint.md for learning exercises.
```

Example:

```
[Phase 1.1] Basic Tokenizer - QCL Era (2000)

Implement lexical analyzer for quantum gates and classical keywords,
inspired by QCL (Quantum Computation Language) tokenizer from 2000.

Implementation Details:
- Finite state machine for token recognition
- Support for quantum gates (H, X, Y, Z, CNOT, RX, RY, RZ)
- Classical keywords (int, float, if, for, while)
- Identifier and number literal recognition

CUDA-Q Reference:
- File: /home/user/cuda-quantum/lib/Frontend/nvqpp/ASTBridge.cpp
- Lines: 1-500 (Clang token processing)
- Component: Frontend

Historical Context:
QCL (2000) pioneered quantum programming with C-like syntax. This
lexer recreates similar token categorization for educational purposes.

Related:
- Paper: B. Ömer, "Quantum Programming in QCL" (2000)

Design Decisions:
- Simple regex-based matching over state machine (easier to debug)
- Separate quantum and classical token types (clearer semantics)
- No Unicode support initially (ASCII-only MVP)

Trade-offs:
- Simplified error recovery (basic error messages)
- Kept token position tracking (for debugging)

Testing:
- Unit tests: 15 tests added (test_lexer.cpp)
- Coverage: 95%

Learning Outcomes:
1. Understand lexical analysis fundamentals
2. Learn quantum gate tokenization
3. See token stream representation

ADR: docs/adrs/ADR-001-lexer-design.md

Files Changed:
- src/lexer/lexer.h: [+120 lines]
- src/lexer/lexer.cpp: [+380 lines]
- src/lexer/token.h: [+80 lines]
- tests/unit/test_lexer.cpp: [+320 lines]

---

See HISTORICAL_TIMELINE.md#era-3 for QCL context.
See docs/checkpoints/phase-1-checkpoint.md for exercises.
```

---

## Summary

This project structure provides:

✅ **Comprehensive organization** (70+ files, 21K+ LOC)
✅ **Learning-first design** (ADRs, checkpoints, comparisons)
✅ **Historical grounding** (timeline mapping, evolution)
✅ **Production practices** (testing, profiling, documentation)
✅ **Clear progression** (Phase 1 → Phase 6)

**Each component is:**
- **Documented** (READMEs, API docs)
- **Tested** (unit + integration)
- **Benchmarked** (performance metrics)
- **Compared** (vs CUDA-Q)
- **Contextualized** (historical + learning goals)

**Start building from Phase 1.1 and grow systematically!** 🚀
