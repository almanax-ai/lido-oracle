# Threat Model

## Table of Contents

- [System Architecture](#system-architecture)
  *Overview of components, technologies, and how they interact*
- [Data Flow Diagrams](#data-flow-diagrams)
  *Visual representations of how data moves through the system*
- [Trust Boundaries](#trust-boundaries)
  *Security boundaries and their implications*
- [Data Flow Tables](#data-flow-tables)
  *Detailed data flows with security attributes*
- [STRIDE Analysis](#stride-analysis)
  *Threats categorized by Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service, and Elevation of Privilege*

---

## System Architecture

# System Architecture

## Overview

The Lido Oracle is a Python-based daemon that monitors Ethereum's execution and consensus layers to submit periodic reports to Lido's on-chain smart contracts. The oracle operates in three distinct modules (Accounting, Ejector, CSM) that collect validator state data, calculate protocol metrics, and submit signed transactions to update the protocol state.

**Deployment Model**: Dockerized Python application (`Dockerfile`) running as a daemon process with health monitoring on ports 9000 (Prometheus metrics) and 9010 (health checks).

## Core Components

### 1. Oracle Daemon (`src/main.py`)
- **Purpose**: Main entry point orchestrating oracle execution lifecycle
- **Technology**: Python 3.12, poetry package manager (`pyproject.toml`)
- **Modules**:
  - Accounting (`src/modules/accounting/accounting.py`) - TVL updates, validator rewards, withdrawal requests
  - Ejector (`src/modules/ejector/ejector.py`) - Validator exit request management
  - CSM (`src/modules/csm/csm.py`) - Node operator attestation performance tracking
- **Execution Modes**: Daemon (continuous) or manual (single-run with user confirmation)

### 2. External Data Providers (`src/providers/`)

#### Execution Layer Client (`src/providers/execution/`)
- **Interface**: JSON-RPC over HTTP to Ethereum execution nodes (Geth, Besu, Erigon)
- **Configuration**: `EXECUTION_CLIENT_URI` environment variable supporting multiple URIs
- **Fallback**: Multi-provider with automatic failover (`src/web3py/extensions/fallback.py`)
- **Requirements**: Archive node with 2-week history minimum

#### Consensus Layer Client (`src/providers/consensus/client.py`)
- **Interface**: Beacon API over HTTP (`ConsensusClient` class)
- **Configuration**: `CONSENSUS_CLIENT_URI` supporting multiple endpoints
- **Requirements**: Archive consensus node with historic state reconstruction
- **Critical APIs**: Block roots, validator states, attestation committees

#### Keys API Service (`src/providers/keys/client.py`)
- **Purpose**: External service providing validator public keys from staking modules
- **Interface**: HTTP REST API (`KeysAPIClient` class)
- **Configuration**: `KEYS_API_URI` environment variable
- **Validation**: Checks blockNumber metadata to ensure data freshness

#### IPFS Providers (`src/providers/ipfs/`)
- **Purpose**: Decentralized storage for CSM performance reports and logs
- **Implementations**:
  - Storacha (`src/providers/ipfs/storacha.py`) - Priority provider with CAR file uploads
  - LidoIPFS (`src/providers/ipfs/lido_ipfs.py`) - Lido-operated IPFS cluster
  - Pinata (`src/providers/ipfs/pinata.py`) - Third-party pinning service with JWT auth
  - Kubo (`src/providers/ipfs/kubo.py`) - Local IPFS node support
- **Credentials**: JWT tokens, bearer tokens, API secrets stored in environment variables

### 3. Smart Contract Interactions (`src/providers/execution/contracts/`)

#### HashConsensus Contract (`hash_consensus.py`)
- **Purpose**: Coordinates oracle committee consensus on report hashes
- **Operations**: Submit report hash, retrieve current frame, member management
- **Address Resolution**: Via LidoLocator contract

#### Oracle Report Contracts
- **AccountingOracle** (`accounting_oracle.py`) - Receives TVL and withdrawal data
- **ExitBusOracle** (`exit_bus_oracle.py`) - Receives validator exit requests
- **CSFeeOracle** (`cs_fee_oracle.py`) - Receives CSM performance reports
- **Methods**: `submitReport()`, `submitReportData()`, `submitReportExtraDataList()`

#### Lido Protocol Contracts (`src/web3py/extensions/contracts.py`)
- **LidoLocator**: Central registry for all contract addresses
- **StakingRouter**: Manages staking module interactions
- **WithdrawalQueueNFT**: Withdrawal request queue
- **Burner, Accounting, VaultHub**: Supporting protocol contracts

### 4. Transaction Management (`src/web3py/extensions/tx_utils.py`)

#### TransactionUtils Module
- **Signing**: Private key-based transaction signing using `eth_account` library
- **Gas Management**: Dynamic fee calculation with EIP-1559 support
  - Base fee calculation from latest block
  - Priority fee from percentile-based fee history
  - Gas estimation with configurable addition (`TX_GAS_ADDITION`)
- **Validation**: Static call simulation before signing
- **Dry Mode**: Operates without private key, logs transactions without submission

### 5. Observability (`src/metrics/`)

#### Prometheus Metrics (`src/metrics/prometheus/`)
- **Endpoint**: `:9000/metrics`
- **Metrics**: Account balance, slot numbers, transaction counts, frame states, RPC durations
- **Labels**: Network, layer, provider, status, module

#### Health Monitoring (`src/metrics/healthcheck_server.py`)
- **Endpoint**: `:9010/healthcheck`
- **Mechanism**: Pulse-based liveness with timeout tracking
- **Integration**: Docker HEALTHCHECK directive

#### Logging (`src/metrics/logging.py`)
- **Format**: Structured JSON logs to stdout
- **Content**: Module execution, RPC calls, transaction details, errors
- **Sensitive Data**: Private keys and API tokens excluded via `PUBLIC_ENV_VARS`

### 6. Configuration Management (`src/variables.py`)

#### Environment Variables
- **Critical Secrets**:
  - `MEMBER_PRIV_KEY` / `MEMBER_PRIV_KEY_FILE` - Oracle member Ethereum private key
  - IPFS provider credentials (JWT, bearer tokens, auth secrets)
  - Client URIs (may contain authentication credentials)
- **Helper Function**: `from_file_or_env()` (`src/utils/env.py`) - Reads from file path or direct env var
- **Separation**: `PUBLIC_ENV_VARS` vs `PRIVATE_ENV_VARS` to prevent credential logging

## Data Flow Summary

1. **Data Collection Phase**: Oracle queries EL/CL clients and Keys API for current blockchain state
2. **Report Calculation**: Processes collected data to compute protocol metrics (TVL, exits, performance)
3. **Hash Consensus Phase**: Submits keccak256 hash of report to HashConsensus contract
4. **Report Submission Phase**: After quorum, submits actual report data to oracle contracts
5. **Extra Data Phase** (Accounting only): Multi-transaction submission of detailed operator data
6. **IPFS Upload Phase** (CSM only): Uploads performance logs to multiple IPFS providers for redundancy

## Trust Assumptions

- **Execution/Consensus Clients**: Oracle trusts node operators to provide honest blockchain data
- **Keys API Service**: Trusted to provide accurate validator key mappings
- **IPFS Providers**: Trusted for content availability but CID validation performed
- **Smart Contracts**: Immutable on-chain logic enforces consensus and validation rules
- **Private Key Security**: Operator responsible for securing oracle member credentials


---

## Data Flow Diagrams

# Data Flow Diagrams

## Oracle Initialization and Provider Setup

This diagram shows the startup sequence where the oracle establishes connections to external data sources and validates configuration.

```mermaid
graph TB
    subgraph "Operator Environment (Untrusted)"
        ENV[Environment Variables<br/>Private Keys, URIs, Tokens]
        Operator[Oracle Operator]
    end

    subgraph "Oracle Process (Trusted)"
        Main[Main Entry Point<br/>src/main.py]
        VarLoader[Variable Loader<br/>src/variables.py]
        ProviderInit[Provider Initialization<br/>Web3, CC, KAC, IPFS]
        ChainCheck[Chain ID Validation]
    end

    subgraph "External Services (Semi-Trusted)"
        EL[Execution Layer Client]
        CL[Consensus Layer Client]
        KAPI[Keys API Service]
        IPFS[IPFS Providers]
    end

    Operator -->|Execute with env vars| Main
    Main -->|Load configuration| VarLoader
    VarLoader -->|Read secrets| ENV
    Main -->|Initialize providers| ProviderInit
    ProviderInit -->|Connect| EL
    ProviderInit -->|Connect| CL
    ProviderInit -->|Connect| KAPI
    ProviderInit -->|Connect| IPFS
    ProviderInit -->|Verify consistency| ChainCheck
    ChainCheck -->|Query chain_id| EL
    ChainCheck -->|Query chain_id| CL
    ChainCheck -->|Query chain_id| KAPI
```

**Why it matters**: The initialization phase loads sensitive credentials from the environment and establishes connections to multiple external services. If environment variables are leaked or external services are compromised, attackers could impersonate the oracle or access sensitive data. Chain ID validation is critical to prevent cross-chain replay attacks.

**Code references**: `src/main.py` (lines 40-95), `src/variables.py` (lines 11-34), `src/utils/env.py`

---

## Accounting Module Report Flow

This diagram illustrates the complete accounting oracle cycle including consensus, report submission, and extra data handling.

```mermaid
graph TB
    subgraph "Oracle Process (Trusted)"
        Daemon[Daemon Loop<br/>src/modules/accounting/accounting.py]
        DataCollect[Data Collection<br/>Validators, TVL, Withdrawals]
        CalcReport[Calculate Report Data<br/>Bunker checks, balances]
        HashCalc[Calculate Report Hash<br/>keccak256]
        BuildTx[Build Transaction<br/>src/web3py/extensions/tx_utils.py]
        SignTx[Sign Transaction<br/>eth_account]
    end

    subgraph "Blockchain (Immutable)"
        HashCon[HashConsensus Contract<br/>assets/HashConsensus.json]
        AcctOracle[AccountingOracle Contract<br/>assets/AccountingOracle.json]
        LidoContracts[Lido Protocol Contracts]
    end

    subgraph "External Data Sources (Semi-Trusted)"
        EL[Execution Layer]
        CL[Consensus Layer]
        KAPI[Keys API]
    end

    Daemon -->|Query state| EL
    Daemon -->|Query validators| CL
    Daemon -->|Fetch keys| KAPI
    Daemon -->|Collect data| DataCollect
    DataCollect -->|Compute metrics| CalcReport
    CalcReport -->|Hash data| HashCalc
    HashCalc -->|submitReport| BuildTx
    BuildTx -->|Sign with private key| SignTx
    SignTx -->|Broadcast| HashCon
    HashCon -->|Wait for quorum| HashCon
    HashCon -.->|Trigger after consensus| AcctOracle
    CalcReport -->|submitReportData| BuildTx
    SignTx -->|Broadcast| AcctOracle
    AcctOracle -->|Update protocol state| LidoContracts
    CalcReport -->|submitReportExtraDataList| BuildTx
    SignTx -->|Broadcast| AcctOracle
```

**Why it matters**: This flow crosses critical trust boundaries between external data sources, the oracle process, and immutable smart contracts. The oracle must validate all external data before signing and submitting transactions that directly impact protocol TVL and user funds. The multi-phase submission (hash consensus, main report, extra data) creates multiple attack surfaces if any phase is compromised.

**Code references**:
- Main flow: `src/modules/accounting/accounting.py`
- Hash consensus: `src/modules/submodules/consensus.py` (lines 135-248)
- Transaction signing: `src/web3py/extensions/tx_utils.py` (lines 109-121)
- Contract interaction: `src/providers/execution/contracts/accounting_oracle.py`

---

## CSM Module IPFS Upload Flow

This diagram shows how the CSM module uploads performance data to multiple IPFS providers with consensus-based CID validation.

```mermaid
graph TB
    subgraph "Oracle Process (Trusted)"
        CSMModule[CSM Oracle Module<br/>src/modules/csm/csm.py]
        BuildTree[Build Merkle Trees<br/>Rewards & Strikes]
        CreateReport[Create Report JSON]
        IPFSExt[IPFS Extension<br/>src/web3py/extensions/ipfs.py]
    end

    subgraph "IPFS Network (Decentralized/Untrusted)"
        Storacha[Storacha Provider<br/>src/providers/ipfs/storacha.py]
        LidoIPFS[Lido IPFS Cluster<br/>src/providers/ipfs/lido_ipfs.py]
        Pinata[Pinata Service<br/>src/providers/ipfs/pinata.py]
        Kubo[Kubo Node<br/>src/providers/ipfs/kubo.py]
    end

    subgraph "Blockchain (Immutable)"
        CSFeeOracle[CSFeeOracle Contract<br/>assets/CSFeeOracle.json]
    end

    CSMModule -->|Process attestations| BuildTree
    BuildTree -->|Generate report| CreateReport
    CreateReport -->|Upload with credentials| IPFSExt
    IPFSExt -->|HTTP POST with auth| Storacha
    IPFSExt -->|HTTP POST with bearer token| LidoIPFS
    IPFSExt -->|HTTP POST with JWT| Pinata
    IPFSExt -->|RPC call| Kubo
    Storacha -->|Return CID| IPFSExt
    LidoIPFS -->|Return CID| IPFSExt
    Pinata -->|Return CID| IPFSExt
    Kubo -->|Return CID| IPFSExt
    IPFSExt -->|Select CID by quorum| IPFSExt
    IPFSExt -->|Include in report| CSMModule
    CSMModule -->|submitReportData with CID| CSFeeOracle
```

**Why it matters**: The oracle authenticates to multiple third-party IPFS services using stored credentials. If these credentials are compromised, attackers could upload malicious content or prevent legitimate uploads. The multi-provider approach with CID validation provides defense-in-depth, but credential exposure remains a critical risk. The selected CID is submitted on-chain and used by the protocol, so CID manipulation could impact operator rewards.

**Code references**:
- Upload orchestration: `src/web3py/extensions/ipfs.py`
- Provider implementations: `src/providers/ipfs/storacha.py`, `src/providers/ipfs/pinata.py`, `src/providers/ipfs/lido_ipfs.py`
- Credential loading: `src/variables.py` (lines 15-27)
- CSM report: `src/modules/csm/csm.py`

---

## Transaction Signing and Submission Flow

This diagram details the transaction lifecycle from construction to blockchain inclusion.

```mermaid
graph TB
    subgraph "Oracle Process (Trusted)"
        Module[Oracle Module]
        TxUtils[TransactionUtils<br/>src/web3py/extensions/tx_utils.py]
        GasCalc[Gas Estimation<br/>EIP-1559 fees]
        StaticCall[Static Call Simulation]
        Account[eth_account Library<br/>Private Key]
    end

    subgraph "Operator Control (Semi-Trusted)"
        EnvKey[MEMBER_PRIV_KEY<br/>Environment Variable]
        KeyFile[Private Key File<br/>MEMBER_PRIV_KEY_FILE]
    end

    subgraph "Blockchain Network (Untrusted)"
        ELNode[Execution Layer Node]
        Mempool[Public Mempool]
        Miners[Block Producers]
        Contract[Oracle Contract]
    end

    Module -->|Build transaction| TxUtils
    TxUtils -->|Load private key| EnvKey
    TxUtils -->|Or read from file| KeyFile
    EnvKey -->|Initialize account| Account
    KeyFile -->|Initialize account| Account
    TxUtils -->|Query fee_history| ELNode
    TxUtils -->|Calculate fees| GasCalc
    TxUtils -->|Test execution| StaticCall
    StaticCall -->|call method on contract| ELNode
    TxUtils -->|Sign transaction| Account
    Account -->|ECDSA signature| TxUtils
    TxUtils -->|send_raw_transaction| ELNode
    ELNode -->|Broadcast| Mempool
    Mempool -->|Include in block| Miners
    Miners -->|Execute| Contract
```

**Why it matters**: This is the most critical trust boundary where the private key is used to sign transactions that control protocol state. The private key flows from environment/filesystem through the oracle process to the signing operation. Any compromise in this chain (environment exposure, memory dump, logging) could allow an attacker to submit malicious reports. The static call simulation provides some protection against erroneous transactions, but doesn't prevent intentionally malicious data.

**Code references**:
- Transaction signing: `src/web3py/extensions/tx_utils.py` (lines 109-121)
- Private key loading: `src/variables.py` (lines 29-34), `src/utils/env.py`
- Gas calculation: `src/web3py/extensions/tx_utils.py` (lines 65-90)

---

## Multi-Provider Fallback and Chain ID Validation

This diagram shows the provider failover mechanism and chain consistency validation.

```mermaid
graph TB
    subgraph "Oracle Process (Trusted)"
        Oracle[Oracle Main Process]
        Fallback[FallbackProviderModule<br/>src/web3py/extensions/fallback.py]
        ChainCheck[Chain ID Validator<br/>src/main.py:124-137]
    end

    subgraph "External Providers (Semi-Trusted)"
        EL1[Execution Client 1]
        EL2[Execution Client 2]
        ELN[Execution Client N]

        CL1[Consensus Client 1]
        CL2[Consensus Client 2]

        KAPI1[Keys API Instance 1]
        KAPI2[Keys API Instance 2]
    end

    Oracle -->|Initialize with URIs| Fallback
    Fallback -->|Try primary| EL1
    EL1 -.->|Failure/timeout| Fallback
    Fallback -->|Failover| EL2
    EL2 -.->|Failure/timeout| Fallback
    Fallback -->|Failover| ELN

    Oracle -->|Validate consistency| ChainCheck
    ChainCheck -->|eth_chainId| EL1
    ChainCheck -->|Query chain config| CL1
    ChainCheck -->|Query metadata| KAPI1
    ChainCheck -->|Compare chain IDs| ChainCheck
```

**Why it matters**: The oracle can be configured with multiple providers for redundancy. If providers serve data from different chains (mainnet vs testnet) or have inconsistent state, the oracle could submit incorrect reports. The chain ID validation at startup is critical to detect misconfiguration before any reports are signed. However, this is a one-time check - runtime provider consensus verification is not performed, so a compromised provider during operation could still serve malicious data.

**Code references**:
- Fallback logic: `src/web3py/extensions/fallback.py`
- Chain validation: `src/main.py` (lines 124-137)
- Provider consistency: `src/providers/consistency.py`


---

## Trust Boundaries

# Trust Boundaries

## Overview

Trust boundaries represent the points where data crosses from one security domain to another. Proper validation, authentication, and authorization are critical at these boundaries to prevent unauthorized access or data manipulation.

## Trust Boundary Zones

```mermaid
graph TB
    subgraph "Zero Trust Zone - Internet"
        Attacker[Potential Attackers]
        PublicNet[Public Networks]
    end

    subgraph "Semi-Trusted Zone - External Services"
        ELClient[Execution Layer Nodes]
        CLClient[Consensus Layer Nodes]
        KeysAPI[Keys API Service]
        IPFSServices[IPFS Providers<br/>Storacha, Pinata, Lido IPFS, Kubo]
    end

    subgraph "Operator-Controlled Zone"
        Host[Host System]
        Docker[Docker Container]
        EnvVars[Environment Variables]
        FileSystem[Mounted Volumes]
    end

    subgraph "Oracle Process Zone - Trusted"
        OracleRuntime[Oracle Python Process]
        Memory[In-Memory Secrets<br/>Private Keys, API Tokens]
        ProviderClients[Provider Client Libraries]
    end

    subgraph "Blockchain Zone - Immutable"
        SmartContracts[Lido Smart Contracts]
        HashConsensus[Hash Consensus Contract]
        Mempool[Transaction Mempool]
    end

    PublicNet -.->|Network interception| ELClient
    PublicNet -.->|Network interception| CLClient
    Attacker -.->|Compromise attempts| ELClient
    Attacker -.->|Compromise attempts| KeysAPI
    Attacker -.->|Compromise attempts| IPFSServices

    Host -->|Container runtime| Docker
    Docker -->|Mount| FileSystem
    Docker -->|Inject| EnvVars
    EnvVars -->|Load at startup| OracleRuntime
    FileSystem -->|Read key files| OracleRuntime

    OracleRuntime -->|HTTP/HTTPS| ELClient
    OracleRuntime -->|HTTP/HTTPS| CLClient
    OracleRuntime -->|HTTP/HTTPS| KeysAPI
    OracleRuntime -->|HTTP/HTTPS with auth| IPFSServices
    OracleRuntime -->|Store credentials| Memory

    OracleRuntime -->|Sign & broadcast| Mempool
    Mempool -->|Include in block| SmartContracts
    SmartContracts -->|Validate & execute| HashConsensus
```

## Detailed Trust Boundary Analysis

### Boundary 1: Operator Environment → Oracle Process

**Location**: `src/variables.py`, `src/utils/env.py`, `Dockerfile`

**Description**: Credentials and configuration flow from the operator's environment into the oracle process at startup.

**Data Crossing Boundary**:
- Private keys (`MEMBER_PRIV_KEY` or file path)
- IPFS provider credentials (JWT tokens, bearer tokens, auth secrets)
- Client URIs (may contain embedded authentication)
- Configuration parameters

**Security Controls**:
- Environment variable separation (`PUBLIC_ENV_VARS` vs `PRIVATE_ENV_VARS` in `src/variables.py:132-184`)
- File-based secret loading to avoid command-line exposure (`src/utils/env.py`)
- Docker secrets mounting (documented in `README.md`)
- Non-root user execution in container (`Dockerfile:74` - runs as `www-data`)

**Threats**:
- **Information Disclosure**: Environment variable leakage through process listing, container inspection, or logs
- **Tampering**: Malicious environment injection if operator system is compromised
- **Elevation of Privilege**: Access to private key grants full oracle authority

**Gaps**:
- No encryption of secrets at rest in environment or files
- No secret rotation mechanism
- Private key stored in plain text

---

### Boundary 2: Oracle Process → External Data Providers

**Location**: `src/providers/consensus/client.py`, `src/providers/execution/`, `src/providers/keys/client.py`

**Description**: Oracle queries blockchain data from external nodes and services over HTTP(S).

**Data Crossing Boundary**:
- Outbound: RPC requests, API calls, query parameters
- Inbound: Blockchain state, validator data, key mappings, block headers

**Security Controls**:
- Multi-provider fallback with automatic failover (`src/web3py/extensions/fallback.py`)
- Chain ID consistency validation at startup (`src/main.py:124-137`)
- Timeout and retry configuration for resilience
- TLS/HTTPS expected but not enforced in code
- Response validation for specific data types

**Threats**:
- **Spoofing**: Compromised provider serving data from wrong chain or forked state
- **Tampering**: Man-in-the-middle attacks if HTTPS is not used or certificates not validated
- **Information Disclosure**: Provider logs could reveal oracle query patterns
- **Denial of Service**: Provider unavailability or rate limiting
- **Elevation of Privilege**: If provider serves malicious data that passes validation

**Gaps**:
- No TLS certificate pinning or validation enforcement visible in code
- Chain ID validation is one-time at startup, not continuous
- No cryptographic verification of provider responses (e.g., signature validation)
- Provider URIs from environment could use HTTP instead of HTTPS
- No mutual TLS authentication between oracle and providers

---

### Boundary 3: Oracle Process → IPFS Services

**Location**: `src/providers/ipfs/storacha.py`, `src/providers/ipfs/pinata.py`, `src/providers/ipfs/lido_ipfs.py`

**Description**: CSM module uploads performance reports to multiple IPFS providers using API authentication.

**Data Crossing Boundary**:
- Outbound: Report data (JSON), authentication headers (JWT, bearer tokens, auth secrets)
- Inbound: Content IDs (CIDs), upload confirmations

**Security Controls**:
- JWT token validation for Pinata (`src/utils/jwt.py` - referenced in `src/providers/ipfs/pinata.py:26`)
- Multi-provider upload with CID consensus (`src/main.py:140-153` - priority order)
- HTTPS endpoints for all providers
- CID validation configurable (`IPFS_VALIDATE_CID` in `src/variables.py:87`)
- Timeout protection (`HTTP_REQUEST_TIMEOUT_IPFS`)

**Threats**:
- **Spoofing**: Provider could return fake CID without actually storing content
- **Tampering**: Provider could modify content before storage (mitigated by CID cryptographic hash)
- **Information Disclosure**: Credentials sent in HTTP headers could be logged or intercepted
- **Denial of Service**: Provider outages prevent report submission
- **Elevation of Privilege**: Compromised credentials allow attackers to upload arbitrary content

**Gaps**:
- No verification that uploaded content is retrievable after upload
- Credentials stored in plain text in environment
- Storacha receives auth secrets in HTTP headers (`src/providers/ipfs/storacha.py:40-44`)
- No credential rotation mechanism
- Dedicated gateway token for Pinata sent in plain text

---

### Boundary 4: Oracle Process → Blockchain Network

**Location**: `src/web3py/extensions/tx_utils.py`

**Description**: Signed transactions broadcast to Ethereum execution layer for inclusion in blocks.

**Data Crossing Boundary**:
- Outbound: Signed transactions with report data, hash submissions
- Inbound: Transaction receipts, contract state

**Security Controls**:
- Transaction static call simulation before signing (`src/web3py/extensions/tx_utils.py:47-63`)
- ECDSA signature verification by blockchain protocol
- Gas estimation to prevent out-of-gas failures
- Manual confirmation mode available (`DAEMON=False` in `src/variables.py:57-68`)
- Transaction wait and status verification

**Threats**:
- **Spoofing**: Execution node could claim transaction was included when it wasn't
- **Tampering**: Transaction could be modified in mempool (prevented by signature)
- **Repudiation**: Transaction is permanently recorded on-chain
- **Information Disclosure**: Transaction data is public on blockchain
- **Denial of Service**: High gas prices or mempool congestion prevent inclusion
- **Elevation of Privilege**: Front-running or MEV extraction by block producers

**Gaps**:
- No protection against MEV (Maximum Extractable Value) attacks
- Transaction revert after submission is not retried automatically
- No flashbots or private mempool support
- No slippage protection on gas price spikes
- Static call simulation doesn't prevent all failure modes (e.g., state changes between simulation and execution)

---

### Boundary 5: Internal - User Account → Root Permissions

**Location**: `Dockerfile`

**Description**: Container execution as non-privileged user to limit impact of container compromise.

**Security Controls**:
- Container runs as `www-data` user, not root (`Dockerfile:74`)
- File permissions set with `chown` (`Dockerfile:68`)
- Minimal base image (Python 3.12 slim)
- Apt cache cleanup to reduce attack surface

**Threats**:
- **Elevation of Privilege**: Container escape to host system
- **Tampering**: Malicious image could run as root if Dockerfile modified

**Gaps**:
- No AppArmor or SELinux profiles specified
- No read-only filesystem for application code
- Healthcheck uses localhost network which could be exploited
- No resource limits (CPU, memory) enforced in Dockerfile

---

### Boundary 6: Oracle Process ← Smart Contracts

**Location**: `src/web3py/extensions/contracts.py`, `src/providers/execution/contracts/`

**Description**: Oracle reads contract state to determine reporting requirements and validate permissions.

**Data Crossing Boundary**:
- Inbound: Contract addresses, frame configurations, member roles, consensus state
- Outbound: Contract function calls (read-only)

**Security Controls**:
- Contract address resolution through LidoLocator registry (`src/web3py/extensions/contracts.py:66-75`)
- Contract version compatibility checks (`COMPATIBLE_CONTRACT_VERSION` in each module)
- Consensus version validation
- Role-based access control verification (checking `SUBMIT_DATA_ROLE`)

**Threats**:
- **Spoofing**: If LidoLocator address is wrong, oracle interacts with fake contracts
- **Tampering**: Execution client could return fake contract state
- **Information Disclosure**: Contract state is public but could reveal oracle strategy
- **Denial of Service**: Contract paused state prevents reporting

**Gaps**:
- LidoLocator address from environment variable, not hardcoded or validated
- No contract code verification (e.g., comparing bytecode hash)
- Contract address changes detected but oracle restart required (`has_contract_address_changed()`)

---

## Trust Boundary Summary

| Boundary | Trust Level | Primary Controls | Critical Gaps |
|----------|-------------|------------------|---------------|
| Operator → Oracle | Semi-Trusted | Env var separation, non-root user | No encryption at rest, no secret rotation |
| Oracle → EL/CL Clients | Low Trust | Multi-provider fallback, chain ID check | No TLS enforcement, one-time validation |
| Oracle → IPFS | Low Trust | Multi-provider consensus, JWT validation | Plain text credentials, no upload verification |
| Oracle → Blockchain | Untrusted | Signature verification, static call simulation | No MEV protection, public mempool exposure |
| User → Root | Trusted Boundary | Non-root container execution | No mandatory access controls, localhost network |
| Contracts → Oracle | Immutable | Version checks, role validation | Address from env var, no code verification |

---

## Configuration Trust Boundary

**Critical Files**: `src/variables.py`, `.env` file (referenced but not in repo)

The configuration loading process represents a critical trust boundary. All security controls depend on proper configuration:

- **Network isolation**: Not configured in code
- **TLS/HTTPS**: Expected but not enforced
- **Authentication**: Credentials loaded without validation
- **Authorization**: Contract roles checked but oracle identity not verified at startup

An attacker who controls the configuration can bypass most security controls by:
- Pointing to malicious providers
- Using compromised credentials
- Disabling validation features
- Running in production mode with test private keys


---

## Data Flow Tables

# Data Flow Tables

## Authentication and Authorization Flows

| Flow ID | Source | Destination | Data Type | Protocol | Auth Method | Encryption | Sensitivity | Code Reference |
|---------|--------|-------------|-----------|----------|-------------|------------|-------------|----------------|
| AUTH-01 | Operator Environment | Oracle Process | Private Key | Process Env | None (file system) | None | **CRITICAL** - Full oracle authority | `src/variables.py:31-34` |
| AUTH-02 | Private Key File | Oracle Process | ECDSA Private Key | File I/O | File system permissions | None | **CRITICAL** - Transaction signing | `src/utils/env.py:8-13` |
| AUTH-03 | Oracle Process | Execution Layer | Chain ID Request | HTTP/JSON-RPC | None | TLS (assumed) | Low | `src/web3py/extensions/fallback.py:18-20` |
| AUTH-04 | Oracle Process | IPFS (Pinata) | JWT Token | HTTPS | Bearer JWT | TLS | **HIGH** - Upload auth | `src/providers/ipfs/pinata.py:30` |
| AUTH-05 | Oracle Process | IPFS (Storacha) | Auth Secret + Authorization | HTTPS | Custom headers | TLS | **HIGH** - Upload auth | `src/providers/ipfs/storacha.py:40-44` |
| AUTH-06 | Oracle Process | IPFS (Lido) | Bearer Token | HTTPS | Authorization header | TLS | **HIGH** - Upload auth | `src/providers/ipfs/lido_ipfs.py` |
| AUTH-07 | Oracle Process | HashConsensus Contract | Signed Transaction | JSON-RPC | ECDSA Signature | None (public blockchain) | **CRITICAL** - Report submission | `src/web3py/extensions/tx_utils.py:109-121` |
| AUTH-08 | Oracle Process | Oracle Contracts | Role Check Query | JSON-RPC | None | None | Low | `src/providers/execution/contracts/base_oracle.py:45-57` |

---

## Data Collection Flows

| Flow ID | Source | Destination | Data Type | Protocol | Auth Method | Encryption | Sensitivity | Code Reference |
|---------|--------|-------------|-----------|----------|-------------|------------|-------------|----------------|
| DATA-01 | Execution Layer | Oracle Process | Block Headers | JSON-RPC | None | TLS (assumed) | Medium - Protocol decisions depend on data | `src/providers/execution/` |
| DATA-02 | Execution Layer | Oracle Process | Contract State (Lido TVL) | JSON-RPC eth_call | None | TLS (assumed) | **HIGH** - Affects rebase calculations | `src/web3py/extensions/contracts.py:184-198` |
| DATA-03 | Consensus Layer | Oracle Process | Validator States | Beacon API | None | TLS (assumed) | **HIGH** - Exit/attestation data | `src/providers/consensus/client.py` |
| DATA-04 | Consensus Layer | Oracle Process | Block Attestations | Beacon API | None | TLS (assumed) | **HIGH** - CSM performance | `src/providers/consensus/client.py` |
| DATA-05 | Keys API | Oracle Process | Validator Public Keys | REST API | None | TLS (assumed) | Medium - Validator identity | `src/providers/keys/client.py:71-75` |
| DATA-06 | Keys API | Oracle Process | Module Operator Mappings | REST API | None | TLS (assumed) | Medium - Operator assignment | `src/providers/keys/client.py:77-86` |
| DATA-07 | Execution Layer | Oracle Process | Historical State (Archive) | JSON-RPC | None | TLS (assumed) | Medium - Bunker mode calculations | `README.md:84-92` |

---

## Report Calculation Flows

| Flow ID | Source | Destination | Data Type | Protocol | Auth Method | Encryption | Sensitivity | Code Reference |
|---------|--------|-------------|-----------|----------|-------------|------------|-------------|----------------|
| CALC-01 | Data Collection Module | Accounting Module | Validator Balances | In-Process | N/A | In-Memory | **HIGH** - TVL calculation | `src/modules/accounting/accounting.py` |
| CALC-02 | Bunker Service | Accounting Module | Bunker Mode Status | In-Process | N/A | In-Memory | **CRITICAL** - Affects withdrawals | `src/services/bunker.py` |
| CALC-03 | Validator State Service | Ejector Module | Exit Candidates | In-Process | N/A | In-Memory | **HIGH** - Validator exit decisions | `src/services/exit_order_iterator.py` |
| CALC-04 | Checkpoint Processor | CSM Module | Attestation Performance | In-Process | N/A | In-Memory | **HIGH** - Operator rewards | `src/modules/csm/checkpoint.py` |
| CALC-05 | Distribution Calculator | CSM Module | Merkle Tree Root | In-Process | N/A | In-Memory | **HIGH** - Reward distribution | `src/modules/csm/tree.py` |
| CALC-06 | Report Data | Hash Function | Report Hash (keccak256) | In-Process | N/A | N/A | Medium - Consensus submission | `src/modules/submodules/consensus.py` |

---

## Consensus and Submission Flows

| Flow ID | Source | Destination | Data Type | Protocol | Auth Method | Encryption | Sensitivity | Code Reference |
|---------|--------|-------------|-----------|----------|-------------|------------|-------------|----------------|
| CONS-01 | Oracle Process | HashConsensus Contract | Report Hash | JSON-RPC | ECDSA Signature | None (public) | Medium - Hash only | `src/providers/execution/contracts/hash_consensus.py:135-158` |
| CONS-02 | HashConsensus Contract | Oracle Process | Consensus State | JSON-RPC eth_call | None | None | Medium | `src/providers/execution/contracts/hash_consensus.py:117-133` |
| CONS-03 | Oracle Process | AccountingOracle | Main Report Data | JSON-RPC | ECDSA Signature | None (public) | **CRITICAL** - TVL/withdrawals | `src/providers/execution/contracts/accounting_oracle.py` |
| CONS-04 | Oracle Process | AccountingOracle | Extra Data (Operators) | JSON-RPC | ECDSA Signature | None (public) | **HIGH** - Operator exits | `src/providers/execution/contracts/accounting_oracle.py:38-48` |
| CONS-05 | Oracle Process | ExitBusOracle | Validator Exit List | JSON-RPC | ECDSA Signature | None (public) | **CRITICAL** - Forces validator exits | `src/providers/execution/contracts/exit_bus_oracle.py` |
| CONS-06 | Oracle Process | CSFeeOracle | Performance Report + CID | JSON-RPC | ECDSA Signature | None (public) | **HIGH** - Operator penalties | `src/providers/execution/contracts/cs_fee_oracle.py` |

---

## IPFS Upload and Retrieval Flows

| Flow ID | Source | Destination | Data Type | Protocol | Auth Method | Encryption | Sensitivity | Code Reference |
|---------|--------|-------------|-----------|----------|-------------|------------|-------------|----------------|
| IPFS-01 | CSM Module | Storacha | CAR File (Report Data) | HTTPS | Auth Secret + Authorization | TLS | **HIGH** - Performance data | `src/providers/ipfs/storacha.py:47-140` |
| IPFS-02 | CSM Module | Pinata | JSON Report | HTTPS | JWT Bearer Token | TLS | **HIGH** - Performance data | `src/providers/ipfs/pinata.py:71-88` |
| IPFS-03 | CSM Module | Lido IPFS | JSON Report | HTTPS | Bearer Token | TLS | **HIGH** - Performance data | `src/providers/ipfs/lido_ipfs.py` |
| IPFS-04 | CSM Module | Kubo | JSON Report | HTTP | None (local) | None | **HIGH** - Performance data | `src/providers/ipfs/kubo.py` |
| IPFS-05 | IPFS Providers | CSM Module | CID (Content ID) | HTTPS Response | N/A | TLS | Medium - Reference for verification | All IPFS providers |
| IPFS-06 | Oracle Process | IPFS Gateway | Content Retrieval Request | HTTPS | Gateway token (Pinata) | TLS | Low - Public retrieval | `src/providers/ipfs/pinata.py:45-69` |

---

## Transaction Management Flows

| Flow ID | Source | Destination | Data Type | Protocol | Auth Method | Encryption | Sensitivity | Code Reference |
|---------|--------|-------------|-----------|----------|-------------|------------|-------------|----------------|
| TX-01 | Transaction Builder | Gas Estimator | Transaction Parameters | JSON-RPC eth_estimateGas | None | TLS (assumed) | Low | `src/web3py/extensions/tx_utils.py:92-107` |
| TX-02 | Transaction Builder | Fee Calculator | Fee History Request | JSON-RPC eth_feeHistory | None | TLS (assumed) | Low | `src/web3py/extensions/tx_utils.py:72` |
| TX-03 | Transaction Builder | Static Call Simulator | Contract Call | JSON-RPC eth_call | None | TLS (assumed) | Medium - Validates success | `src/web3py/extensions/tx_utils.py:47-63` |
| TX-04 | Private Key | Transaction Signer | ECDSA Signature | In-Memory (eth_account) | N/A | In-Memory | **CRITICAL** - Signs with private key | `src/web3py/extensions/tx_utils.py:116` |
| TX-05 | Transaction Signer | Execution Layer | Raw Signed Transaction | JSON-RPC eth_sendRawTransaction | None | None (public mempool) | **CRITICAL** - Committed to chain | `src/web3py/extensions/tx_utils.py:118` |
| TX-06 | Execution Layer | Oracle Process | Transaction Receipt | JSON-RPC eth_getTransactionReceipt | None | TLS (assumed) | Medium - Confirms inclusion | `src/web3py/extensions/tx_utils.py:125` |

---

## Monitoring and Observability Flows

| Flow ID | Source | Destination | Data Type | Protocol | Auth Method | Encryption | Sensitivity | Code Reference |
|---------|--------|-------------|-----------|----------|-------------|------------|-------------|----------------|
| MON-01 | Oracle Modules | Prometheus Exporter | Metrics (Counters, Gauges) | In-Process | N/A | N/A | Low - Operational metrics | `src/metrics/prometheus/` |
| MON-02 | Prometheus Exporter | Scraper | Metrics Exposition | HTTP | None | None | Low | Port 9000 - `src/main.py:56-57` |
| MON-03 | Oracle Process | Health Server | Pulse Signal | HTTP | None | None (localhost) | Low | `src/metrics/healthcheck_server.py:17-23` |
| MON-04 | Docker Health Check | Health Server | Health Request | HTTP | None | None (localhost) | Low | Port 9010 - `Dockerfile:76-77` |
| MON-05 | All Modules | Logging System | Structured JSON Logs | stdout | N/A | N/A | **HIGH** - May contain addresses | `src/metrics/logging.py` |
| MON-06 | Oracle Process | OpsGenie API | Alert Payloads | HTTPS | API Key | TLS | Medium - Operational alerts | `src/variables.py:94-95` |

---

## Configuration and Initialization Flows

| Flow ID | Source | Destination | Data Type | Protocol | Auth Method | Encryption | Sensitivity | Code Reference |
|---------|--------|-------------|-----------|----------|-------------|------------|-------------|----------------|
| CONF-01 | Environment Variables | Variable Loader | All Configuration | OS Environment | Process isolation | None | **CRITICAL** - Contains secrets | `src/variables.py:1-105` |
| CONF-02 | File System | Variable Loader | Secret Files | File I/O | File permissions | None | **CRITICAL** - Private keys, tokens | `src/utils/env.py` |
| CONF-03 | Variable Loader | Logger | Public Configuration | In-Process | N/A | N/A | Low - Excludes secrets | `src/variables.py:132-168` |
| CONF-04 | Oracle Process | Provider Consistency Check | Chain ID Validation | JSON-RPC | None | TLS (assumed) | **HIGH** - Prevents wrong-chain reports | `src/main.py:124-137` |
| CONF-05 | LidoLocator Contract | Contract Loader | Contract Addresses | JSON-RPC eth_call | None | None | Medium - Determines targets | `src/web3py/extensions/contracts.py:66-147` |
| CONF-06 | Oracle Contracts | Compatibility Checker | Contract Versions | JSON-RPC eth_call | None | None | Medium - Prevents incompatible reports | `src/modules/submodules/consensus.py:77-95` |

---

## Data Sensitivity Classification

| Sensitivity Level | Examples | Impact of Disclosure | Code References |
|-------------------|----------|---------------------|-----------------|
| **CRITICAL** | Private keys, signed transactions, bunker mode triggers | Complete oracle compromise, protocol fund loss | `src/variables.py:31`, `src/web3py/extensions/tx_utils.py:116` |
| **HIGH** | IPFS credentials, validator state data, TVL calculations, operator performance | Unauthorized uploads, incorrect reports affecting rewards | `src/providers/ipfs/*.py`, `src/modules/accounting/` |
| Medium | Chain IDs, contract addresses, configuration parameters | Misconfiguration, denial of service | `src/variables.py:11-27` |
| Low | Metrics, health status, public blockchain data | Information leakage, operational intelligence | `src/metrics/` |

---

## Data Flow Risk Summary

### Highest Risk Flows
1. **AUTH-01, AUTH-02**: Private key loading - No encryption, plain text storage
2. **CONS-03, CONS-05**: Critical report submission - Direct impact on protocol funds
3. **TX-04, TX-05**: Transaction signing and broadcast - Irreversible on-chain actions
4. **CALC-02**: Bunker mode calculation - Affects withdrawal processing

### Missing Security Controls
- No encryption in transit enforcement (TLS/HTTPS assumed but not validated)
- No encryption at rest for credentials
- No mutual authentication with providers
- No transaction privacy (public mempool exposure)
- No credential rotation mechanism
- No audit logging of sensitive operations

### Data Retention
- In-memory data cleared on process restart
- Cached data stored on filesystem (`CACHE_PATH` in `src/variables.py:101`)
- No explicit cache encryption or secure deletion
- Logs to stdout captured by container runtime (retention depends on operator)


---

## STRIDE Analysis

# STRIDE Analysis

## Component: Oracle Daemon Process (`src/main.py`, `src/modules/*/`)

| STRIDE Category | Threat | Severity | Likelihood | Risk | Mitigations | Status |
|-----------------|--------|----------|------------|------|-------------|--------|
| **Spoofing** | Malicious actor runs fake oracle with legitimate-looking credentials | Critical | Medium | **HIGH** | Private key must be kept secret; no additional authentication beyond ECDSA signature | Partial - Key security relies on operator |
| **Spoofing** | Container image tampering to inject malicious code | High | Low | **MEDIUM** | Docker image reproducible builds documented (`docs/reproducible-builds.md` referenced in README:342-344) | Implemented |
| **Tampering** | Memory dump extracts private key from running process | Critical | Low | **HIGH** | No memory encryption; runs as non-root user (`Dockerfile:74`) | Partial - Process isolation only |
| **Tampering** | Attacker modifies environment variables to point to malicious providers | Critical | Medium | **HIGH** | Chain ID validation at startup (`src/main.py:124-137`); no runtime validation | Partial - One-time check |
| **Repudiation** | Oracle denies submitting malicious report | Low | Low | **LOW** | All transactions signed with private key and recorded on-chain; structured logging (`src/metrics/logging.py`) | Implemented |
| **Information Disclosure** | Private key leaked through logs | Critical | Low | **HIGH** | Private env vars excluded from logs (`src/variables.py:170-184`) | Implemented |
| **Information Disclosure** | API credentials exposed in Prometheus metrics | High | Low | **MEDIUM** | Credentials not included in metric labels; metrics on unauthenticated port 9000 | Partial - Port exposed |
| **Information Disclosure** | Process memory inspection reveals secrets | Critical | Low | **HIGH** | No memory encryption; container isolation provides minimal protection | Missing |
| **Denial of Service** | Excessive CPU/memory consumption crashes oracle | Medium | Medium | **MEDIUM** | No resource limits in Dockerfile; Python process can be OOM killed | Missing |
| **Denial of Service** | Daemon loop blocked by slow provider responses | Medium | Medium | **MEDIUM** | Timeouts configured per provider (`src/variables.py:71-86`); max cycle lifetime (`MAX_CYCLE_LIFETIME_IN_SECONDS`) | Implemented |
| **Elevation of Privilege** | Container escape to host system | High | Low | **MEDIUM** | Runs as non-root user; minimal base image | Partial - No mandatory access controls |
| **Elevation of Privilege** | Python dependency vulnerability leads to RCE | High | Medium | **HIGH** | Dependencies pinned in `poetry.lock`; no automated vulnerability scanning mentioned | Partial - Manual updates only |

---

## Component: Private Key Management (`src/variables.py:29-34`, `src/utils/env.py`)

| STRIDE Category | Threat | Severity | Likelihood | Risk | Mitigations | Status |
|-----------------|--------|----------|------------|------|-------------|--------|
| **Spoofing** | Attacker substitutes private key file with their own | Critical | Low | **HIGH** | File system permissions only; no key fingerprint validation | Missing |
| **Tampering** | Private key file modified while oracle is running | Critical | Low | **HIGH** | Key loaded once at startup; no runtime re-validation | Partial - Immutable after load |
| **Repudiation** | Private key used by unauthorized party | Critical | Low | **HIGH** | No audit trail of key access; only transaction signatures on-chain | Missing |
| **Information Disclosure** | Private key stored in plain text in environment/file | Critical | High | **CRITICAL** | No encryption at rest; documented in README (`MEMBER_PRIV_KEY` or `MEMBER_PRIV_KEY_FILE`) | Missing |
| **Information Disclosure** | Private key appears in container inspect or Docker logs | Critical | Medium | **CRITICAL** | File-based loading preferred (`from_file_or_env()` in `src/utils/env.py`); warning in code comments | Partial - Requires operator discipline |
| **Denial of Service** | Key file deleted or made unreadable during operation | Medium | Low | **MEDIUM** | Oracle exits with error if file not found (`src/utils/env.py:9-10`) | Implemented |
| **Elevation of Privilege** | Dry mode accidentally runs with production private key | High | Medium | **HIGH** | Explicit ACCOUNT check required (`variables.ACCOUNT` in `src/variables.py:30-34`) | Implemented |

---

## Component: Execution Layer Provider (`src/providers/execution/`, `src/web3py/extensions/fallback.py`)

| STRIDE Category | Threat | Severity | Likelihood | Risk | Mitigations | Status |
|-----------------|--------|----------|------------|------|-------------|--------|
| **Spoofing** | Compromised EL node serves data from wrong chain | Critical | Low | **HIGH** | Chain ID validation at startup (`src/main.py:124-137`); not continuous | Partial - One-time check |
| **Spoofing** | Man-in-the-middle attack on HTTP connection | Critical | Medium | **CRITICAL** | TLS assumed but not enforced; no certificate validation in code | Missing |
| **Tampering** | Attacker modifies RPC responses in transit | Critical | Medium | **CRITICAL** | No cryptographic verification of responses; TLS assumed | Missing |
| **Tampering** | Malicious provider serves forked or outdated state | High | Medium | **HIGH** | Multi-provider fallback (`FallbackProviderModule` in `src/web3py/extensions/fallback.py`); no consensus validation | Partial - Single provider trusted |
| **Repudiation** | Provider denies serving incorrect data | Low | Low | **LOW** | RPC metrics logged (`src/metrics/prometheus/basic.py`); no request/response signing | Partial - Metrics only |
| **Information Disclosure** | Provider logs reveal oracle query patterns | Medium | High | **MEDIUM** | No query obfuscation; patterns could reveal oracle logic | Missing |
| **Denial of Service** | Provider rate-limiting or blocking oracle | High | Medium | **HIGH** | Multi-provider fallback; retry logic with backoff | Implemented |
| **Denial of Service** | All configured providers simultaneously unavailable | High | Low | **HIGH** | Oracle exits after retry exhaustion; requires manual intervention | Implemented |
| **Elevation of Privilege** | Provider exploits oracle by serving malicious contract state | Critical | Low | **HIGH** | Contract version checks (`COMPATIBLE_CONTRACT_VERSION`); static call simulation | Partial - Limited validation |

---

## Component: Consensus Layer Provider (`src/providers/consensus/client.py`)

| STRIDE Category | Threat | Severity | Likelihood | Risk | Mitigations | Status |
|-----------------|--------|----------|------------|------|-------------|--------|
| **Spoofing** | Compromised CL node serves incorrect validator states | Critical | Low | **HIGH** | Multi-provider support; chain ID validation | Partial - No cryptographic proof |
| **Spoofing** | Attacker provides fake beacon block data | Critical | Medium | **HIGH** | Block root consistency checks possible but not evident in code | Missing |
| **Tampering** | Attestation data manipulated before reaching oracle | High | Medium | **HIGH** | No signature verification of beacon chain data | Missing |
| **Tampering** | Historic state reconstruction poisoned in archive node | High | Low | **HIGH** | No independent verification of historic states | Missing |
| **Repudiation** | CL node denies serving specific data | Low | Low | **LOW** | Request logging via Prometheus (`CL_REQUESTS_DURATION` in `src/providers/consensus/client.py:54`) | Partial |
| **Information Disclosure** | Query patterns reveal oracle reporting logic | Medium | High | **MEDIUM** | No query obfuscation | Missing |
| **Denial of Service** | Archive state unavailable for bunker calculations | High | Medium | **HIGH** | Retries with configurable count (`HTTP_REQUEST_RETRY_COUNT_CONSENSUS` in `src/variables.py:74`) | Implemented |
| **Elevation of Privilege** | Malicious validator data triggers oracle logic flaws | High | Low | **HIGH** | Input validation in data processing; Python type hints | Partial |

---

## Component: Keys API Service (`src/providers/keys/client.py`)

| STRIDE Category | Threat | Severity | Likelihood | Risk | Mitigations | Status |
|-----------------|--------|----------|------------|------|-------------|--------|
| **Spoofing** | Attacker runs fake Keys API with malicious key mappings | Critical | Low | **HIGH** | Version check (`ALLOWED_KAPI_VERSION` in `src/main.py:79`); chain ID validation | Partial |
| **Spoofing** | Keys API serves data from different chain | High | Medium | **HIGH** | Chain ID consistency check across all providers (`src/main.py:124-137`) | Implemented |
| **Tampering** | Key mappings modified to misattribute validators | Critical | Low | **HIGH** | Block number staleness check (`KeysOutdatedException` in `src/providers/keys/client.py:11-12, 66-68`) | Implemented |
| **Tampering** | Attacker intercepts and modifies key data in transit | High | Medium | **HIGH** | HTTPS assumed; no certificate pinning | Missing |
| **Repudiation** | Keys API denies serving specific key set | Low | Low | **LOW** | Request metrics logged (`KEYS_API_REQUESTS_DURATION`) | Partial |
| **Information Disclosure** | Keys API logs reveal which validators oracle is monitoring | Medium | High | **MEDIUM** | Unavoidable with current architecture | Accepted Risk |
| **Denial of Service** | Keys API stuck or returning stale data | High | High | **HIGH** | Block number validation with retries (`src/providers/keys/client.py:52-68`); long retry count (300) | Implemented |
| **Elevation of Privilege** | Malicious key data exploits report processing | Medium | Low | **MEDIUM** | Key validation in `_check_used_keys()` (`src/providers/keys/client.py:74`) | Implemented |

---

## Component: IPFS Providers (`src/providers/ipfs/*.py`)

| STRIDE Category | Threat | Severity | Likelihood | Risk | Mitigations | Status |
|-----------------|--------|----------|------------|------|-------------|--------|
| **Spoofing** | IPFS provider returns fake CID without storing content | High | Low | **HIGH** | Multi-provider consensus on CID (`src/main.py:140-153`); CID validation configurable | Implemented |
| **Spoofing** | Attacker impersonates Pinata/Storacha API endpoint | High | Low | **HIGH** | HTTPS with certificate validation (assumed); JWT validation for Pinata | Partial |
| **Tampering** | Provider modifies content before storing | Low | Low | **LOW** | CID is cryptographic hash of content; tampering changes CID | Implemented |
| **Tampering** | Attacker steals credentials and uploads malicious content | Critical | Medium | **CRITICAL** | Credentials in environment variables; no rotation; JWT validation | Partial - No rotation |
| **Repudiation** | Provider denies receiving upload | Medium | Low | **MEDIUM** | Upload returns CID as proof; no additional logging | Partial |
| **Information Disclosure** | JWT token leaked through logs or network capture | High | Medium | **HIGH** | JWT excluded from public logs; transmitted over HTTPS | Implemented |
| **Information Disclosure** | Storacha auth secrets exposed in headers | High | Medium | **HIGH** | Custom headers over HTTPS (`src/providers/ipfs/storacha.py:40-44`); no additional protection | Partial |
| **Denial of Service** | IPFS provider unavailable or rate-limited | High | Medium | **HIGH** | Multi-provider fallback; priority order with Storacha first | Implemented |
| **Denial of Service** | All IPFS providers simultaneously fail | Critical | Low | **HIGH** | Oracle cannot submit CSM report; manual intervention required | Accepted Risk |
| **Elevation of Privilege** | Compromised credentials used to upload malicious CIDs | High | Medium | **HIGH** | CID included in signed on-chain transaction; consensus may validate | Partial |

---

## Component: Transaction Signing and Submission (`src/web3py/extensions/tx_utils.py`)

| STRIDE Category | Threat | Severity | Likelihood | Risk | Mitigations | Status |
|-----------------|--------|----------|------------|------|-------------|--------|
| **Spoofing** | Attacker submits transaction pretending to be oracle | Critical | Low | **HIGH** | ECDSA signature verification by blockchain; only oracle has private key | Implemented |
| **Tampering** | Transaction modified after signing but before broadcast | Low | Low | **LOW** | Signature covers entire transaction; any modification invalidates signature | Implemented |
| **Tampering** | Block producer modifies transaction in mempool | Critical | Low | **HIGH** | Signature prevents modification; but producer can censor/reorder | Partial - Censorship possible |
| **Repudiation** | Oracle denies submitting specific transaction | Low | Low | **LOW** | Transactions permanently recorded on-chain with signature | Implemented |
| **Information Disclosure** | Transaction data exposed in public mempool | Medium | High | **MEDIUM** | All blockchain data is public by design; report data intentionally public | Accepted Risk |
| **Denial of Service** | Gas price spike prevents transaction inclusion | High | Medium | **HIGH** | Dynamic fee calculation with configurable min/max (`src/variables.py:53-55`); no auto-retry on failure | Partial |
| **Denial of Service** | Transaction reverted due to state changes | Medium | Medium | **MEDIUM** | Static call simulation before signing (`src/web3py/extensions/tx_utils.py:47-63`) | Implemented |
| **Elevation of Privilege** | MEV bot front-runs oracle transaction | Medium | Medium | **MEDIUM** | No protection; transactions in public mempool | Missing |
| **Elevation of Privilege** | Attacker exploits transaction revert to manipulate protocol state | Medium | Low | **MEDIUM** | Failed transactions logged; prometheus metrics track failure count | Partial |

---

## Component: Smart Contract Interactions (`src/providers/execution/contracts/`, `src/web3py/extensions/contracts.py`)

| STRIDE Category | Threat | Severity | Likelihood | Risk | Mitigations | Status |
|-----------------|--------|----------|------------|------|-------------|--------|
| **Spoofing** | Oracle interacts with fake Lido contracts | Critical | Low | **HIGH** | LidoLocator address from environment variable; not hardcoded | Missing - No address validation |
| **Spoofing** | Contract address changed during operation | Medium | Low | **MEDIUM** | `has_contract_address_changed()` detection (`src/web3py/extensions/contracts.py:60-64`); requires manual restart | Partial |
| **Tampering** | Execution client returns fake contract state | Critical | Low | **HIGH** | No independent verification; trusts EL provider | Missing |
| **Tampering** | Attacker front-runs oracle to manipulate contract state | High | Medium | **HIGH** | HashConsensus enforces frame deadlines; static call simulation | Partial |
| **Repudiation** | Contract denies receiving oracle report | Low | Low | **LOW** | Transaction receipt proves inclusion; contract events logged | Implemented |
| **Information Disclosure** | Contract state reveals oracle strategy | Low | High | **LOW** | Contract state is public; oracle logic can be inferred | Accepted Risk |
| **Denial of Service** | Contract paused, preventing oracle reports | Medium | Low | **MEDIUM** | Contract pause state checked; oracle waits (`CONTRACT_ON_PAUSE` metric) | Implemented |
| **Denial of Service** | Report rejected due to version mismatch | Medium | Medium | **MEDIUM** | Version compatibility checks at startup (`src/modules/submodules/consensus.py:77-95`) | Implemented |
| **Elevation of Privilege** | Oracle lacks required role to submit data | High | Low | **HIGH** | Role check via `hasRole()` (`src/providers/execution/contracts/base_oracle.py:45-57`); oracle exits if not member | Implemented |
| **Elevation of Privilege** | Malicious contract upgrade changes oracle behavior | Critical | Low | **HIGH** | Contract upgrades governed by DAO; oracle checks version compatibility | Partial - Governance dependent |

---

## Component: Hash Consensus Protocol (`src/modules/submodules/consensus.py`, `src/providers/execution/contracts/hash_consensus.py`)

| STRIDE Category | Threat | Severity | Likelihood | Risk | Mitigations | Status |
|-----------------|--------|----------|------------|------|-------------|--------|
| **Spoofing** | Non-member submits report hash | High | Low | **HIGH** | Contract enforces member-only access; oracle checks `is_report_member` | Implemented |
| **Tampering** | Attacker submits hash for different data than local calculation | High | Medium | **HIGH** | Majority consensus required (quorum); oracle recalculates if hash mismatches | Implemented |
| **Tampering** | Oracle submits hash but different report data | Medium | Low | **MEDIUM** | Contract verifies hash matches submitted data (`submitReportData` checks hash) | Implemented |
| **Repudiation** | Oracle denies voting for specific hash | Low | Low | **LOW** | All votes recorded on-chain with signatures | Implemented |
| **Information Disclosure** | Report hash reveals report content before submission | Low | Medium | **LOW** | Hash is one-way function; content not revealed until data submission | Implemented |
| **Denial of Service** | Oracle misses reporting frame due to timing | High | Medium | **HIGH** | Frame deadline enforced by contract; `SUBMIT_DATA_DELAY_IN_SLOTS` coordination (`src/variables.py:61`) | Implemented |
| **Denial of Service** | Insufficient quorum prevents report submission | High | High | **HIGH** | Requires majority of members; no single-oracle mitigation | Accepted Risk - Governance |
| **Elevation of Privilege** | Attacker becomes oracle member | Critical | Low | **HIGH** | Member management controlled by DAO governance; not oracle responsibility | Accepted Risk - Governance |

---

## Component: Monitoring and Observability (`src/metrics/`)

| STRIDE Category | Threat | Severity | Likelihood | Risk | Mitigations | Status |
|-----------------|--------|----------|------------|------|-------------|--------|
| **Spoofing** | Attacker sends fake metrics to Prometheus | Low | Low | **LOW** | Metrics endpoint unauthenticated but oracle pushes, doesn't pull | Partial |
| **Tampering** | Metrics modified to hide oracle misbehavior | Medium | Low | **MEDIUM** | Metrics served directly from oracle process; no external modification possible | Implemented |
| **Repudiation** | Operator denies observing specific metric value | Low | Medium | **LOW** | Metrics are real-time only; no persistence in oracle | Missing - No historical metrics |
| **Information Disclosure** | Metrics reveal oracle member address | High | High | **HIGH** | Address included in metrics (`account_balance` with label); port unauthenticated | Missing - No auth on metrics |
| **Information Disclosure** | Health check reveals oracle internal state | Medium | Medium | **MEDIUM** | Health endpoint on localhost only (`src/metrics/healthcheck_server.py:53`) | Implemented |
| **Denial of Service** | Metrics scraping overwhelms oracle | Low | Low | **LOW** | Prometheus pull model; oracle doesn't push | Implemented |
| **Elevation of Privilege** | Attacker exploits metrics endpoint for RCE | Low | Low | **LOW** | Read-only metrics exposition; no control interface | Implemented |

---

## Component: Docker Container Environment (`Dockerfile`)

| STRIDE Category | Threat | Severity | Likelihood | Risk | Mitigations | Status |
|-----------------|--------|----------|------------|------|-------------|--------|
| **Spoofing** | Malicious image published with same tag | High | Low | **HIGH** | Reproducible builds documented (`docs/reproducible-builds.md`); operator should verify | Partial - Requires operator action |
| **Tampering** | Container filesystem modified at runtime | Medium | Low | **MEDIUM** | No read-only root filesystem; user www-data has limited permissions | Partial |
| **Repudiation** | Container runtime denies executing specific operation | Low | Low | **LOW** | Docker logs capture container lifecycle | Implemented |
| **Information Disclosure** | Docker inspect reveals environment variables | Critical | Medium | **CRITICAL** | Secrets in environment visible to `docker inspect`; file-based secrets preferred | Partial - Documented risk |
| **Information Disclosure** | Container logs capture sensitive data | High | Medium | **HIGH** | Private vars excluded from logs; but operator must secure log storage | Partial - Operator responsibility |
| **Denial of Service** | Container consumes excessive host resources | Medium | High | **MEDIUM** | No CPU/memory limits in Dockerfile; operator should configure Docker limits | Missing |
| **Elevation of Privilege** | Container escape vulnerability | High | Low | **HIGH** | Non-root user (`www-data`); minimal base image; no privileged mode | Partial |
| **Elevation of Privilege** | Vulnerable system packages in base image | Medium | Medium | **MEDIUM** | Specific package versions pinned (`Dockerfile:7-13`); no automated patching | Partial - Manual updates |

---

## Component: Configuration Loading (`src/variables.py`, `src/utils/env.py`)

| STRIDE Category | Threat | Severity | Likelihood | Risk | Mitigations | Status |
|-----------------|--------|----------|------------|------|-------------|--------|
| **Spoofing** | Attacker substitutes configuration with malicious values | Critical | Low | **HIGH** | File system permissions only; no configuration signing | Missing |
| **Tampering** | Environment variables modified before oracle starts | Critical | Medium | **CRITICAL** | No integrity checks on configuration; operator responsibility | Missing |
| **Repudiation** | Operator denies using specific configuration | Medium | Low | **MEDIUM** | Configuration logged at startup (public vars only) | Partial |
| **Information Disclosure** | Configuration file contains secrets in plain text | Critical | High | **CRITICAL** | `.env` file may contain secrets; documented in README | Missing - No encryption |
| **Denial of Service** | Invalid configuration causes oracle to exit | Medium | High | **MEDIUM** | Validation on startup with clear error messages (`check_all_required_variables()`) | Implemented |
| **Elevation of Privilege** | Attacker sets `DAEMON=False` to run in manual mode with production key | High | Medium | **HIGH** | Manual mode requires interactive confirmation (`prompt()` in `src/utils/input.py`) | Implemented |

---

## High-Risk Threat Summary

### CRITICAL Risks (Immediate Attention Required)

1. **Private Key Storage** - No encryption at rest; plain text in environment/files
   - **Impact**: Complete oracle compromise, unauthorized report submission
   - **Components**: `src/variables.py:31-34`, `src/utils/env.py`
   - **Recommendation**: Hardware security module (HSM) or encrypted key store

2. **Missing TLS Enforcement** - No certificate validation or HTTPS enforcement
   - **Impact**: Man-in-the-middle attacks on all external communications
   - **Components**: All provider clients in `src/providers/`
   - **Recommendation**: Implement certificate pinning and enforce HTTPS

3. **Docker Environment Exposure** - Secrets visible via `docker inspect`
   - **Impact**: Complete credential exposure to anyone with Docker access
   - **Components**: `Dockerfile`, runtime environment
   - **Recommendation**: Docker secrets or external secret management

4. **IPFS Credential Management** - Multiple API tokens in plain text, no rotation
   - **Impact**: Unauthorized content uploads, service abuse
   - **Components**: `src/providers/ipfs/*.py`, `src/variables.py:15-27`
   - **Recommendation**: Secret rotation, credential vault integration

### HIGH Risks (Should Be Addressed)

5. **No Runtime Provider Validation** - Chain ID checked once at startup only
6. **No MEV Protection** - Transactions in public mempool vulnerable to front-running
7. **Insufficient Resource Limits** - No CPU/memory caps in container
8. **Dependency Vulnerabilities** - No automated security scanning evident
9. **Unauthenticated Metrics** - Prometheus endpoint exposes operational data
10. **No Memory Protection** - Secrets in process memory vulnerable to dumps
