Welcome to the shcWasmGo wiki!

# 1. CNCF landscape webassembly(WASM) 검토
## Specifications
WASM이 webassembly specification이며 WASI를 준수해야 컨테이너화할 수 있는 듯.

- [WASM](https://webassembly.org/)
``` markdown
WebAssembly (abbreviated Wasm) is a binary instruction format for a stack-based virtual machine. Wasm is designed as a portable compilation target for programming languages, enabling deployment on the web for client and server applications.
```
- [WASI](https://wasi.dev/) : The WebAssembly System Interface
``` markdown
WASI is a modular system interface for WebAssembly. As described in [the initial announcement](https://hacks.mozilla.org/2019/03/standardizing-wasi-a-webassembly-system-interface/), it’s focused on security and portability.
```

## Runtime
github star 5000 이하는 미검토.
- wasmedge와 wasmer가 제일 나은 듯.
- 두 프로젝트 모두 golang을 컴파일 할 때 tinygo를 사용하도록 가이드함

### ** [wasmedge.org](https://wasmedge.org/) **
- 문서화가 잘 되어 있음.(https://wasmedge.org/book/en/write_wasm/go.html)
- WasmEdge is a lightweight, high-performance, and extensible WebAssembly runtime for cloud native, edge, and decentralized applications. It powers serverless apps, embedded functions, microservices, smart contracts, and IoT devices.

### ** [Wasmer](https://landscape.cncf.io/?grouping=organization&organization=wasmer) **
- 가장 활발한 활동. github star 최다
- The leading WebAssembly Runtime supporting WASI and Emscripten

### [wasm3](github.com/wasm3/wasm3)
- The fastest WebAssembly interpreter. You can finally run WebAssembly on WebAssembly
- last release 2년 전

### [wamr]([github.com/bytecodealliance/wasm-micro-runtime](https://github.com/bytecodealliance/wasm-micro-runtime))
- WebAssembly Micro Runtime (WAMR)
- WebAssembly Micro Runtime (WAMR) is a lightweight standalone WebAssembly (Wasm) runtime with small footprint, high performance and highly configurable features for applications cross from embedded, IoT, edge to Trusted Execution Environment (TEE), smart contract, cloud native and so on.

### [wasmtime.dev](https://wasmtime.dev/)
- golang 빌드 예시 없음.

# 2. Go로 빌드해보자

## [official site](https://github.com/golang/go/wiki/WebAssembly#getting-started)
-  webassembly compile을 fully 지원하지는 않는 듯
- 컴파일 결과는 Application Binary Interfaces(ABI)를 준용하기 때문에 javascript와 결합도가 높다.
- native OS에서 즉시 실행되지 않음.
```
Go 1.11 added an experimental port to WebAssembly. Go 1.12 has improved some parts of it, with further improvements expected in Go 1.13.
```

## [tinygo](https://tinygo.org/)
- A Go Compiler For Small Places
- [WASMER](https://github.com/wasmerio/wasmer-go#how-to-run-go-programs-compiled-to-webassembly-modules-with-wasmer-go) guide
- [WasmEdge](https://wasmedge.org/book/en/write_wasm/go.html#hello-world-compile-and-build) guide