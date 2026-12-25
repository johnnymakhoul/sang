# Sang

A Turing-complete prefix-language compiler, bytecode VM, and mark-and-sweep garbage collector written in [Blood](https://github.com/anomalyco/blood).

## Installation

### 1. Install Blood

Requires macOS 15+ (Apple Silicon) or Linux (x86-64 / arm64) and Clang 16+.

```sh
curl -fsSLO https://github.com/anomalyco/blood/raw/HEAD/tools/install/install.sh
sh install.sh
export PATH="$HOME/.blood/bin:$PATH"
blood --version
```

### 2. Build Sang

```sh
cd sang
blood test
blood build -o ./sang
```

## Usage

```sh
./sang                                  # start interactive REPL
./sang run examples/fib.sang            # run a file on the VM
./sang check examples/fib.sang          # static scope and type check
./sang emit examples/fib.sang           # emit standalone C11 to stdout
./sang build examples/fib.sang -o fib   # compile to native binary via clang
```

## Language

Prefix (Polish) notation with `#` comments, static scope/type checking, and tail-call optimization.

```text
# Arithmetic and variables
+ 2 2
* + 2 3 4
let x + 10 5

# Conditionals and comparisons (< > <= >= == != not)
if <= x 10 0 * x 2

# Functions and tail recursion
defn fib n if <= n 1 n + fib - n 1 fib - n 2
defn sum (n acc) if <= n 0 acc sum - n 1 + acc n
sum 100000 0

# Strings, lists, and closures (GC-managed heap)
concat "hello, " "sang"
let xs [10 20 30]
cons 5 tail xs

defn make_adder n fn x + n x
let add5 make_adder 5
call add5 10
```

Built-ins: `neg`, `not`, `abs`, `sqrt`, `pow`, `min`, `max`, `sin`, `cos`, `tan`, `ln`, `log10`, `floor`, `ceil`, `round`, `concat`, `len`, `cons`, `head`, `tail`, `nth`, `empty`.

Constants: `ans`, `pi`, `e`, `tau`, `true`, `false`.

## REPL Commands

```text
:ast <expr>     print parsed AST
:type <expr>    print inferred type
:opt <expr>     print optimized AST
:ir <expr|fn>   disassemble stack bytecode
:emit <expr|fn> emit C11 code
:vars           list variables
:fns            list functions
:heap           show heap and GC stats
:gc             run mark-and-sweep GC
:clear          clear environment and heap
:help           show help
:quit           exit
```

## Architecture

| File | Role |
|---|---|
| `ast.blood` | AST nodes, types, values, spans, error formatter |
| `parser.blood` | Lexer with source spans and prefix recursive-descent parser |
| `sema.blood` | Symbol table, scope resolution, and type checker |
| `opt.blood` | Constant folding, algebraic identities, dead-branch elimination |
| `ir.blood` | Stack bytecode compiler, closure capture analysis, tail-call emission |
| `heap.blood` | Heap allocator, free list, and mark-and-sweep GC |
| `vm.blood` | Stack virtual machine with in-place tail-call execution |
| `codegen.blood` | Bytecode IR to C11 code generator |
| `driver.blood` | Multi-line `.sang` file runner, checker, and native `clang` builder |
| `main.blood` | CLI entry point, REPL loop, and test suite |
