# @discere-os/boost.tuple.wasm

WebAssembly port of boost::tuple - Fixed-size collections library for functions returning multiple values with comprehensive TypeScript interfaces and modern browser support.

[![CI/CD](https://github.com/discere-os/discere-nucleus/actions/workflows/boost.tuple-wasm-ci.yml/badge.svg)](https://github.com/discere-os/discere-nucleus/actions)
[![JSR](https://jsr.io/badges/@discere-os/boost.tuple.wasm)](https://jsr.io/@discere-os/boost.tuple.wasm)
[![npm version](https://badge.fury.io/js/@discere-os%2Fboost.tuple.wasm.svg)](https://badge.fury.io/js/@discere-os%2Fboost.tuple.wasm)
[![License](https://img.shields.io/badge/License-Boost-blue.svg)](LICENSE)
[![Status](https://img.shields.io/badge/status-alpha-orange.svg)](https://github.com/discere-os/discere-nucleus)

## Features

- **Boost::Tuple Library**: Complete WebAssembly port of the Boost tuple library
- **Fixed-Size Collections**: Tuples, pairs, triples, quadruples with type safety
- **Multiple Return Values**: Ease definition of functions returning multiple values
- **C++03 Compatible**: Modern implementation maintaining original API compatibility
- **TypeScript Interface**: Complete type definitions with compile-time safety
- **SIMD Optimizations**: Enhanced performance for tuple operations
- **Modern Development**: Deno-first workflow with browser and Node.js compatibility

## Quick Start

```bash
# Install via npm
npm install @discere-os/boost.tuple.wasm

# Or use with Deno
import BoostTuple from "https://deno.land/x/boost_tuple_wasm/mod.ts"
```

## Usage

```typescript
import BoostTuple from '@discere-os/boost.tuple.wasm'

const tuples = new BoostTuple()
await tuples.initialize()

// Create tuples with multiple values
const triple = tuples.make_tuple(42, "hello", 3.14)
const pair = tuples.make_tuple("first", "second")

// Access tuple elements
const first = tuples.get<0>(triple)   // 42
const second = tuples.get<1>(triple)  // "hello"
const third = tuples.get<2>(triple)  // 3.14

// Tie variables to tuple elements
let [a, b, c] = tuples.tie(triple)

// Use in function returns
function getCoordinates(): [number, number, number] {
  return tuples.make_tuple(x, y, z)
}
```

## Development Notes

Based on original test/README:

To compile the `libs/tuple/test/*.cpp` files, you need to set include paths for boost. For example, in libs/tuple/test directory you would type (using g++):

```bash
g++ -I../../.. tuple_test_bench.cpp
```

Thanks to Hartmut Kaiser's suggestion, the tuple.cpp is not needed anymore for tuple_io functionality.

## 💖 Support This Work

This WebAssembly port is part of a larger effort to bring professional desktop applications to browsers with native performance.

**👨‍💻 About the Maintainer**: [Isaac Johnston (@superstructor)](https://github.com/superstructor) - Building foundational browser-native computing infrastructure through systematic C/C++ to WebAssembly porting.

**📊 Impact**: 70+ open source WASM libraries enabling professional applications like Blender, GIMP, and scientific computing tools to run natively in browsers.

**🚀 Your Support Enables**:
- Continued maintenance and updates
- Performance optimizations
- New library ports and integrations
- Documentation and tutorials
- Cross-browser compatibility testing

**[💖 Sponsor this work](https://github.com/sponsors/superstructor)** to help build the future of browser-native computing.