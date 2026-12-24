### 🦀 Rust

**Systems Programming · 系统编程功底**

- 🧱 Solid grasp of ownership, borrowing and lifetimes; writes correct code around the borrow checker, and uses traits, generics and associated types to abstract reusable components

  扎实掌握所有权、借用与生命周期，能够围绕借用检查器写出正确代码；用 Trait、泛型与关联类型抽象可复用组件
- 🧯 Error handling with `Result` / `Option` and explicit propagation; no hidden panics on the hot path; comfortable with `unsafe` only when FFI / performance mandates it

  以 `Result` / `Option` 做显式错误处理与错误传播，关键路径不依赖隐式 panic；仅在 FFI 或性能必要时使用 `unsafe`
- 🔗 Familiar with zero-copy deserialization, serde/borsh serialization, and memory-efficient data layout for high-throughput indexers and relayers

  熟悉零拷贝反序列化、serde / borsh 序列化与高吞吐索引器 / 中继服务的内存高效数据布局

**On-chain & WASM · 链上与合约方向**

- 🌐 Built eWASM demos compiling Rust to WASM contracts; understands the WASM execution model, entry point and host/guest boundary

  有 eWASM 实操经验，将 Rust 编译为 WASM 合约；理解 WASM 执行模型、入口函数与宿主 / 访客边界
- 🔭 Deepening in the Solana / Anchor ecosystem: program account model (owner / rent / zero-copy), PDA and signer seeds, CPI between programs, SPL token interfaces and on-chain state design

  正在深入 Solana / Anchor 生态：程序账户模型（owner / rent / 零拷贝）、PDA 与签名种子、程序间 CPI 调用、SPL 代币接口与链上状态设计

**Off-chain & Tooling · 链下与工具链**

- ⚡ Uses Rust for high-performance off-chain components: indexers, monitors, relay services and CLI tools, paired with the Go backend for business orchestration

  用 Rust 编写高性能链下组件：索引器、监控、中继服务与 CLI 工具，业务编排层与 Go 服务端协同
- 📦 Crates & runtime: Cargo, tokio (async runtime), serde, borsh, reqwest, solana-program, anchor-lang

  依赖与运行时：Cargo、tokio 异步运行时、serde、borsh、reqwest、solana-program、anchor-lang