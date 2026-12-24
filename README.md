<h1 align="center">Hi, I'm echo 👋</h1>
<p align="center">
  <b>Senior Blockchain Engineer · Smart Contracts / Cross-chain Interop / Layer2 / Consensus</b>
  <br/>
  <b>资深区块链工程师 · 智能合约 / 跨链互操作 / Layer2 扩容 / 共识算法</b>
</p>

---

### 🧭 About Me

- ⛓️ Blockchain full-stack engineer with 12+ years of experience, capable of building a public chain from 0 to 1, deeply focused on public & consortium chain infrastructure

  12 年+ 研发经验的区块链全栈工程师，具备公链 0-1 自研能力，深耕公链与联盟链底层技术
- 🌉 **Cross-chain Interop**: skilled in heterogeneous bridge architecture — light-client verification, fraud proofs, MPC relays; hands-on experience connecting EVM chains with FISCO BCOS consortium chains

  **跨链互操作**：熟悉异构链跨链桥架构设计——轻客户端验证、欺诈证明、MPC 中继，有 EVM 公链与 FISCO BCOS 联盟链互通的落地经验
- 🔬 **Consensus**: independently implemented PoW and PBFT consensus; led core optimizations on the network & consensus layers

  **共识算法**：独立实现过 PoW、PBFT 共识，主导过网络层与共识层的性能优化
- 🚀 **Layer2 & OP Stack**: deep understanding of OP Stack modular architecture, including rollup core, derivation pipeline, batch submission, DA layer, fault proof and L1/L2 message passing; designed and shipped a DA (Data Availability) service on OP Stack, familiar with KZG commitments and scaling techniques

  **Layer2 & OP Stack**：深入理解 OP Stack 模块化架构，包含 Rollup 核心、数据推导流水线、批量上链、数据可用性层、欺诈证明、L1/L2 消息互通；基于 OP Stack 设计并落地 DA（数据可用性）服务，熟悉 KZG 承诺等扩容技术
- 📜 **Smart Contracts**: expert in gas optimization and vulnerability defense; contracts audited by CertiK, SlowMist and other leading firms

  **智能合约**：精通 Gas 优化与常见漏洞防御，合约通过 CertiK、慢雾等机构审计
- 🏆 Holder of 3 core blockchain patents; led multiple projects from architecture design to production launch

  3 项区块链核心专利，主导多个项目从架构设计到上线交付的全周期
- 📫 Reach me: echoweb3dev@163.com · WeChat: `funky-echo`

---

## ⚙️ Public Chain Development

Deep dive into EVM-compatible public chains including Ethereum, BSC and Polygon, with hands-on experience on OP Stack modular rollup.

- **Ethereum**: Geth node operation & private chain construction, RPC service tuning, block sync optimization, validator monitoring, gas strategy analysis, EIP research & implementation (EIP-191, EIP-7683 etc.), MEV basic awareness, safe transaction batch construction.

  **Ethereum**：Geth 节点运维与私链搭建、RPC 服务调优、区块同步优化、验证节点监控、Gas 策略分析、EIP 研究与落地（EIP-191、EIP-7683 等）、MEV 基础认知、安全交易批量构造。
- **BNB Chain (BSC)**: Full node / archive node deployment, cross-chain relay interaction, consensus & validator cluster troubleshooting, gas fee estimation under high TPS, mempool observation, compatible smart contract migration and security adaptation.

  **BNB Chain (BSC)**：全节点 / 归档节点部署、跨链中继交互、共识与验证节点集群排障、高 TPS 场景 Gas 预估、交易池观测、合约迁移适配与安全改造。
- **Polygon**: Polygon PoS node maintenance, L2 transaction flow, bridge deposit/withdrawal lifecycle, state sync mechanism, contract deployment on Polygon chain, multi-chain RPC routing design.

  **Polygon**：Polygon PoS 节点运维、L2 交易流程、桥存提全生命周期、状态同步机制、合约部署、多链 RPC 路由设计。
- **OP Stack Rollup**: Modular rollup stack dissection, sequencer & batch submitter operation, derivation pipeline customization, DA layer integration, L1 security anchoring, cross-layer message verification, fault proof workflow and rollup contract upgrade governance.

  **OP Stack Rollup**：模块化 Rollup 拆解、排序器与批量提交器运维、数据推导流水线定制、DA 层接入、L1 安全锚定、跨层消息校验、欺诈证明流程、Rollup 合约升级治理。
- Common capabilities: Multi-chain unified RPC gateway design, chain data crawler & event subscription, block explorer backend logic, chain indexer building, node high availability & disaster recovery, signature service for multi-chain wallet.

  通用能力：多链统一 RPC 网关设计、链上数据爬虫与事件订阅、区块浏览器后端逻辑、链索引器开发、节点高可用与容灾、多链钱包签名服务。

### 📜 Smart Contracts

**Standards & Token Architecture · 标准与代币体系**

- 🧱 Built on the **OpenZeppelin** standard library, proficient in the full **ERC-20 / ERC-721 / ERC-1155** token standards, plus **ERC-721A** batch minting, **ERC-20Votes** governance and **ERC-4626** vault primitives

  基于 **OpenZeppelin** 标准库开发，熟练实现 **ERC-20 / ERC-721 / ERC-1155** 全系列代币标准，以及 **ERC-721A** 批量铸造、**ERC-20Votes** 投票治理、**ERC-4626** 金库等基础原语
- 🧩 Designable upgradeable contract architecture: transparent / UUPS proxy, storage-layout isolation, initializer and access-control separation

  可升级合约架构设计：透明代理 / UUPS 代理、存储布局隔离、初始化函数与权限控制分离

**DeFi & NFT · 业务合约**

- 🪙 Developed core **cross-chain asset Mint/Burn contracts**, achieving 1:1 pegging and atomic cross-chain flows; handles stablecoin issuance, collateralization and mint/burn lifecycle

  开发**跨链资产铸造/销毁（Mint/Burn）核心合约**，实现跨链资产 1:1 锚定与原子性流转；覆盖稳定币发行、抵押与铸赎全生命周期
- 🎨 Designed the **full NFT lifecycle contract suite**: minting, trading, staking, cross-chain transfer and provenance, including collection-level royalty and on-chain metadata management

  设计 **NFT 全生命周期合约体系**：铸造、交易、质押、跨链、溯源，含合集级版权分成与链上元数据管理
- 💰 Contributed to a **DeFi product matrix**: AMM pool, staking / lock-up, lending and reward distribution; shipped multiple mature audited products

  参与 **DeFi 产品矩阵**合约研发：AMM 池子、质押 / 锁仓、借贷与奖励分发，落地多款经主流机构审计的成熟产品

**DEX & AMM Hooks · 去中心化交易**

- 🔀 Hands-on with **PancakeSwap Infinity (V4) Hooks**: built CL / Bin pool hooks implementing `afterInitialize` / `beforeSwap` lifecycle callbacks, integrated with an `AttestationRegistry` that verifies zkTLS proofs of CEX 30-day spot volume; qualified users receive a swap-fee discount, while account details and volume stay private on-chain

  **PancakeSwap Infinity (V4) Hooks** 实战：编写 CL / Bin 池钩子合约，实现 `afterInitialize` / `beforeSwap` 生命周期回调；对接 `AttestationRegistry` 校验 CEX 30 天现货交易量的 zkTLS 证明，达标用户享受手续费折扣，账户与交易量数据链上隐私不暴露
- ⚖️ Familiar with **Uniswap V3** concentrated liquidity (tick range, concentrated position, fee tier) and **Uniswap V4** Hooks / PoolManager architecture; understands how hooks hook into swap, liquidity and fee flows and how pool logic is composed modularly

  熟悉 **Uniswap V3** 集中流动性（tick 区间、仓位集中、费率档位）与 **Uniswap V4** Hooks / PoolManager 架构；理解钩子如何切入交换、流动性与手续费流程，以及池逻辑的模块化组合
- 💱 AMM mechanics: constant-product & concentrated-liquidity pricing, swap routing, LP fee distribution, TWAP oracle and flash-swap protection

  AMM 机理：恒定乘积与集中流动性定价、兑换路由、LP 手续费分发、TWAP 预言机与闪电兑换防护

**RWA · 真实世界资产代币化**

- 🏦 RWA tokenization: compliant security tokens based on **ERC-3643 (T-REX)** — identity / whitelist gating, transfer restrictions, freeze / pause and role-based permissions (issuer / agent / holder)

  **RWA 资产代币化**：基于 **ERC-3643 (T-REX)** 的合规证券型代币——身份 / 白名单准入、转让限制、冻结暂停与基于角色的权限分层（发行人 / 代理 / 持有人）
- 🔗 Asset-backed lifecycle: off-chain collateral custody, on-chain mint / burn against reserves, redemption and reserve attestation; maps real-world income, equity or credit onto-chain with traceable issuance and compliance records

  资产抵押全生命周期：链下抵押托管、按储备链上铸币 / 销毁、赎回与储备证明；将链下收益、股权或债权映射上链，发行与合规留痕可追溯
- 🛡️ Compliance guardrails: investor accreditation, jurisdiction restrictions, blacklist / blocklist handling and on-chain audit trail; aligned with Reg D / Reg S-style issuance flows and auditable registry state

  合规护栏：投资者合格认定、司法辖区限制、黑名单处理与链上审计轨迹；贴近 Reg D / Reg S 式发行流程与可审计的登记状态

**Security & Engineering · 安全与工程化**

- 🛡️ Threat modeling against reentrancy, integer overflow/underflow, flash-loan attacks, signature replay and privilege escalation; follows checks-effects-interactions and pull-over-push patterns

  威胁建模覆盖重入、整数溢出 / 下溢、闪电贷攻击、签名重放与权限提升；遵循 checks-effects-interactions 与 pull-over-push 模式
- 🧪 Full-cycle testing with **Foundry** (unit / fuzz / invariant tests), supplemented by **Hardhat**, static analysis with **Slither** and manual review before audit

  基于 **Foundry** 完成单元 / Fuzz / 不变式全流程测试，配合 **Hardhat**、**Slither** 静态分析与审计前人工复核
- ⛽ Gas optimization: storage packing, hot/cold variable separation, calldata-first, avoid SLOAD inside loops, and replace on-chain state reads with events

  Gas 优化：存储打包、冷热变量分离、优先使用 calldata、循环内避免 SLOAD、以事件替代链上状态读取等

**Contract Tooling · 合约工具链**

- 🛠️ Solidity · OpenZeppelin · Foundry · Hardhat · Ethers.js / Viem · Remix · Slither · OpenZeppelin Defender · IPFS / Arweave off-chain storage

  Solidity、OpenZeppelin、Foundry、Hardhat、Ethers.js / Viem、Remix、Slither、OpenZeppelin Defender，以及 IPFS / Arweave 链下存储对接

---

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

---

### 🛠 Tech Stack

**Smart Contracts / EVM**

![Solidity](https://img.shields.io/badge/Solidity-363636?style=flat&logo=solidity&logoColor=white)
![OpenZeppelin](https://img.shields.io/badge/OpenZeppelin-627FF4?style=flat)
![Foundry](https://img.shields.io/badge/Foundry-1F1F1F?style=flat)
![Hardhat](https://img.shields.io/badge/Hardhat-FDE55B?style=flat)
![Viem](https://img.shields.io/badge/Viem-1A1A1A?style=flat)
![Ethers.js](https://img.shields.io/badge/Ethers.js-3C3C3D?style=flat)
![Slither](https://img.shields.io/badge/Slither-4B32C3?style=flat)
![Ethereum](https://img.shields.io/badge/Ethereum-3C3C3D?style=flat&logo=ethereum&logoColor=white)
![BNB Chain (BSC)](https://img.shields.io/badge/BNB_Chain-BSC-F0B90B?style=flat&logo=bnbchain&logoColor=white)
![Polygon](https://img.shields.io/badge/Polygon-8247E5?style=flat&logo=polygon&logoColor=white)
![OP Stack](https://img.shields.io/badge/OP_Stack-FF0420?style=flat&logo=optimism&logoColor=white)
![Uniswap](https://img.shields.io/badge/Uniswap-FF007A?style=flat)
![PancakeSwap](https://img.shields.io/badge/PancakeSwap-D1884F?style=flat)
![ERC-3643](https://img.shields.io/badge/ERC--3643-6236CB?style=flat)

**Rust / WASM / Solana**

![Rust](https://img.shields.io/badge/Rust-000000?style=flat&logo=rust&logoColor=white)
![WebAssembly](https://img.shields.io/badge/WASM-654FF0?style=flat&logo=webassembly&logoColor=white)
![Solana](https://img.shields.io/badge/Solana-9945FF?style=flat&logo=solana&logoColor=white)
![Anchor](https://img.shields.io/badge/Anchor-39D0D8?style=flat)
![Tokio](https://img.shields.io/badge/Tokio-000000?style=flat)
![Borsh](https://img.shields.io/badge/Borsh-7A4F1F?style=flat)

**Backend & Infrastructure**

![Go](https://img.shields.io/badge/Go-00ADD8?style=flat&logo=go&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![FISCO BCOS](https://img.shields.io/badge/FISCO_BCOS-2A5DB0?style=flat)
![Hyperledger Fabric](https://img.shields.io/badge/Hyperledger_Fabric-2C3D63?style=flat&logo=hyperledger&logoColor=white)
![Cosmos](https://img.shields.io/badge/Cosmos-2E3148?style=flat&logo=cosmossdk&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat&logo=kubernetes&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat&logo=apachekafka&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white)

---

### 🚀 Experience & Projects

- 🌉 Led development of a **heterogeneous cross-chain bridge**: public ↔ consortium chain hybrid architecture with light-client verification + MPC relays + fraud-proof guardian network; passed SlowMist's dedicated cross-chain security audit

  主导**异构跨链桥**研发：公链 ↔ 联盟链混合架构，轻客户端验证 + MPC 中继 + 欺诈证明守护网络，通过慢雾专项安全审计
- 🎨 Architected a decentralized **NFT trading platform**: Layer2 scaling + consortium-chain compliance layer + IPFS storage; contracts double-audited by CertiK / SlowMist

  负责去中心化 **NFT 交易平台**架构：Layer2 扩容 + 联盟链合规层 + IPFS 存储，合约经 CertiK / 慢雾双重审计
- 🗄️ Designed a **Layer2 DA service** on OP Stack: KZG batch proof generation & verification, order-of-magnitude gains in TPS and verification latency; integrated with sequencer batch submission and modular DA settlement

  基于 OP Stack 设计 **Layer2 DA 服务**：KZG 批量证明生成与验证，TPS 与验证延迟均实现数量级提升；对接排序器批量提交流程，实现模块化 DA 结算
- ⛓️ Built a high-performance **public chain from 0 to 1**: consensus framework, P2P networking, parallel transaction execution engine — 30x performance improvement

  0-1 参与自研**高性能公链**上线：共识框架、P2P 网络协议、交易并行执行引擎，性能提升 30 倍
- 🏦 Built a **FISCO BCOS blockchain access platform** for enterprise systems: full-lifecycle digital asset management and high-concurrency minting

  为企业级系统构建 **FISCO BCOS** 区块链接入平台：数字资产全生命周期管理、高并发铸造
- 💻 Open source: [**PBFT**](https://github.com/WuEcho/PBFT) (Byzantine fault-tolerant consensus in Go ⭐50), [**DPoSDemo**](https://github.com/WuEcho/DPoSDemo), [**PoSDemo**](https://github.com/WuEcho/PoSDemo), [**pyth-monitor**](https://github.com/WuEcho/pyth-monitor), [**pancake-v4-hooks**](https://github.com/WuEcho/pancake-transaction-oracle-hooks), [**RoadUniverseContract**](https://github.com/WuEcho/RoadUniverseContract), [**op-contract**](https://github.com/WuEcho/op-contract), [**ewasm-rust-demo**](https://github.com/WuEcho/ewasm-rust-demo), etc.

  开源项目：[**PBFT**](https://github.com/WuEcho/PBFT)（Go 实现拜占庭容错共识 ⭐50）、[**DPoSDemo**](https://github.com/WuEcho/DPoSDemo)、[**PoSDemo**](https://github.com/WuEcho/PoSDemo)、[**pyth-monitor**](https://github.com/WuEcho/pyth-monitor)、[**pancake-v4-hooks**](https://github.com/WuEcho/pancake-transaction-oracle-hooks)、[**RoadUniverseContract**](https://github.com/WuEcho/RoadUniverseContract)、[**op-contract**](https://github.com/WuEcho/op-contract)、[**ewasm-rust-demo**](https://github.com/WuEcho/ewasm-rust-demo) 等

---

### 📊 GitHub Stats

<p align="center">
  <a href="https://github.com/WuEcho">
    <img src="https://ghchart.rshah.org/2E8B57/WuEcho" alt="GitHub contribution chart" width="640"/>
  </a>
</p>

<p align="center">
  <i>"Trust the chain, verify everything."</i> ⚡
</p>
