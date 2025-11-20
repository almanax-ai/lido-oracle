# System Architecture

## Overview

The Lido Oracle is a Python-based daemon that monitors the state of the Lido decentralized staking protocol across Ethereum's Execution Layer (EL) and Consensus Layer (CL), collecting protocol data and submitting regular update reports to Lido smart contracts on the blockchain.

## System Type

**Blockchain Oracle System** - A critical infrastructure component that bridges off-chain data collection with on-chain state updates for the Lido liquid staking protocol.

## Major Components

### 1. Oracle Modules (Core Business Logic)

The system consists of three independent oracle modules that can run as separate instances:

#### a) Accounting Module
- **Purpose**: Handles protocol TVL (Total Value Locked) updates, node operator rewards calculation, validator status tracking, withdrawal request processing, and bunker mode management
- **Frame Duration**: ~24 hours / 225 epochs
- **Key Operations**:
  - Collects state data from EL and CL
  - Calculates validator balances and counts
  - Processes withdrawal requests
  - Determines bunker mode status
  - Submits reports in three phases: hash consensus, core report, and extra data

#### b) Ejector Module (Validators Exit Bus)
- **Purpose**: Initiates validator ejection requests to fund withdrawal requests based on a specific exit order algorithm
- **Frame Duration**: ~8 hours / 75 epochs
- **Key Operations**:
  - Calculates ETH required for withdrawals
  - Estimates incoming ETH to protocol
  - Determines next validators to exit
  - Builds and submits validator exit queue

#### c) CSM Module (Community Staking Module)
- **Purpose**: Collects and reports validator attestation rates for CSM node operators, publishes metadata to IPFS
- **Frame Duration**: ~28 days / 6300 epochs
- **Key Operations**:
  - Processes epochs and collects attestations
  - Calculates performance metrics
  - Creates Merkle trees for reward distribution
  - Uploads reports to IPFS
  - Submits root hash to CSFeeOracle contract

### 2. External Data Providers (Dependencies)

#### a) Execution Layer Client (Archive Node)
- **Technology**: Ethereum EL clients (Geth, Besu, Erigon, Reth, Nethermind)
- **Requirements**: Archive node with 2+ weeks of history
- **Access Method**: JSON-RPC over HTTP
- **URI Configuration**: `EXECUTION_CLIENT_URI` (supports multiple comma-separated URIs)
- **Data Retrieved**:
  - Smart contract state and events
  - Account balances
  - Transaction submission
  - Historical logs and state

#### b) Consensus Layer Client (Archive Node)
- **Technology**: Ethereum CL clients (Lighthouse, Prysm, Teku, Lodestar, Nimbus, Grandine)
- **Requirements**: Archive consensus node with historical state reconstruction
- **Access Method**: Beacon API over HTTP
- **URI Configuration**: `CONSENSUS_CLIENT_URI` (supports multiple URIs)
- **Data Retrieved**:
  - Validator states and balances
  - Block roots and attestations
  - Epoch and slot information
  - Consensus chain configuration

#### c) Keys API Service
- **Technology**: Separate microservice (lido-keys-api)
- **Purpose**: Aggregates and serves validator keys from multiple staking modules
- **Access Method**: REST API over HTTP
- **URI Configuration**: `KEYS_API_URI` (supports multiple URIs)
- **Data Retrieved**:
  - Used validator keys by module
  - Node operator information
  - Key metadata and status
- **Minimum Version**: Checked at startup (ALLOWED_KAPI_VERSION)

#### d) IPFS Providers (Multiple Providers)
- **Technology**: IPFS storage networks
- **Providers** (in priority order):
  1. **Storacha**: Controlled CAR file assembly, highest priority
  2. **Lido IPFS**: Internal Lido cluster with Bearer token auth
  3. **Pinata**: Commercial IPFS service with JWT authentication
  4. **Kubo**: Local IPFS node option
- **Purpose**: Store and retrieve CSM performance logs and reports
- **Access Method**: HTTP APIs with provider-specific authentication
- **Consensus Strategy**: Quorum-based CID selection with fallback priority

### 3. Blockchain Integration Layer

#### a) Smart Contracts (On-Chain)
Key contracts accessed by the oracle:

- **LidoLocator**: Central registry for all Lido contracts (`LIDO_LOCATOR_ADDRESS`)
- **AccountingOracle**: Receives accounting reports (contract version 4, consensus version 5)
- **ExitBusOracle**: Receives validator exit requests (contract version 2, consensus version 4)
- **CSFeeOracle**: Receives CSM performance reports (contract version 2, consensus version 3)
- **HashConsensus**: Manages oracle member consensus for each module
- **OracleDaemonConfig**: Configuration parameters for oracle behavior
- **OracleReportSanityChecker**: Validates report data before processing
- **StakingRouter**: Validator and module information
- **WithdrawalQueue**: Withdrawal request data
- **Lido**: Core staking contract state

#### b) Transaction Signing & Submission
- **Private Key Management**:
  - Supports `MEMBER_PRIV_KEY` environment variable (plaintext)
  - Supports `MEMBER_PRIV_KEY_FILE` file-based key storage (takes precedence)
  - No private key = "dry mode" (simulation only)
- **Account Derivation**: Uses eth_account library to derive signing account
- **Transaction Flow**:
  1. Build transaction with contract function call
  2. Static call validation (pre-check)
  3. Gas estimation with configurable addition (`TX_GAS_ADDITION`)
  4. EIP-1559 fee calculation (base fee + priority fee)
  5. Transaction signing with private key
  6. Raw transaction submission to EL
  7. Wait for receipt confirmation

### 4. Monitoring & Observability

#### a) Prometheus Metrics Server
- **Port**: 9000 (configurable via `PROMETHEUS_PORT`)
- **Metrics Exposed**:
  - Build and version information
  - Account balance tracking
  - Slot and block numbers
  - Function execution duration histograms
  - RPC request metrics (duration, payload size, batch size)
  - Transaction success/failure counts
  - Module-specific metrics (bunker status, validators to eject, frame ranges)
  - Provider health metrics

#### b) Health Check Server
- **Port**: 9010 (configurable via `HEALTHCHECK_SERVER_PORT`)
- **Purpose**: Docker container health monitoring
- **Endpoint**: `/healthcheck`

#### c) Structured Logging
- **Format**: JSON structured logs
- **Library**: Python logging with custom JsonFormatter
- **Levels**: INFO, WARNING, ERROR, DEBUG
- **Sensitive Data Handling**: Private environment variables excluded from logs

#### d) Optional Alerting
- **OpsGenie Integration**: Optional alert delivery via `OPSGENIE_API_KEY` and `OPSGENIE_API_URL`

### 5. Consensus & Coordination

#### a) Hash Consensus Mechanism
- **Contract**: HashConsensus smart contract per module
- **Members**: Multiple oracle operators form consensus committee
- **Process**:
  1. Each oracle independently calculates report hash
  2. Submits hash to HashConsensus contract
  3. Quorum reached when threshold met (e.g., >50% of members)
  4. Designated member submits full report data
  5. Extra data submitted in subsequent transactions

#### b) Member Roles
- **Report Member**: Can submit report hashes
- **Submit Member**: Can submit full report data
- **Fast Lane Member**: Priority submission window

#### c) Report Ordering
- **Delay Strategy**: `SUBMIT_DATA_DELAY_IN_SLOTS` (default 6 slots) between oracle submissions
- **Purpose**: Prevents transaction collisions and reverts

## Technology Stack

### Core Technologies
- **Language**: Python 3.12
- **Framework**: web3.py v7.8.0+ for Ethereum interaction
- **Async**: Synchronous architecture with sleep-based polling
- **Dependency Management**: Poetry
- **Container**: Docker with Python 3.12.4-slim base image

### Key Libraries
- **web3.py**: Ethereum client library
- **web3-multi-provider**: Multi-provider fallback with metrics
- **prometheus-client**: Metrics exposure
- **eth-account**: Account and transaction signing
- **timeout-decorator**: Execution timeouts
- **json-stream**: Efficient JSON parsing
- **multiformats**: IPFS CID handling
- **dag-cbor**: IPFS DAG-CBOR encoding
- **oz-merkle-tree**: Merkle tree construction (OpenZeppelin)

### Development Libraries
- **pytest**: Testing framework
- **black/isort/ruff**: Code formatting and linting
- **mypy**: Static type checking
- **pylint**: Code quality
- **hypothesis**: Property-based testing

## Deployment Model

### Container Deployment
- **Image**: `lidofinance/oracle:{tag}` on Docker Hub
- **Base Image**: python:3.12.4-slim
- **User**: www-data (non-root)
- **Volumes**: Optional cache directory for CSM module
- **Exposed Ports**: 9000 (metrics), 9010 (healthcheck)
- **Health Check**: Periodic curl to healthcheck endpoint

### Execution Modes
1. **Daemon Mode** (default): Continuous operation with sleep cycles
   - `DAEMON=True`
   - `CYCLE_SLEEP_IN_SECONDS=12` between iterations
   - `MAX_CYCLE_LIFETIME_IN_SECONDS=3000` per cycle timeout

2. **Manual Mode**: Single execution with user confirmation
   - `DAEMON=False`
   - Interactive transaction approval
   - All sleeps disabled
   - Bunker mode restrictions bypassed

3. **Dry Mode**: No transaction submission
   - No `MEMBER_PRIV_KEY` configured
   - All operations simulated
   - Used for testing and validation

4. **Check Mode**: Environment validation
   - Verifies provider connectivity
   - Checks chain ID consistency
   - Validates Keys API version compatibility

### Resource Requirements
Per Oracle Module:
- **vCPUs**: 1
- **Memory**: 8 GB

Keys API Service:
- **vCPU**: 2
- **Memory**: 8 GB

## Component Interactions

### Data Flow Pattern (Simplified)
1. **Wake Cycle**: Oracle wakes every 12 seconds (configurable)
2. **State Check**: Fetches latest finalized slot from CL
3. **Frame Check**: Determines if new reporting frame has begun
4. **Data Collection**:
   - Queries CL for validator states and balances
   - Queries EL for contract state and historical events
   - Queries Keys API for validator keys
5. **Report Building**: Calculates metrics and constructs report
6. **Hash Submission**: Submits report hash to HashConsensus contract
7. **Quorum Wait**: Monitors consensus contract for quorum
8. **Data Submission**: Submits full report to oracle contract (if designated)
9. **Extra Data**: Submits multi-transactional extra data (accounting module only)
10. **Sleep**: Waits for next cycle or frame

### Failure Handling
- **Provider Fallback**: Automatic failover across multiple provider URIs
- **Retry Logic**: Configurable retry counts and backoff delays per provider type
- **Timeout Handling**: Per-request timeouts with exception handling
- **Error Logging**: Structured error messages with context
- **Metrics Tracking**: Failed requests tracked in Prometheus

## Security Features

### Implemented Controls
1. **Chain ID Validation**: Ensures all providers (EL, CL, Keys API) use same chain
2. **Contract Version Checks**: Validates compatible contract and consensus versions
3. **Transaction Pre-validation**: Static call before actual submission
4. **Gas Estimation**: Prevents out-of-gas failures
5. **Nonce Management**: Fetches current nonce before transaction
6. **Private Key File Support**: Reduces exposure in environment variables
7. **Non-root Container**: Runs as www-data user
8. **Dependency Pinning**: Specific versions in poetry.lock
9. **Minimal Base Image**: Debian slim image with essential packages only
10. **IPFS CID Validation**: Optional validation of content identifiers

### Configuration Security
- **Sensitive Variables**: Segregated in `PRIVATE_ENV_VARS`
- **Public Variables**: Safe for logging in `PUBLIC_ENV_VARS`
- **JWT Validation**: Pinata JWT tokens validated on initialization
- **Bearer Token Auth**: Lido IPFS and Pinata use Bearer token authentication
- **Version Checking**: Keys API version compatibility enforced

## Network Architecture

### Inbound Connections
- Prometheus scraper → Port 9000 (metrics)
- Docker health checker → Port 9010 (health)

### Outbound Connections
- Oracle → Execution Layer node (HTTP/HTTPS)
- Oracle → Consensus Layer node (HTTP/HTTPS)
- Oracle → Keys API service (HTTP/HTTPS)
- Oracle → IPFS providers (HTTPS)
- Oracle → Blockchain (transaction broadcast via EL node)
- Optional: Oracle → OpsGenie API (HTTPS for alerts)

## Operational Modes

### Production Mode
- Private key configured
- Daemon mode enabled
- Bunker mode restrictions enforced (unless overridden)
- Transaction fees dynamically calculated
- Multi-provider fallback active

### Development Mode
- Extended development dependencies
- Git and debugging tools included
- Root access in container
- Volume mounts for source code

### Check Mode
- No private key required
- Validates environment configuration
- Tests provider connectivity
- Checks version compatibility
- Exit code indicates readiness

# Data Flow Diagrams

## High-Level System Data Flow

```mermaid
graph TB
    subgraph "Oracle Operator Environment"
        Oracle[Lido Oracle Daemon<br/>Python Container]
        PrivKey[Private Key<br/>File/Env Var]
        Cache[Local Cache<br/>CSM State]
    end

    subgraph "Ethereum Infrastructure"
        EL[Execution Layer<br/>Archive Node<br/>Geth/Besu/Erigon]
        CL[Consensus Layer<br/>Archive Node<br/>Lighthouse/Prysm/Teku]
        Blockchain[Ethereum Mainnet<br/>Smart Contracts]
    end

    subgraph "Lido Infrastructure"
        KeysAPI[Keys API Service<br/>Validator Keys DB]
        LidoIPFS[Lido IPFS Cluster]
    end

    subgraph "External Services"
        Pinata[Pinata IPFS<br/>Commercial Service]
        Storacha[Storacha IPFS<br/>Storage Service]
        OpsGenie[OpsGenie<br/>Alerting Service]
        Prometheus[Prometheus<br/>Metrics Collector]
    end

    %% Oracle reads private key
    PrivKey -->|Load at startup| Oracle
    Cache <-->|Read/Write State| Oracle

    %% Oracle queries data sources
    Oracle -->|JSON-RPC Queries<br/>HTTP/HTTPS| EL
    Oracle -->|Beacon API Queries<br/>HTTP/HTTPS| CL
    Oracle -->|REST API Queries<br/>HTTP/HTTPS| KeysAPI

    %% EL/CL interact with blockchain
    EL <-->|P2P Network| Blockchain
    CL <-->|P2P Network| Blockchain

    %% Oracle submits transactions
    Oracle -->|Signed Transactions<br/>via JSON-RPC| EL
    EL -->|Broadcast TX| Blockchain

    %% IPFS interactions (CSM module)
    Oracle -->|Upload/Fetch Reports<br/>HTTPS + Auth| Storacha
    Oracle -->|Upload/Fetch Reports<br/>HTTPS + Bearer Token| LidoIPFS
    Oracle -->|Upload/Fetch Reports<br/>HTTPS + JWT| Pinata

    %% Monitoring
    Oracle -->|Alerts<br/>HTTPS + API Key| OpsGenie
    Prometheus -->|Scrape Metrics<br/>HTTP| Oracle

    %% Smart contracts
    Blockchain -->|Read State| EL

    style Oracle fill:#4A90E2,stroke:#2E5C8A,stroke-width:3px,color:#fff
    style PrivKey fill:#E74C3C,stroke:#C0392B,stroke-width:2px,color:#fff
    style Blockchain fill:#F39C12,stroke:#D68910,stroke-width:2px,color:#fff
```

## Accounting Module Data Flow

```mermaid
graph TB
    subgraph "Data Collection Phase"
        Oracle[Accounting Oracle]

        Oracle -->|1. Get finalized slot| CL[Consensus Layer]
        Oracle -->|2. Get validator states| CL
        Oracle -->|3. Get validator balances| CL
        Oracle -->|4. Get validator keys| KeysAPI[Keys API]
        Oracle -->|5. Get contract state| EL[Execution Layer]
        Oracle -->|6. Get withdrawal queue| EL
        Oracle -->|7. Get rewards vault| EL
        Oracle -->|8. Get historical events| EL
    end

    subgraph "Consensus Phase"
        Oracle -->|9. Calculate report hash| HashCalc[Local Computation]
        HashCalc -->|10. Submit hash| HashConsensus[HashConsensus Contract]
        HashConsensus -->|11. Check quorum| Oracle
    end

    subgraph "Report Submission Phase"
        Oracle -->|12. Build full report| ReportBuilder[Report Builder]
        ReportBuilder -->|13. Submit report data| AccountingOracle[AccountingOracle Contract]
        AccountingOracle -->|14. Trigger state updates| Lido[Lido Core Contracts]
        Lido -->|15. Process rebases| Blockchain[Blockchain State]
    end

    subgraph "Extra Data Phase"
        Oracle -->|16. Build extra data batches| ExtraDataBuilder[Extra Data Service]
        ExtraDataBuilder -->|17. Submit batches| AccountingOracle
        AccountingOracle -->|18. Update operator data| StakingRouter[Staking Router]
    end

    style Oracle fill:#4A90E2,stroke:#2E5C8A,stroke-width:3px,color:#fff
    style AccountingOracle fill:#2ECC71,stroke:#27AE60,stroke-width:2px,color:#fff
    style HashConsensus fill:#9B59B6,stroke:#8E44AD,stroke-width:2px,color:#fff
```

## Ejector Module Data Flow

```mermaid
graph TB
    subgraph "Data Collection"
        Ejector[Ejector Oracle]

        Ejector -->|1. Get finalized slot| CL[Consensus Layer]
        Ejector -->|2. Get Lido validators| CL
        Ejector -->|3. Get withdrawal requests| EL[Execution Layer]
        Ejector -->|4. Get rewards prediction| EL
        Ejector -->|5. Get validator keys| KeysAPI[Keys API]
    end

    subgraph "Exit Queue Calculation"
        Ejector -->|6. Calculate ETH needed| ExitCalc[Exit Calculator]
        ExitCalc -->|7. Estimate rewards| PredictionService[Rewards Prediction]
        PredictionService -->|8. Build exit queue| ExitQueue[Exit Order Iterator]
        ExitQueue -->|9. Select validators| ValidatorList[Validators to Exit]
    end

    subgraph "Consensus & Submission"
        ValidatorList -->|10. Encode data| DataEncoder[Data Encoder]
        DataEncoder -->|11. Calculate hash| HashCalc[Hash Calculator]
        HashCalc -->|12. Submit hash| HashConsensus[HashConsensus Contract]
        HashConsensus -->|13. Wait for quorum| Ejector
        Ejector -->|14. Submit exit requests| ExitBusOracle[ExitBusOracle Contract]
        ExitBusOracle -->|15. Process exits| StakingRouter[Staking Router]
    end

    style Ejector fill:#E67E22,stroke:#D35400,stroke-width:3px,color:#fff
    style ExitBusOracle fill:#2ECC71,stroke:#27AE60,stroke-width:2px,color:#fff
```

## CSM Module Data Flow

```mermaid
graph TB
    subgraph "Data Collection Phase"
        CSM[CSM Oracle]

        CSM -->|1. Get finalized epoch| CL[Consensus Layer]
        CSM -->|2. Load cached state| Cache[Local Cache File]
        CSM -->|3. Get attestations| CL
        CSM -->|4. Get sync committees| CL
        CSM -->|5. Get proposer duties| CL
        CSM -->|6. Get CSM validators| KeysAPI[Keys API]
        CSM -->|7. Get module info| EL[Execution Layer]
    end

    subgraph "Performance Calculation"
        CSM -->|8. Process epochs| Processor[Checkpoint Processor]
        Processor -->|9. Calculate performance| Distribution[Distribution Calculator]
        Distribution -->|10. Validate strikes| StrikesValidator[Strikes Validator]
        StrikesValidator -->|11. Build rewards tree| RewardsTree[Merkle Rewards Tree]
        StrikesValidator -->|12. Build strikes tree| StrikesTree[Merkle Strikes Tree]
    end

    subgraph "IPFS Upload Phase"
        RewardsTree -->|13. Serialize report| JSONBuilder[JSON Builder]
        StrikesTree -->|14. Serialize logs| JSONBuilder
        JSONBuilder -->|15. Upload to Storacha| Storacha[Storacha IPFS]
        JSONBuilder -->|16. Upload to Lido IPFS| LidoIPFS[Lido IPFS]
        JSONBuilder -->|17. Upload to Pinata| Pinata[Pinata IPFS]
        Storacha -->|18. Return CID| CIDCollector[CID Collector]
        LidoIPFS -->|19. Return CID| CIDCollector
        Pinata -->|20. Return CID| CIDCollector
        CIDCollector -->|21. Consensus on CID| CSM
    end

    subgraph "Report Submission"
        CSM -->|22. Build report hash| HashCalc[Hash Calculator]
        HashCalc -->|23. Submit hash| HashConsensus[HashConsensus Contract]
        HashConsensus -->|24. Wait for quorum| CSM
        CSM -->|25. Submit report| CSFeeOracle[CSFeeOracle Contract]
        CSFeeOracle -->|26. Update CSM state| CSModule[CS Module Contract]
    end

    subgraph "State Persistence"
        CSM -->|27. Save state| Cache
    end

    style CSM fill:#9B59B6,stroke:#8E44AD,stroke-width:3px,color:#fff
    style CSFeeOracle fill:#2ECC71,stroke:#27AE60,stroke-width:2px,color:#fff
    style Storacha fill:#E74C3C,stroke:#C0392B,stroke-width:2px,color:#fff
```

## Transaction Signing Flow

```mermaid
graph TB
    Module[Oracle Module]

    Module -->|1. Build transaction| TxBuilder[Transaction Builder]
    TxBuilder -->|2. Static call validation| EL[Execution Layer]

    EL -->|3a. Success| GasEstimator[Gas Estimator]
    EL -->|3b. Revert| ErrorHandler[Error Handler]
    ErrorHandler -->|Log error & abort| Module

    GasEstimator -->|4. Estimate gas| EL
    EL -->|5. Return gas estimate| FeeCalculator[Fee Calculator]

    FeeCalculator -->|6. Get base fee| EL
    FeeCalculator -->|7. Calculate priority fee| FeeCalculator
    FeeCalculator -->|8. Build tx params| ParamBuilder[Param Builder]

    ParamBuilder -->|9. Get nonce| EL
    ParamBuilder -->|10. Assemble full tx| Signer[Transaction Signer]

    Signer -->|11. Load private key| PrivKey[Private Key Store]
    Signer -->|12. Sign transaction| SignedTx[Signed Transaction]

    SignedTx -->|13. Send raw tx| EL
    EL -->|14. Broadcast to network| Blockchain[Ethereum Network]

    Module -->|15. Wait for receipt| EL
    EL -->|16. Return receipt| ReceiptHandler[Receipt Handler]
    ReceiptHandler -->|17. Update metrics| Prometheus[Metrics Store]

    style Signer fill:#E74C3C,stroke:#C0392B,stroke-width:3px,color:#fff
    style PrivKey fill:#C0392B,stroke:#A93226,stroke-width:3px,color:#fff
    style Blockchain fill:#F39C12,stroke:#D68910,stroke-width:2px,color:#fff
```

## Authentication & Authorization Flow

```mermaid
graph TB
    subgraph "Oracle Startup"
        Start[Oracle Start] -->|Load config| EnvLoader[Environment Loader]
        EnvLoader -->|Check MEMBER_PRIV_KEY| KeyCheck{Private Key?}
        KeyCheck -->|No| DryMode[Dry Mode<br/>Simulation Only]
        KeyCheck -->|Yes| AccountDerive[Derive Account<br/>from Private Key]
    end

    subgraph "Provider Authentication"
        AccountDerive -->|Initialize| ProviderInit[Initialize Providers]
        ProviderInit -->|Load JWT| PinataAuth[Pinata JWT Auth]
        ProviderInit -->|Load Bearer Token| LidoIPFSAuth[Lido IPFS Bearer Auth]
        ProviderInit -->|Load Auth Secret| StorachaAuth[Storacha Auth Headers]
        ProviderInit -->|No auth needed| LocalProviders[EL/CL/Keys API]
    end

    subgraph "Contract Verification"
        AccountDerive -->|Query contract| MemberCheck[Check Oracle Member Status]
        MemberCheck -->|getMembers call| HashConsensus[HashConsensus Contract]
        HashConsensus -->|Return member list| RoleVerify[Verify Roles]
        RoleVerify -->|is_report_member| ReportRole[Can Submit Hash]
        RoleVerify -->|is_submit_member| SubmitRole[Can Submit Data]
        RoleVerify -->|is_fast_lane| FastLaneRole[Priority Window]
    end

    subgraph "Transaction Authorization"
        ReportRole -->|Build tx| TxBuilder[Transaction Builder]
        TxBuilder -->|Set from address| FromAddress[from: oracle.address]
        FromAddress -->|Sign with key| TxSigner[Transaction Signer]
        TxSigner -->|Submit| Blockchain[Ethereum Network]
        Blockchain -->|Validate signature| ContractAuth[Contract Auth Check]
        ContractAuth -->|Check member role| ExecuteTx[Execute Transaction]
    end

    style KeyCheck fill:#E67E22,stroke:#D35400,stroke-width:2px,color:#fff
    style DryMode fill:#95A5A6,stroke:#7F8C8D,stroke-width:2px,color:#fff
    style AccountDerive fill:#4A90E2,stroke:#2E5C8A,stroke-width:2px,color:#fff
    style ExecuteTx fill:#2ECC71,stroke:#27AE60,stroke-width:2px,color:#fff
```

## Multi-Provider Fallback Flow

```mermaid
graph TB
    Request[Oracle Request] -->|1. Try primary provider| Primary[Primary Provider URI]

    Primary -->|2a. Success| Response[Return Response]
    Primary -->|2b. Timeout/Error| Retry1{Retry Count<br/>< Max?}

    Retry1 -->|Yes| BackoffWait1[Backoff Wait]
    BackoffWait1 -->|Retry| Primary
    Retry1 -->|No| Fallback1[Try Secondary Provider]

    Fallback1 -->|3a. Success| Response
    Fallback1 -->|3b. Timeout/Error| Retry2{Retry Count<br/>< Max?}

    Retry2 -->|Yes| BackoffWait2[Backoff Wait]
    BackoffWait2 -->|Retry| Fallback1
    Retry2 -->|No| Fallback2[Try Tertiary Provider]

    Fallback2 -->|4a. Success| Response
    Fallback2 -->|4b. Timeout/Error| FinalRetry{All Providers<br/>Exhausted?}

    FinalRetry -->|Yes| ErrorLog[Log Error & Raise Exception]
    FinalRetry -->|No| NextProvider[Try Next Provider]
    NextProvider --> Fallback2

    Response -->|5. Update metrics| Metrics[Prometheus Metrics]
    ErrorLog -->|6. Update failure metrics| Metrics

    style Primary fill:#2ECC71,stroke:#27AE60,stroke-width:2px,color:#fff
    style Fallback1 fill:#F39C12,stroke:#D68910,stroke-width:2px,color:#fff
    style Fallback2 fill:#E67E22,stroke:#D35400,stroke-width:2px,color:#fff
    style ErrorLog fill:#E74C3C,stroke:#C0392B,stroke-width:2px,color:#fff
```

## IPFS CID Consensus Flow (CSM Module)

```mermaid
graph TB
    CSM[CSM Module] -->|1. Prepare report data| ReportData[Report JSON Data]

    ReportData -->|2. Upload to provider 1| Storacha[Storacha]
    ReportData -->|3. Upload to provider 2| LidoIPFS[Lido IPFS]
    ReportData -->|4. Upload to provider 3| Pinata[Pinata]

    Storacha -->|5a. Return CID 1| CIDCollector[CID Collector]
    LidoIPFS -->|5b. Return CID 2| CIDCollector
    Pinata -->|5c. Return CID 3| CIDCollector

    CIDCollector -->|6. Compare CIDs| Quorum{CID Consensus?}

    Quorum -->|Majority agree| ConsensusReached[Use Consensus CID]
    Quorum -->|No consensus| FallbackLogic[Use Storacha CID<br/>Priority Fallback]

    ConsensusReached -->|7. Validate CID format| Validator[CID Validator]
    FallbackLogic -->|7. Validate CID format| Validator

    Validator -->|8a. Valid| FinalCID[Final CID for Report]
    Validator -->|8b. Invalid| ErrorHandler[Error & Retry]

    FinalCID -->|9. Include in report hash| HashSubmission[Submit to HashConsensus]

    style Quorum fill:#E67E22,stroke:#D35400,stroke-width:3px,color:#fff
    style ConsensusReached fill:#2ECC71,stroke:#27AE60,stroke-width:2px,color:#fff
    style FallbackLogic fill:#F39C12,stroke:#D68910,stroke-width:2px,color:#fff
```

## Monitoring & Metrics Flow

```mermaid
graph LR
    subgraph "Oracle Container"
        Module[Oracle Module] -->|Function calls| DurationMeter[Duration Meter Decorator]
        Module -->|RPC requests| RPCMetrics[RPC Metrics Middleware]
        Module -->|Transaction results| TxCounter[Transaction Counter]
        Module -->|State updates| BusinessMetrics[Business Metrics]

        DurationMeter -->|Record duration| MetricsStore[Metrics Store]
        RPCMetrics -->|Record request stats| MetricsStore
        TxCounter -->|Record tx status| MetricsStore
        BusinessMetrics -->|Record oracle state| MetricsStore

        MetricsStore -->|Expose on :9000| MetricsEndpoint["/metrics Endpoint"]
    end

    Prometheus[Prometheus Server] -->|Scrape periodically| MetricsEndpoint
    Prometheus -->|Store time series| PrometheusDB[(Prometheus DB)]

    PrometheusDB -->|Query| Alerting[Alertmanager]
    PrometheusDB -->|Visualize| Grafana[Grafana Dashboard]

    Alerting -->|Fire alerts| AlertChannels[Notification Channels]

    Module -->|Health status| HealthEndpoint["/healthcheck :9010"]
    Docker[Docker Engine] -->|Periodic health check| HealthEndpoint

    style MetricsStore fill:#4A90E2,stroke:#2E5C8A,stroke-width:2px,color:#fff
    style Prometheus fill:#E74C3C,stroke:#C0392B,stroke-width:2px,color:#fff
```


# Data Flow Tables

## Overview

This section documents all major data flows in the Lido Oracle system, categorized by functional area. Each flow is assigned a unique ID and includes source, destination, data type, protocol, authentication method, encryption status, and sensitivity level.

---

## DF-1: Authentication & Key Management Flows

| Flow ID | Source | Destination | Data Type | Protocol | Auth Method | Encryption | Sensitivity | Notes |
|---------|--------|-------------|-----------|----------|-------------|------------|-------------|-------|
| DF-1.1 | Environment/File | Oracle Container | Private Key (ECDSA) | Filesystem/Env | None | None | 🔴 Critical | Private key loaded at startup via MEMBER_PRIV_KEY or MEMBER_PRIV_KEY_FILE |
| DF-1.2 | Oracle Container | eth_account Library | Private Key | In-Memory | In-Process | None | 🔴 Critical | Key used for account derivation and transaction signing |
| DF-1.3 | Oracle Container | HashConsensus Contract | Oracle Address | JSON-RPC | None | Optional HTTPS | 🟡 Medium | Membership verification via getMembers() call |
| DF-1.4 | HashConsensus Contract | Oracle Container | Member List & Roles | JSON-RPC | None | Optional HTTPS | 🟡 Medium | Returns member addresses and last report slots |
| DF-1.5 | Oracle Container | Signed Transaction | ECDSA Signature | In-Memory | Private Key | N/A | 🔴 Critical | Transaction signing with private key |

---

## DF-2: Execution Layer Data Collection Flows

| Flow ID | Source | Destination | Data Type | Protocol | Auth Method | Encryption | Sensitivity | Notes |
|---------|--------|-------------|-----------|----------|-------------|------------|-------------|-------|
| DF-2.1 | Oracle Container | EL Node | JSON-RPC Queries | HTTP/HTTPS | None | Optional HTTPS | 🟢 Low | Standard queries: eth_blockNumber, eth_getBlockByNumber |
| DF-2.2 | EL Node | Oracle Container | Block Data & Headers | JSON-RPC | None | Optional HTTPS | 🟢 Low | Block information for reference slots |
| DF-2.3 | Oracle Container | EL Node | Contract State Queries | HTTP/HTTPS | None | Optional HTTPS | 🟡 Medium | Queries to Lido contracts: getLocator, getState |
| DF-2.4 | EL Node | Oracle Container | Contract State | JSON-RPC | None | Optional HTTPS | 🟡 Medium | Smart contract read results |
| DF-2.5 | Oracle Container | EL Node | Historical Event Queries | HTTP/HTTPS | None | Optional HTTPS | 🟡 Medium | eth_getLogs for past events (EVENTS_SEARCH_STEP batches) |
| DF-2.6 | EL Node | Oracle Container | Event Logs | JSON-RPC | None | Optional HTTPS | 🟡 Medium | Validator exits, deposits, withdrawals |
| DF-2.7 | Oracle Container | EL Node | Account Balance Query | HTTP/HTTPS | None | Optional HTTPS | 🟡 Medium | eth_getBalance for oracle account |
| DF-2.8 | EL Node | Oracle Container | Account Balance | JSON-RPC | None | Optional HTTPS | 🟡 Medium | Oracle ETH balance for gas fees |
| DF-2.9 | Oracle Container | EL Node | Gas Price Queries | HTTP/HTTPS | None | Optional HTTPS | 🟢 Low | eth_feeHistory, eth_gasPrice |
| DF-2.10 | EL Node | Oracle Container | Gas Estimates | JSON-RPC | None | Optional HTTPS | 🟢 Low | Priority fee percentiles, base fees |
| DF-2.11 | Oracle Container | EL Node | Transaction Nonce Query | HTTP/HTTPS | None | Optional HTTPS | 🟢 Low | eth_getTransactionCount |
| DF-2.12 | EL Node | Oracle Container | Current Nonce | JSON-RPC | None | Optional HTTPS | 🟢 Low | Next available nonce for transaction |

---

## DF-3: Consensus Layer Data Collection Flows

| Flow ID | Source | Destination | Data Type | Protocol | Auth Method | Encryption | Sensitivity | Notes |
|---------|--------|-------------|-----------|----------|-------------|------------|-------------|-------|
| DF-3.1 | Oracle Container | CL Node | Beacon API Queries | HTTP/HTTPS | None | Optional HTTPS | 🟢 Low | API endpoint: /eth/v1/beacon/genesis |
| DF-3.2 | CL Node | Oracle Container | Genesis Config | Beacon API | None | Optional HTTPS | 🟢 Low | Genesis time, deposit contract address |
| DF-3.3 | Oracle Container | CL Node | Block Root Queries | HTTP/HTTPS | None | Optional HTTPS | 🟢 Low | /eth/v1/beacon/blocks/{slot}/root |
| DF-3.4 | CL Node | Oracle Container | Block Roots | Beacon API | None | Optional HTTPS | 🟢 Low | Root hashes for finalized/head slots |
| DF-3.5 | Oracle Container | CL Node | Validator Queries | HTTP/HTTPS | None | Optional HTTPS | 🟡 Medium | /eth/v1/beacon/states/{state}/validators |
| DF-3.6 | CL Node | Oracle Container | Validator States | Beacon API | None | Optional HTTPS | 🟡 Medium | Validator pubkeys, balances, status, indices |
| DF-3.7 | Oracle Container | CL Node | Attestation Queries | HTTP/HTTPS | None | Optional HTTPS | 🟡 Medium | /eth/v1/beacon/states/{state}/committees |
| DF-3.8 | CL Node | Oracle Container | Attestation Data | Beacon API | None | Optional HTTPS | 🟡 Medium | Committee assignments, attestation duties |
| DF-3.9 | Oracle Container | CL Node | Block Details Queries | HTTP/HTTPS | None | Optional HTTPS | 🟢 Low | /eth/v2/beacon/blocks/{slot} |
| DF-3.10 | CL Node | Oracle Container | Block Details | Beacon API | None | Optional HTTPS | 🟡 Medium | Attestations, deposits, voluntary exits |
| DF-3.11 | Oracle Container | CL Node | State Queries | HTTP/HTTPS | None | Optional HTTPS | 🟡 Medium | /eth/v2/debug/beacon/states/{state} (archive) |
| DF-3.12 | CL Node | Oracle Container | Full Beacon State | Beacon API | None | Optional HTTPS | 🔴 High | Complete state snapshot (large payload) |
| DF-3.13 | Oracle Container | CL Node | Sync Committee Queries | HTTP/HTTPS | None | Optional HTTPS | 🟡 Medium | /eth/v1/beacon/states/{state}/sync_committees |
| DF-3.14 | CL Node | Oracle Container | Sync Committee Data | Beacon API | None | Optional HTTPS | 🟡 Medium | Sync committee members and aggregates |

---

## DF-4: Keys API Data Collection Flows

| Flow ID | Source | Destination | Data Type | Protocol | Auth Method | Encryption | Sensitivity | Notes |
|---------|--------|-------------|-----------|----------|-------------|------------|-------------|-------|
| DF-4.1 | Oracle Container | Keys API | Version Check Query | HTTP/HTTPS | None | Optional HTTPS | 🟢 Low | GET /v1/status |
| DF-4.2 | Keys API | Oracle Container | Version & Status | REST API | None | Optional HTTPS | 🟢 Low | appVersion, chainId, elBlockSnapshot |
| DF-4.3 | Oracle Container | Keys API | All Used Keys Query | HTTP/HTTPS | None | Optional HTTPS | 🟡 Medium | GET /v1/keys?used=true |
| DF-4.4 | Keys API | Oracle Container | Validator Keys List | REST API | None | Optional HTTPS | 🔴 High | All used validator public keys across modules |
| DF-4.5 | Oracle Container | Keys API | Module Keys Query | HTTP/HTTPS | None | Optional HTTPS | 🟡 Medium | GET /v1/modules/{address}/operators/keys?used=true |
| DF-4.6 | Keys API | Oracle Container | Module-Specific Keys | REST API | None | Optional HTTPS | 🔴 High | Keys filtered by staking module address |
| DF-4.7 | Keys API | Oracle Container | Metadata & Block Number | REST API | None | Optional HTTPS | 🟡 Medium | elBlockSnapshot.blockNumber for freshness check |

---

## DF-5: IPFS Provider Flows (CSM Module)

| Flow ID | Source | Destination | Data Type | Protocol | Auth Method | Encryption | Sensitivity | Notes |
|---------|--------|-------------|-----------|----------|-------------|------------|-------------|-------|
| DF-5.1 | Oracle Container | Storacha | Performance Report JSON | HTTPS | X-Auth-Secret + Authorization | TLS | 🟡 Medium | CAR file upload to Storacha bridge |
| DF-5.2 | Storacha | Oracle Container | Content ID (CID) | HTTPS | X-Auth-Secret + Authorization | TLS | 🟢 Low | IPFS CID for uploaded content |
| DF-5.3 | Oracle Container | Lido IPFS | Performance Report JSON | HTTPS | Bearer Token | TLS | 🟡 Medium | Upload with replication-min/max=3 |
| DF-5.4 | Lido IPFS | Oracle Container | Content ID (CID) | HTTPS | Bearer Token | TLS | 🟢 Low | IPFS CID from Lido cluster |
| DF-5.5 | Oracle Container | Pinata | Performance Report JSON | HTTPS | JWT Bearer | TLS | 🟡 Medium | pinFileToIPFS endpoint |
| DF-5.6 | Pinata | Oracle Container | Content ID (CID) | HTTPS | JWT Bearer | TLS | 🟢 Low | IpfsHash from Pinata response |
| DF-5.7 | Oracle Container | Kubo (Local) | Performance Report JSON | HTTP | None | None | 🟡 Medium | RPC to local IPFS node (if configured) |
| DF-5.8 | Kubo | Oracle Container | Content ID (CID) | HTTP | None | None | 🟢 Low | CID from Kubo add response |
| DF-5.9 | Oracle Container | IPFS Gateway | CID Fetch Request | HTTPS | Varies | TLS | 🟢 Low | Retrieve previously uploaded content |
| DF-5.10 | IPFS Gateway | Oracle Container | Report Content | HTTPS | Varies | TLS | 🟡 Medium | Retrieved report for verification |

---

## DF-6: Transaction Submission Flows

| Flow ID | Source | Destination | Data Type | Protocol | Auth Method | Encryption | Sensitivity | Notes |
|---------|--------|-------------|-----------|----------|-------------|------------|-------------|-------|
| DF-6.1 | Oracle Container | Oracle Contract | Static Call (Pre-check) | JSON-RPC | None | Optional HTTPS | 🟡 Medium | eth_call to validate transaction |
| DF-6.2 | Oracle Contract | Oracle Container | Static Call Result | JSON-RPC | None | Optional HTTPS | 🟡 Medium | Success/revert response |
| DF-6.3 | Oracle Container | EL Node | Gas Estimation Request | HTTP/HTTPS | None | Optional HTTPS | 🟢 Low | eth_estimateGas |
| DF-6.4 | EL Node | Oracle Container | Gas Estimate | JSON-RPC | None | Optional HTTPS | 🟢 Low | Estimated gas units |
| DF-6.5 | Oracle Container | Transaction Builder | Report Hash/Data | In-Memory | In-Process | N/A | 🔴 High | Report payload for transaction |
| DF-6.6 | Transaction Builder | Transaction Signer | Unsigned Transaction | In-Memory | In-Process | N/A | 🔴 High | Complete tx with nonce, gas, fees |
| DF-6.7 | Transaction Signer | Private Key | Signing Request | In-Memory | In-Process | N/A | 🔴 Critical | Request to sign transaction hash |
| DF-6.8 | Private Key | Transaction Signer | ECDSA Signature | In-Memory | In-Process | N/A | 🔴 Critical | Signed transaction bytes |
| DF-6.9 | Oracle Container | EL Node | Signed Raw Transaction | HTTP/HTTPS | ECDSA Signature | Optional HTTPS | 🔴 High | eth_sendRawTransaction |
| DF-6.10 | EL Node | Ethereum Network | Transaction Broadcast | P2P | Blockchain | Encrypted (P2P) | 🔴 High | Transaction propagated to mempool |
| DF-6.11 | Oracle Container | EL Node | Receipt Query | HTTP/HTTPS | None | Optional HTTPS | 🟢 Low | eth_getTransactionReceipt (polling) |
| DF-6.12 | EL Node | Oracle Container | Transaction Receipt | JSON-RPC | None | Optional HTTPS | 🟡 Medium | Success status, gas used, block number |

---

## DF-7: Accounting Module Specific Flows

| Flow ID | Source | Destination | Data Type | Protocol | Auth Method | Encryption | Sensitivity | Notes |
|---------|--------|-------------|-----------|----------|-------------|------------|-------------|-------|
| DF-7.1 | Oracle Container | EL Node | Withdrawal Queue Query | HTTP/HTTPS | None | Optional HTTPS | 🟡 Medium | WithdrawalQueue contract state |
| DF-7.2 | EL Node | Oracle Container | Withdrawal Requests | JSON-RPC | None | Optional HTTPS | 🟡 Medium | Pending withdrawal request data |
| DF-7.3 | Oracle Container | EL Node | Lido Contract Query | HTTP/HTTPS | None | Optional HTTPS | 🟡 Medium | Total pooled ETH, shares |
| DF-7.4 | EL Node | Oracle Container | Lido State | JSON-RPC | None | Optional HTTPS | 🟡 Medium | Protocol TVL and share rate |
| DF-7.5 | Oracle Container | EL Node | Vault Balance Queries | HTTP/HTTPS | None | Optional HTTPS | 🟡 Medium | Withdrawal and rewards vault balances |
| DF-7.6 | EL Node | Oracle Container | Vault Balances | JSON-RPC | None | Optional HTTPS | 🟡 Medium | ETH balances in vaults |
| DF-7.7 | Oracle Container | HashConsensus | Report Hash | JSON-RPC (Tx) | ECDSA Sig | Optional HTTPS | 🟡 Medium | submitReport(refSlot, hash, version) |
| DF-7.8 | Oracle Container | AccountingOracle | Core Report Data | JSON-RPC (Tx) | ECDSA Sig | Optional HTTPS | 🔴 High | Validator counts, balances, withdrawal data |
| DF-7.9 | Oracle Container | AccountingOracle | Extra Data Batches | JSON-RPC (Tx) | ECDSA Sig | Optional HTTPS | 🟡 Medium | Node operator validator exits |
| DF-7.10 | AccountingOracle | Lido Contract | State Update Trigger | Smart Contract | N/A | Blockchain | 🔴 High | Initiates protocol rebase |

---

## DF-8: Ejector Module Specific Flows

| Flow ID | Source | Destination | Data Type | Protocol | Auth Method | Encryption | Sensitivity | Notes |
|---------|--------|-------------|-----------|----------|-------------|------------|-------------|-------|
| DF-8.1 | Oracle Container | EL Node | Unfinalized Withdrawals | HTTP/HTTPS | None | Optional HTTPS | 🟡 Medium | Query WithdrawalQueue for pending |
| DF-8.2 | EL Node | Oracle Container | Withdrawal Amount | JSON-RPC | None | Optional HTTPS | 🟡 Medium | Total ETH needed for withdrawals |
| DF-8.3 | Oracle Container | CL Node | Validator Exit Epochs | HTTP/HTTPS | None | Optional HTTPS | 🟡 Medium | Query for validators already exiting |
| DF-8.4 | CL Node | Oracle Container | Exit Queue State | Beacon API | None | Optional HTTPS | 🟡 Medium | Validators with exit_epoch set |
| DF-8.5 | Oracle Container | Local Service | Exit Order Calculation | In-Memory | In-Process | N/A | 🟡 Medium | Algorithm determines exit priority |
| DF-8.6 | Oracle Container | HashConsensus | Exit Request Hash | JSON-RPC (Tx) | ECDSA Sig | Optional HTTPS | 🟡 Medium | Hash of validator exit list |
| DF-8.7 | Oracle Container | ExitBusOracle | Validator Exit Data | JSON-RPC (Tx) | ECDSA Sig | Optional HTTPS | 🔴 High | Encoded list of validators to exit |
| DF-8.8 | ExitBusOracle | StakingRouter | Exit Processing | Smart Contract | N/A | Blockchain | 🔴 High | Trigger validator exits |

---

## DF-9: CSM Module Specific Flows

| Flow ID | Source | Destination | Data Type | Protocol | Auth Method | Encryption | Sensitivity | Notes |
|---------|--------|-------------|-----------|----------|-------------|------------|-------------|-------|
| DF-9.1 | Oracle Container | Local Cache | State Persistence | Filesystem | Filesystem | None | 🟡 Medium | Save processed epochs to disk |
| DF-9.2 | Local Cache | Oracle Container | State Loading | Filesystem | Filesystem | None | 🟡 Medium | Load previous state on startup |
| DF-9.3 | Oracle Container | CL Node | Attestation History | HTTP/HTTPS | None | Optional HTTPS | 🟡 Medium | Multi-epoch attestation queries |
| DF-9.4 | CL Node | Oracle Container | Attestation Records | Beacon API | None | Optional HTTPS | 🟡 Medium | Validator attestation performance |
| DF-9.5 | Oracle Container | Local Compute | Performance Calculation | In-Memory | In-Process | N/A | 🟡 Medium | Calculate validator scores |
| DF-9.6 | Oracle Container | Local Compute | Merkle Tree Building | In-Memory | In-Process | N/A | 🟡 Medium | Build rewards and strikes trees |
| DF-9.7 | Oracle Container | IPFS Providers | Tree Root + CID | HTTPS | Provider Auth | TLS | 🟡 Medium | Upload report with Merkle roots |
| DF-9.8 | Oracle Container | HashConsensus | CSM Report Hash | JSON-RPC (Tx) | ECDSA Sig | Optional HTTPS | 🟡 Medium | Hash includes tree roots and CID |
| DF-9.9 | Oracle Container | CSFeeOracle | Full CSM Report | JSON-RPC (Tx) | ECDSA Sig | Optional HTTPS | 🔴 High | Tree roots, CID, log hash |
| DF-9.10 | CSFeeOracle | CSModule | Reward Distribution | Smart Contract | N/A | Blockchain | 🔴 High | Update operator rewards |

---

## DF-10: Monitoring & Observability Flows

| Flow ID | Source | Destination | Data Type | Protocol | Auth Method | Encryption | Sensitivity | Notes |
|---------|--------|-------------|-----------|----------|-------------|------------|-------------|-------|
| DF-10.1 | Oracle Container | Stdout/Stderr | Structured Logs | Stream | N/A | None | 🟡 Medium | JSON formatted logs |
| DF-10.2 | Docker Daemon | Log Aggregator | Log Stream | Docker API | Docker | Varies | 🟡 Medium | Container logs forwarded |
| DF-10.3 | Oracle Metrics | Metrics Endpoint | Prometheus Metrics | HTTP | None | None | 🟡 Medium | Exposed on port 9000 |
| DF-10.4 | Prometheus | Metrics Endpoint | Scrape Request | HTTP | None | None | 🟢 Low | Periodic metric collection |
| DF-10.5 | Oracle Container | Health Endpoint | Health Status | HTTP | None | None | 🟢 Low | /healthcheck on port 9010 |
| DF-10.6 | Docker Daemon | Health Endpoint | Health Check | HTTP | None | None | 🟢 Low | Container health monitoring |
| DF-10.7 | Oracle Container | OpsGenie | Alert Payloads | HTTPS | API Key | TLS | 🟡 Medium | Optional alerting (if configured) |
| DF-10.8 | OpsGenie | Alert Recipients | Notifications | OpsGenie API | N/A | TLS | 🟢 Low | Alert delivery to operators |

---

## DF-11: Configuration & Initialization Flows

| Flow ID | Source | Destination | Data Type | Protocol | Auth Method | Encryption | Sensitivity | Notes |
|---------|--------|-------------|-----------|----------|-------------|------------|-------------|-------|
| DF-11.1 | Environment Vars | Oracle Container | Configuration | Docker | N/A | None | 🔴 Critical | Includes secrets (keys, tokens) |
| DF-11.2 | Volume Mount | Oracle Container | Private Key File | Filesystem | Filesystem | None | 🔴 Critical | Alternative to env var key |
| DF-11.3 | Oracle Container | All Providers | Chain ID Check | HTTP/HTTPS | Varies | Optional HTTPS | 🟢 Low | Consistency validation at startup |
| DF-11.4 | Providers | Oracle Container | Chain IDs | Various | Varies | Optional HTTPS | 🟢 Low | Must all match or startup fails |
| DF-11.5 | Oracle Container | Keys API | Version Check | HTTP/HTTPS | None | Optional HTTPS | 🟢 Low | Enforce minimum Keys API version |
| DF-11.6 | Keys API | Oracle Container | Version String | REST API | None | Optional HTTPS | 🟢 Low | Must be >= ALLOWED_KAPI_VERSION |
| DF-11.7 | Oracle Container | Smart Contracts | Version Compatibility | JSON-RPC | None | Optional HTTPS | 🟢 Low | Check contract and consensus versions |
| DF-11.8 | Smart Contracts | Oracle Container | Version Numbers | JSON-RPC | None | Optional HTTPS | 🟢 Low | Must match COMPATIBLE_* constants |

---

## Data Flow Risk Summary

### Critical Sensitivity Flows (🔴)
Flows involving cryptographic keys or high-value transaction data:
- **DF-1.1, DF-1.2, DF-1.5**: Private key handling
- **DF-4.4, DF-4.6**: Validator public keys (critical for protocol)
- **DF-6.5, DF-6.6, DF-6.7, DF-6.8, DF-6.9, DF-6.10**: Transaction signing and submission
- **DF-7.8, DF-7.10, DF-8.7, DF-8.8, DF-9.9, DF-9.10**: Report submission triggering state changes
- **DF-11.1, DF-11.2**: Configuration secrets

### High Sensitivity Flows (🟡)
Flows involving protocol-critical data or authenticated access:
- Most contract state queries and report submissions
- IPFS uploads containing performance data
- Validator state and balance information
- Keys API queries and responses

### Low Sensitivity Flows (🟢)
Operational flows with limited security impact:
- Version checks and health monitoring
- Gas price queries and estimates
- Prometheus metrics scraping
- Chain ID validation

### Key Observations

1. **Authentication Gaps**: Most data collection flows (DF-2.x, DF-3.x, DF-4.x) have no authentication, relying on network-level security
2. **Encryption Optional**: HTTPS is optional for most flows, creating potential MITM risks
3. **Private Key Exposure**: Private key flows (DF-1.x) are entirely in-memory with no HSM protection
4. **Transaction Criticality**: Transaction submission flows (DF-6.x) represent the highest-risk operations
5. **Multi-Provider Redundancy**: IPFS flows (DF-5.x) use multiple providers for availability but trust each independently

### Recommended Enhancements

1. **Mandatory TLS**: Enforce HTTPS for all external communication (EL, CL, Keys API, IPFS)
2. **Mutual Authentication**: Implement mutual TLS or API keys for Keys API and IPFS providers
3. **Key Management**: Use HSM or secure enclave for private key storage and signing operations
4. **Response Validation**: Cross-validate critical data across multiple providers before trusting
5. **Monitoring**: Add detailed logging and alerting for all critical flows (especially DF-6.x and DF-7/8/9 report submissions)



# Trust Boundaries

## Overview

Trust boundaries represent the points where data crosses between different security contexts, privilege levels, or administrative domains. Crossing a trust boundary often introduces security risks that require additional controls.

## Trust Boundary Identification

### TB-1: Oracle Container ↔ External Blockchain Nodes

**Boundary Type**: Network boundary between trusted oracle and semi-trusted infrastructure

**Description**: The oracle container communicates with externally operated Ethereum Execution and Consensus Layer nodes.

**Trust Relationship**:
- **Oracle Side (Trusted)**: Assumes nodes provide accurate blockchain data
- **Node Side (Semi-Trusted)**: Node operators may be separate entities; nodes could be compromised, misconfigured, or malicious

**Data Crossing Boundary**:
- **Inbound**: Blockchain state, validator data, contract state, historical events, block headers
- **Outbound**: JSON-RPC queries, Beacon API requests, signed transactions

**Security Implications**:
- **Data Integrity Risk**: Malicious nodes could return fabricated blockchain data
- **Availability Risk**: Node downtime impacts oracle operation
- **Privacy Risk**: Node operators can observe query patterns
- **Transaction Risk**: Nodes could refuse to broadcast transactions or front-run them

**Existing Controls**:
- Multi-provider fallback configuration (comma-separated URIs)
- Chain ID consistency checks across all providers
- Timeout and retry mechanisms
- Transaction pre-validation via static calls
- Metrics tracking provider health

**Recommended Additional Controls**:
- ⚠️ Multiple independent node operators (not just multiple endpoints from same operator)
- ⚠️ Response validation across multiple providers before trusting data
- ⚠️ Anomaly detection on data returned from nodes
- ⚠️ Network encryption (HTTPS/WSS) for all connections
- ⚠️ Mutual TLS authentication where possible

---

### TB-2: Oracle Container ↔ Keys API Service

**Boundary Type**: Network boundary between oracle and supporting microservice

**Description**: The oracle queries the Keys API service for validator key information.

**Trust Relationship**:
- **Oracle Side (Trusted)**: Assumes Keys API returns accurate and up-to-date validator keys
- **Keys API Side (Semi-Trusted)**: Separate service that may have different security posture; compromise could feed incorrect keys

**Data Crossing Boundary**:
- **Inbound**: Validator keys, node operator mappings, key metadata, block numbers
- **Outbound**: REST API queries with module IDs and block numbers

**Security Implications**:
- **Data Integrity Risk**: Incorrect keys could cause oracle to generate wrong reports
- **Availability Risk**: Keys API downtime blocks oracle operation
- **Timing Risk**: Outdated key data could cause inconsistent reports
- **Authorization Risk**: No authentication currently on Keys API queries

**Existing Controls**:
- Version compatibility checking (ALLOWED_KAPI_VERSION)
- Block number consistency validation (Keys API must be >= oracle reference block)
- Automatic retry with backoff (HTTP_REQUEST_RETRY_COUNT_KEYS_API)
- Multi-endpoint fallback support
- Timeout protection (HTTP_REQUEST_TIMEOUT_KEYS_API = 120s)

**Recommended Additional Controls**:
- ⚠️ API authentication/authorization (API keys or mutual TLS)
- ⚠️ Response signature verification from Keys API
- ⚠️ Rate limiting to prevent resource exhaustion
- ⚠️ Keys API data validation against on-chain contract state

---

### TB-3: Oracle Container ↔ IPFS Providers

**Boundary Type**: Network boundary to external storage services

**Description**: The CSM module uploads performance reports and logs to multiple IPFS providers (Storacha, Lido IPFS, Pinata, Kubo).

**Trust Relationship**:
- **Oracle Side (Trusted)**: Uploads data and expects it to remain available and unmodified
- **IPFS Provider Side (Semi-Trusted to Untrusted)**: External services (except Lido IPFS) with varying trust levels

**Data Crossing Boundary**:
- **Outbound**: CSM performance reports, validator performance logs, Merkle tree data
- **Inbound**: Content IDentifiers (CIDs), stored report retrieval

**Security Implications**:
- **Confidentiality Risk**: Performance data exposed to third-party providers
- **Integrity Risk**: IPFS content addressing provides integrity, but CID generation could be manipulated
- **Availability Risk**: Provider outage could prevent report submission
- **Consensus Risk**: Different providers might return different CIDs for same content

**Existing Controls**:
- Multiple provider support with fallback priority
- CID validation (IPFS_VALIDATE_CID flag)
- Quorum-based CID consensus mechanism
- Priority ordering (Storacha > Lido IPFS > Pinata > Kubo)
- Authentication per provider (JWT for Pinata, Bearer token for Lido IPFS, Auth headers for Storacha)
- Timeout protection (HTTP_REQUEST_TIMEOUT_IPFS = 15s)
- Retry logic (HTTP_REQUEST_RETRY_COUNT_IPFS = 3)

**Recommended Additional Controls**:
- ✅ CID consensus already implemented
- ⚠️ Encryption of sensitive performance data before IPFS upload
- ⚠️ Monitoring for CID consensus failures
- ⚠️ Secondary verification of retrieved content hash

---

### TB-4: Oracle Container ↔ Ethereum Smart Contracts

**Boundary Type**: Blockchain transaction boundary (cryptographically secured)

**Description**: Oracle submits signed transactions to smart contracts (AccountingOracle, ExitBusOracle, CSFeeOracle, HashConsensus).

**Trust Relationship**:
- **Oracle Side (Trusted)**: Signs transactions with private key, trusts contract logic
- **Smart Contract Side (Trusted)**: Immutable or governance-controlled code; validates oracle membership and permissions

**Data Crossing Boundary**:
- **Outbound**: Report hashes, full report data, extra data batches, signed transactions
- **Inbound**: Contract state, membership status, frame configuration, consensus quorum

**Security Implications**:
- **Authorization Risk**: Only authorized oracle members can submit reports
- **Replay Risk**: Transaction replay could cause duplicate submissions
- **Ordering Risk**: Transaction ordering affects which oracle's report is processed
- **Gas Risk**: Insufficient gas could cause transaction failure
- **Key Compromise Risk**: Stolen private key allows attacker to submit malicious reports

**Existing Controls**:
- Cryptographic transaction signing with ECDSA
- Private key isolation (file-based or env var)
- Nonce management (prevents replay)
- Membership verification via HashConsensus contract
- Role-based access control (report_member, submit_member, fast_lane)
- Transaction pre-validation (static call before submission)
- Gas estimation with configurable buffer (TX_GAS_ADDITION)
- EIP-1559 fee calculation
- Contract version compatibility checks

**Recommended Additional Controls**:
- ✅ Strong cryptographic controls already in place
- ⚠️ Hardware Security Module (HSM) or key management service for private key storage
- ⚠️ Multi-signature requirement for critical operations
- ⚠️ Transaction simulation in forked environment before mainnet submission
- ⚠️ Automatic key rotation policies

---

### TB-5: Host Environment ↔ Oracle Container

**Boundary Type**: Container isolation boundary

**Description**: The Docker container runs with limited privileges and specific user (www-data).

**Trust Relationship**:
- **Host Side (Trusted)**: Provides compute resources, manages container lifecycle
- **Container Side (Isolated)**: Should not be able to escape or affect host

**Data Crossing Boundary**:
- **Inbound**: Environment variables (including secrets), volume mounts, network access
- **Outbound**: Logs to stdout/stderr, metrics on exposed ports, health check responses

**Security Implications**:
- **Escape Risk**: Container escape could compromise host
- **Resource Risk**: Container resource exhaustion affects host
- **Secret Exposure Risk**: Environment variables visible to processes in container
- **Privilege Escalation Risk**: If container runs as root or with capabilities

**Existing Controls**:
- Non-root user (www-data) in container
- Minimal base image (python:3.12.4-slim)
- No privileged capabilities requested
- Health check endpoint for container monitoring
- Dockerfile security practices (COPY before RUN, specific package versions)

**Recommended Additional Controls**:
- ⚠️ Read-only root filesystem where possible
- ⚠️ Drop all unnecessary Linux capabilities
- ⚠️ Enable AppArmor/SELinux profiles
- ⚠️ Resource limits (CPU, memory, file descriptors)
- ⚠️ Network policies restricting egress
- ⚠️ Secrets management system (Vault, Kubernetes Secrets) instead of env vars

---

### TB-6: Oracle Container Internal ↔ Private Key Storage

**Boundary Type**: In-process sensitive data boundary

**Description**: Private key is loaded from file or environment variable into memory.

**Trust Relationship**:
- **Application Code (Trusted)**: Uses key for transaction signing only
- **Private Key (Critical Asset)**: Must be protected from exposure

**Data Crossing Boundary**:
- **Inbound**: Private key loaded at startup via `from_file_or_env('MEMBER_PRIV_KEY')`
- **Usage**: Key used by eth_account library for transaction signing
- **Outbound**: Signed transactions (key itself never exposed)

**Security Implications**:
- **Exposure Risk**: Key visible in process memory
- **Logging Risk**: Key could accidentally be logged
- **Dump Risk**: Memory dumps could expose key
- **Multi-tenancy Risk**: If container shared, other processes might read memory

**Existing Controls**:
- File-based key storage option (precedence over env var)
- Private env vars excluded from public logging
- Key loaded once at startup, not repeatedly
- No key in transaction logs (only address logged)

**Recommended Additional Controls**:
- ⚠️ Memory locking (mlock) for key storage
- ⚠️ Zero key from memory after use
- ⚠️ Encrypted key files with passphrase
- ⚠️ Hardware security module (HSM) integration
- ⚠️ Key derivation from secure enclave
- ⚠️ Audit logging of all key usage

---

### TB-7: Prometheus Metrics Endpoint ↔ Monitoring Systems

**Boundary Type**: Monitoring data exposure boundary

**Description**: Metrics endpoint exposed on port 9000 for Prometheus scraping.

**Trust Relationship**:
- **Oracle Side (Trusted)**: Exposes operational metrics
- **Prometheus Side (Semi-Trusted)**: Monitoring infrastructure that scrapes metrics

**Data Crossing Boundary**:
- **Outbound**: Performance metrics, RPC statistics, account balance, transaction counts, oracle state

**Security Implications**:
- **Information Disclosure Risk**: Metrics reveal oracle behavior and configuration
- **Privacy Risk**: Account address and balance exposed
- **Operational Risk**: Metrics reveal when oracle is active and what it's processing
- **Denial of Service Risk**: Metrics endpoint could be abused if no rate limiting

**Existing Controls**:
- Metrics port not exposed externally by default (container-internal)
- Sensitive configuration excluded (only PUBLIC_ENV_VARS)
- Structured metric naming with consistent prefixes

**Recommended Additional Controls**:
- ⚠️ Authentication on metrics endpoint (basic auth or mTLS)
- ⚠️ Network policy limiting access to monitoring CIDR
- ⚠️ Rate limiting on metrics endpoint
- ⚠️ Redaction of sensitive values in metrics labels
- ⚠️ Separate metrics for internal vs external consumers

---

### TB-8: Oracle Modules Internal ↔ Consensus State

**Boundary Type**: Inter-module data isolation boundary

**Description**: Three oracle modules (Accounting, Ejector, CSM) operate independently but share blockchain state.

**Trust Relationship**:
- **Module Isolation**: Each module should not interfere with others
- **Shared State**: All read from same blockchain and Keys API

**Data Crossing Boundary**:
- **Shared**: Blockchain data, validator keys, consensus state
- **Isolated**: Module-specific caches, report calculations, transaction submissions

**Security Implications**:
- **Isolation Risk**: Bug in one module could affect another if shared resources
- **Starvation Risk**: One module consuming resources affects others
- **Confusion Risk**: Incorrect module could submit to wrong contract

**Existing Controls**:
- Separate contract addresses per module
- Separate HashConsensus contracts per module
- Compatible contract version validation per module
- Different frame durations prevent overlap
- Modules typically run in separate containers

**Recommended Additional Controls**:
- ✅ Already well-isolated through separate contracts and containers
- ⚠️ Resource quotas per module when co-located
- ⚠️ Separate private keys per module for defense in depth
- ⚠️ Transaction tagging/labeling by module

---

### TB-9: Development vs Production Environments

**Boundary Type**: Environment trust level boundary

**Description**: Different Docker build targets (development vs production) with different privilege levels.

**Trust Relationship**:
- **Development (Lower Trust)**: Includes debugging tools, git, root access capability
- **Production (Higher Trust)**: Minimal dependencies, non-root user, hardened

**Data Crossing Boundary**:
- **Development**: Full source code, debug tools, potential test keys
- **Production**: Compiled application, real private keys, live transactions

**Security Implications**:
- **Tool Abuse Risk**: Debug tools in production increase attack surface
- **Credential Risk**: Test credentials accidentally used in production
- **Code Risk**: Development code reaching production without review

**Existing Controls**:
- Separate Dockerfile stages (development vs production)
- Production runs as www-data, development allows root
- Production has minimal packages installed
- Different base images with different tool sets

**Recommended Additional Controls**:
- ✅ Already well-separated build stages
- ⚠️ Image signing and verification for production images
- ⚠️ Registry access controls (development vs production registries)
- ⚠️ Environment-specific configuration validation at startup
- ⚠️ Automated scanning for development artifacts in production builds

---

### TB-10: Oracle Members Coordination Boundary

**Boundary Type**: Trust boundary between independent oracle operators

**Description**: Multiple oracle operators run instances that coordinate through HashConsensus contract.

**Trust Relationship**:
- **Oracle Operators (Decentralized Trust)**: Each independent but must coordinate for consensus
- **HashConsensus Contract (Trusted Coordinator)**: Manages consensus and member permissions

**Data Crossing Boundary**:
- **Shared**: Report hashes submitted to HashConsensus
- **Revealed**: Which members submitted which hashes (visible on-chain)

**Security Implications**:
- **Collusion Risk**: Subset of oracles colluding to submit incorrect data
- **Timing Risk**: Front-running between oracle members
- **Sybil Risk**: Single entity controlling multiple oracle identities
- **Censorship Risk**: Majority refusing to reach consensus on valid reports

**Existing Controls**:
- Quorum requirement in HashConsensus contract
- Submission delay between members (SUBMIT_DATA_DELAY_IN_SLOTS = 6)
- Fast lane membership for priority submissions
- On-chain member registry with governance control
- Independent data collection by each oracle

**Recommended Additional Controls**:
- ⚠️ Diverse oracle operator selection (geographic, organizational)
- ⚠️ Monitoring for consistent disagreement patterns
- ⚠️ Slashing or penalties for provably incorrect submissions
- ⚠️ Randomized submission ordering
- ⚠️ Out-of-band communication channels for coordination

---

## Trust Boundary Summary Matrix

| Boundary ID | From | To | Data Sensitivity | Authentication | Encryption | Monitoring | Risk Level |
|-------------|------|----|--------------------|----------------|------------|------------|------------|
| TB-1 | Oracle | EL/CL Nodes | High | None | Optional (HTTPS) | Metrics | 🔴 HIGH |
| TB-2 | Oracle | Keys API | High | None | Optional (HTTPS) | Metrics | 🟡 MEDIUM |
| TB-3 | Oracle | IPFS | Medium | Provider-specific | HTTPS | Metrics | 🟡 MEDIUM |
| TB-4 | Oracle | Smart Contracts | Critical | Cryptographic | Blockchain | On-chain | 🔴 HIGH |
| TB-5 | Host | Container | High | Container Runtime | N/A | Docker | 🟡 MEDIUM |
| TB-6 | App | Private Key | Critical | In-process | None | None | 🔴 HIGH |
| TB-7 | Metrics | Prometheus | Medium | None | None | Limited | 🟢 LOW |
| TB-8 | Module | Module | Medium | In-process | N/A | Limited | 🟢 LOW |
| TB-9 | Dev | Production | High | Build Process | N/A | CI/CD | 🟡 MEDIUM |
| TB-10 | Oracle | Oracle (Members) | High | Smart Contract | None | On-chain | 🟡 MEDIUM |

---

## Key Observations

### High-Risk Boundaries
The most critical trust boundaries are:
1. **TB-4** (Oracle ↔ Smart Contracts): Protected by strong cryptography but private key compromise is catastrophic
2. **TB-1** (Oracle ↔ Blockchain Nodes): Limited validation of node responses could allow data manipulation
3. **TB-6** (Application ↔ Private Key): Key exposure would allow attacker to impersonate oracle

### Moderate-Risk Boundaries
Secondary concerns include:
1. **TB-2** (Oracle ↔ Keys API): No authentication allows potential MITM or service impersonation
2. **TB-3** (Oracle ↔ IPFS): Multiple providers mitigate risk but CID consensus can fail
3. **TB-10** (Oracle Member Coordination): Requires trust in other oracle operators

### Lower-Risk Boundaries
Well-controlled boundaries:
1. **TB-8** (Inter-module): Good isolation through separate contracts
2. **TB-7** (Metrics Exposure): Limited sensitive data in metrics
3. **TB-9** (Dev vs Production): Clear separation in build process

### Architectural Recommendations

1. **Node Response Validation**: Implement cross-provider validation for blockchain data before trusting responses
2. **Keys API Authentication**: Add mutual TLS or API key authentication to Keys API
3. **Private Key Protection**: Consider HSM or secure enclave for key storage
4. **Network Encryption**: Enforce HTTPS/TLS for all external communications
5. **Monitoring Enhancement**: Add alerting for trust boundary violations (consensus failures, node response anomalies)

# STRIDE Analysis

## Overview

This section provides a comprehensive STRIDE (Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service, Elevation of Privilege) threat analysis for each major component and critical data flow in the Lido Oracle system.

---

## Component Analysis

### C-1: Oracle Container (Core Application)

**Component Description**: Python application running in Docker container, coordinating all oracle operations.

| STRIDE Category | Threat | Impact | Likelihood | Mitigations | Status |
|-----------------|--------|--------|------------|-------------|--------|
| **Spoofing** | Attacker impersonates oracle container to provider endpoints | High - Could poison data collection | Low | Multi-provider fallback, chain ID validation | ⚠️ Partial |
| **Spoofing** | Malicious container claims to be legitimate oracle | High - False data submission | Low | Transaction signing with private key verified on-chain | ✅ Strong |
| **Spoofing** | Container identity spoofed in monitoring systems | Medium - False operational status | Medium | No authentication on metrics endpoint | ❌ Missing |
| **Tampering** | Container image replaced with malicious version | Critical - Complete compromise | Low | Image signing (not implemented), checksum verification | ⚠️ Partial |
| **Tampering** | Environment variables modified at runtime | High - Configuration compromise | Low | Container immutability, read-only root filesystem (not enforced) | ⚠️ Partial |
| **Tampering** | Cache files modified (CSM state) | Medium - Incorrect state reload | Low | File permission controls, non-root user (www-data) | ✅ Adequate |
| **Repudiation** | Oracle denies submitting incorrect report | High - No accountability | Low | All transactions on-chain with oracle address | ✅ Strong |
| **Repudiation** | Oracle denies receiving specific data from providers | Medium - Dispute resolution difficult | Medium | Structured logging to stdout | ⚠️ Partial |
| **Information Disclosure** | Private key exposed via process memory | Critical - Account compromise | Low | Key in memory required for signing, no memory protection | ❌ Missing |
| **Information Disclosure** | Sensitive config exposed in logs | Medium - Credential leakage | Low | PRIVATE_ENV_VARS excluded from logs | ✅ Strong |
| **Information Disclosure** | Container introspection reveals secrets | High - Credential theft | Low | Non-root user, minimal attack surface | ⚠️ Partial |
| **Denial of Service** | Container resource exhaustion | High - Oracle unavailable | Medium | No resource limits defined in Dockerfile | ❌ Missing |
| **Denial of Service** | Cycle timeout causes continuous restarts | Medium - Reduced availability | Low | MAX_CYCLE_LIFETIME_IN_SECONDS=3000 enforced | ✅ Adequate |
| **Denial of Service** | Memory leak from long-running process | Medium - Eventual crash | Low | Python garbage collection, monitoring | ⚠️ Partial |
| **Elevation of Privilege** | Escape from container to host | Critical - Host compromise | Low | Non-root user (www-data), no privileged caps | ✅ Adequate |
| **Elevation of Privilege** | Process within container gains root | High - Container compromise | Low | Single-process container, minimal packages | ✅ Adequate |

**Priority Risks**: 🔴 Private key in memory, container image tampering, resource exhaustion, metrics endpoint authentication

---

### C-2: Execution Layer Client (Archive Node)

**Component Description**: Ethereum EL node (Geth, Besu, Erigon, etc.) providing blockchain data and transaction submission.

| STRIDE Category | Threat | Impact | Likelihood | Mitigations | Status |
|-----------------|--------|--------|------------|-------------|--------|
| **Spoofing** | Malicious node impersonates legitimate EL client | Critical - False blockchain data | Low | Chain ID validation, multiple providers | ⚠️ Partial |
| **Spoofing** | MITM attack spoofs node responses | High - Data manipulation | Medium | HTTPS optional (not enforced) | ❌ Missing |
| **Tampering** | Node returns manipulated block data | Critical - Incorrect reports | Low | No cross-provider validation | ❌ Missing |
| **Tampering** | Node refuses to broadcast transactions | High - Censorship | Medium | Multiple providers for submission | ⚠️ Partial |
| **Tampering** | Node modifies transactions before broadcast | Critical - Report manipulation | Very Low | Signed transactions prevent modification | ✅ Strong |
| **Repudiation** | Node denies receiving transaction | Medium - Transaction lost | Low | Transaction receipt verification | ✅ Adequate |
| **Information Disclosure** | Node logs reveal oracle query patterns | Medium - Strategy disclosure | High | No query obfuscation | ❌ Missing |
| **Information Disclosure** | Node sees transaction before broadcast | Medium - Front-running risk | High | Inherent to blockchain, submit delay mitigates | ⚠️ Partial |
| **Denial of Service** | Node becomes unavailable | High - Data collection failure | Medium | Multi-provider fallback, retry logic | ✅ Strong |
| **Denial of Service** | Node rate-limits oracle requests | Medium - Slow data collection | Medium | Retry with backoff, timeout handling | ✅ Adequate |
| **Denial of Service** | Node returns incomplete historical data | High - Report calculation failure | Low | Archive node requirement documented | ⚠️ Partial |
| **Elevation of Privilege** | Compromised node provides malicious contract code | Critical - Malicious function execution | Very Low | Static call pre-validation | ✅ Adequate |

**Priority Risks**: 🔴 No response validation across providers, HTTPS not enforced, query pattern exposure

---

### C-3: Consensus Layer Client (Archive Node)

**Component Description**: Ethereum CL node (Lighthouse, Prysm, Teku, etc.) providing beacon chain data.

| STRIDE Category | Threat | Impact | Likelihood | Mitigations | Status |
|-----------------|--------|--------|------------|-------------|--------|
| **Spoofing** | Malicious CL node impersonates legitimate client | Critical - False validator data | Low | Chain ID validation, multiple providers | ⚠️ Partial |
| **Spoofing** | MITM attack on Beacon API | High - Data manipulation | Medium | HTTPS optional (not enforced) | ❌ Missing |
| **Tampering** | Node returns fabricated validator states | Critical - Wrong balance calculations | Low | No cross-node validation | ❌ Missing |
| **Tampering** | Node provides incorrect attestation data | High - Wrong CSM performance scores | Medium | Multiple data points over time reduce impact | ⚠️ Partial |
| **Tampering** | Historical state reconstruction is incorrect | High - Bunker mode miscalculation | Low | Archive node requirement, no verification | ❌ Missing |
| **Repudiation** | Node denies providing specific state data | Low - Limited impact | Low | Logs capture queries | ⚠️ Partial |
| **Information Disclosure** | Node logs reveal validator monitoring patterns | Medium - Strategy disclosure | High | No query obfuscation | ❌ Missing |
| **Information Disclosure** | Node operators see which validators oracle tracks | Medium - Operational data leak | High | Inherent to beacon API queries | ❌ Accepted Risk |
| **Denial of Service** | CL node unavailable | Critical - No consensus data | Medium | Multi-provider fallback, retry logic | ✅ Strong |
| **Denial of Service** | Node timeout on large state queries | High - Data collection failure | Medium | Configurable timeout (300s), retry mechanism | ✅ Adequate |
| **Denial of Service** | Archive state not available | Critical - Historical queries fail | Low | Archive node requirement, health checks | ⚠️ Partial |
| **Elevation of Privilege** | N/A - Read-only beacon API | N/A | N/A | Beacon API is read-only | ✅ N/A |

**Priority Risks**: 🔴 No validator state cross-validation, HTTPS not enforced, historical state trust

---

### C-4: Keys API Service

**Component Description**: Microservice aggregating validator keys from multiple staking modules.

| STRIDE Category | Threat | Impact | Likelihood | Mitigations | Status |
|-----------------|--------|--------|-------------|-------------|--------|
| **Spoofing** | Malicious service impersonates Keys API | Critical - Wrong keys used | Low | Multi-provider support, version check | ⚠️ Partial |
| **Spoofing** | MITM attack on Keys API connection | High - Key data manipulation | Medium | HTTPS optional, no authentication | ❌ Missing |
| **Tampering** | Keys API returns incorrect validator keys | Critical - Wrong validators in report | Medium | No validation against on-chain contracts | ❌ Missing |
| **Tampering** | Keys API metadata (block number) manipulated | High - Stale data accepted | Low | Block number freshness check | ✅ Adequate |
| **Tampering** | Module address mismatch in response | High - Wrong module data | Low | KAPIInconsistentData check implemented | ✅ Strong |
| **Repudiation** | Keys API denies serving specific data | Medium - Dispute resolution | Low | Logs on oracle side | ⚠️ Partial |
| **Information Disclosure** | Unauthorized access to validator keys | High - Key enumeration | Medium | No authentication on API | ❌ Missing |
| **Information Disclosure** | Keys API logs reveal oracle query patterns | Medium - Operational disclosure | High | No obfuscation | ❌ Missing |
| **Denial of Service** | Keys API service unavailable | Critical - Oracle cannot function | Medium | Multi-provider fallback, extensive retry (300 attempts) | ✅ Strong |
| **Denial of Service** | Keys API stuck on old block | High - Outdated data | Medium | KeysOutdatedException after retries | ✅ Adequate |
| **Denial of Service** | Rate limiting on Keys API | Medium - Slow response | Low | Retry with 5s backoff | ✅ Adequate |
| **Elevation of Privilege** | N/A - Read-only API | N/A | N/A | Keys API is read-only | ✅ N/A |

**Priority Risks**: 🔴 No authentication, no key validation against contracts, MITM vulnerability

---

### C-5: IPFS Providers (Storacha, Lido IPFS, Pinata, Kubo)

**Component Description**: IPFS storage providers for CSM performance reports and logs.

| STRIDE Category | Threat | Impact | Likelihood | Mitigations | Status |
|-----------------|--------|--------|------------|-------------|--------|
| **Spoofing** | Malicious IPFS provider returns wrong CID | High - Wrong report reference | Low | Multi-provider CID consensus, priority fallback | ✅ Strong |
| **Spoofing** | MITM on IPFS upload/download | High - Data manipulation | Medium | HTTPS enforced for all providers | ✅ Adequate |
| **Spoofing** | Provider impersonates Lido IPFS | Medium - Upload to wrong destination | Low | Authentication (JWT/Bearer tokens) | ✅ Adequate |
| **Tampering** | Provider modifies uploaded content | Medium - Data integrity | Very Low | IPFS content-addressing prevents modification | ✅ Strong |
| **Tampering** | CID returned doesn't match uploaded content | High - Incorrect report CID | Low | CID validation enabled by default | ✅ Strong |
| **Tampering** | Provider consensus manipulation | Medium - Wrong CID selected | Low | Priority fallback to Storacha (controlled CAR assembly) | ✅ Adequate |
| **Repudiation** | Provider denies receiving upload | Medium - Report loss | Low | Multiple providers ensure redundancy | ✅ Adequate |
| **Repudiation** | Oracle denies uploading specific content | Low - Limited impact | Low | CID on-chain is proof of upload | ✅ Strong |
| **Information Disclosure** | IPFS content publicly accessible | Medium - Performance data public | High | CSM data intended to be public | ✅ Accepted Risk |
| **Information Disclosure** | Provider authentication credentials leaked | High - Unauthorized uploads | Low | Credentials in PRIVATE_ENV_VARS, not logged | ✅ Adequate |
| **Information Disclosure** | Gateway logs reveal access patterns | Low - Limited impact | High | Public gateway access | ❌ Accepted Risk |
| **Denial of Service** | All IPFS providers unavailable | High - CSM report submission fails | Low | Multiple independent providers | ✅ Strong |
| **Denial of Service** | Single provider timeout | Medium - Slower uploads | Medium | 15s timeout, 3 retries, fallback to next | ✅ Strong |
| **Denial of Service** | Upload size limits exceeded | Medium - Large reports fail | Low | Report size not documented, could be issue | ⚠️ Partial |
| **Elevation of Privilege** | Compromised IPFS credentials allow unauthorized uploads | Medium - Spam/DoS | Low | Each provider has isolated credentials | ✅ Adequate |

**Priority Risks**: 🟡 Upload size limits, public data exposure (accepted), provider credential management

---

### C-6: Smart Contracts (On-Chain)

**Component Description**: Lido protocol smart contracts (AccountingOracle, ExitBusOracle, CSFeeOracle, HashConsensus, etc.).

| STRIDE Category | Threat | Impact | Likelihood | Mitigations | Status |
|-----------------|--------|--------|------------|-------------|--------|
| **Spoofing** | Fake contract deployed at wrong address | Critical - Reports to wrong contract | Very Low | LIDO_LOCATOR_ADDRESS pinned in config | ✅ Strong |
| **Spoofing** | Oracle address spoofed in transaction | Critical - Unauthorized report | Very Low | ECDSA signature verification on-chain | ✅ Strong |
| **Tampering** | Contract state manipulated | Critical - Protocol corruption | Very Low | Blockchain immutability, consensus | ✅ Strong |
| **Tampering** | Report data modified in transaction | Critical - Wrong protocol update | Very Low | Signed transactions, data in calldata | ✅ Strong |
| **Tampering** | Contract upgraded maliciously | Critical - Protocol takeover | Very Low | Governance-controlled upgrades | ✅ Strong |
| **Repudiation** | Oracle denies submitting transaction | Low - On-chain proof | Very Low | All transactions recorded on blockchain | ✅ Strong |
| **Repudiation** | Smart contract denies executing action | Low - Event logs provide proof | Very Low | Events emitted on state changes | ✅ Strong |
| **Information Disclosure** | Contract state reveals sensitive protocol data | Medium - TVL, validator info public | High | Public blockchain - accepted | ✅ Accepted Risk |
| **Information Disclosure** | Transaction parameters visible in mempool | Medium - Front-running risk | High | SUBMIT_DATA_DELAY_IN_SLOTS mitigates oracle competition | ⚠️ Partial |
| **Denial of Service** | Excessive gas consumption in report processing | High - Transaction reverts | Low | Gas estimation with buffer, static call pre-check | ✅ Adequate |
| **Denial of Service** | Contract paused by governance | High - No reports accepted | Low | CONTRACT_ON_PAUSE metric, oracle continues trying | ⚠️ Partial |
| **Denial of Service** | Quorum not reached in HashConsensus | High - No report processing | Medium | Multiple oracle members, quorum threshold | ⚠️ Partial |
| **Elevation of Privilege** | Non-member submits report | Critical - Unauthorized access | Very Low | HashConsensus member check on-chain | ✅ Strong |
| **Elevation of Privilege** | Member exceeds authorized actions | High - Role violation | Very Low | Role-based access (report_member, submit_member, fast_lane) | ✅ Strong |

**Priority Risks**: 🟢 Well-secured through blockchain properties, front-running partial mitigation

---

### C-7: Transaction Signing Module

**Component Description**: Internal component handling private key operations and transaction signing.

| STRIDE Category | Threat | Impact | Likelihood | Mitigations | Status |
|-----------------|--------|--------|------------|-------------|--------|
| **Spoofing** | Malicious code pretends to be signing module | Critical - Wrong transactions signed | Very Low | Single-process architecture, minimal dependencies | ✅ Adequate |
| **Tampering** | Private key modified in memory | Critical - Account compromise | Low | Key loaded once, immutable after loading | ⚠️ Partial |
| **Tampering** | Transaction parameters altered before signing | Critical - Unintended transaction | Low | Build and sign in same process flow | ✅ Adequate |
| **Tampering** | Signature algorithm weakness | Critical - Signature forgery | Very Low | Standard ECDSA (secp256k1) via eth_account | ✅ Strong |
| **Repudiation** | Oracle denies signing transaction | Low - Signature proves signing | Very Low | ECDSA signature mathematically proves signing | ✅ Strong |
| **Information Disclosure** | Private key extracted from memory | Critical - Account compromise | Medium | No memory protection, key in plaintext memory | ❌ Critical Gap |
| **Information Disclosure** | Key leaked via core dump | Critical - Key exposed | Low | No core dump protection configured | ❌ Missing |
| **Information Disclosure** | Key visible in process memory inspection | Critical - Key theft | Low | Non-root user limits inspection, no memory encryption | ⚠️ Partial |
| **Information Disclosure** | Key logged accidentally | Critical - Key exposed in logs | Very Low | PRIVATE_ENV_VARS excluded, key not logged in code | ✅ Strong |
| **Denial of Service** | Signing operation hangs | High - Transaction submission fails | Low | Timeout on transaction build/send | ✅ Adequate |
| **Denial of Service** | Key file deleted or corrupted | High - Cannot sign transactions | Low | File immutability in container, key in env var fallback | ⚠️ Partial |
| **Elevation of Privilege** | Code gains access to key without authorization | Critical - Key misuse | Low | Single-process, key only accessed by signing function | ✅ Adequate |

**Priority Risks**: 🔴 Private key in plaintext memory, no HSM, memory dump exposure

---

### C-8: HashConsensus Coordination

**Component Description**: Mechanism for oracle members to reach consensus on report hashes before submission.

| STRIDE Category | Threat | Impact | Likelihood | Mitigations | Status |
|-----------------|--------|--------|------------|-------------|--------|
| **Spoofing** | Non-member submits hash | High - Consensus manipulation | Very Low | Member list verified on-chain | ✅ Strong |
| **Spoofing** | Member impersonates another member | Critical - Wrong oracle blamed | Very Low | Transaction signed with private key | ✅ Strong |
| **Tampering** | Consensus contract state manipulated | Critical - Wrong quorum | Very Low | Blockchain immutability | ✅ Strong |
| **Tampering** | Report hash altered in transit | High - Wrong consensus reached | Very Low | Signed transaction with hash in calldata | ✅ Strong |
| **Tampering** | Member list manipulated | Critical - Unauthorized members | Very Low | On-chain governance controls member list | ✅ Strong |
| **Repudiation** | Member denies submitting specific hash | Low - On-chain record | Very Low | Transaction on blockchain with member address | ✅ Strong |
| **Repudiation** | Contract denies receiving hash | Low - Events prove submission | Very Low | Event logs on hash submission | ✅ Strong |
| **Information Disclosure** | Hash reveals report data prematurely | Low - Hash is cryptographically secure | Very Low | SHA-256 hash (keccak256) is one-way | ✅ Strong |
| **Information Disclosure** | Member submission order reveals priority | Medium - Strategy disclosure | High | Submission order visible on-chain | ⚠️ Partial |
| **Denial of Service** | Quorum never reached | High - No reports processed | Medium | Requires enough members to collude/fail | ⚠️ Partial |
| **Denial of Service** | Fast lane window expires | Medium - Delayed processing | Medium | Fast lane length configurable, normal lane available | ✅ Adequate |
| **Denial of Service** | Single member floods with incorrect hashes | Medium - Consensus delayed | Low | No cost for wrong hash, but needs quorum | ⚠️ Partial |
| **Elevation of Privilege** | Member submits data without consensus | High - Unauthorized report | Very Low | Contract checks quorum before accepting data | ✅ Strong |
| **Elevation of Privilege** | Member gains fast lane access incorrectly | Medium - Priority abuse | Very Low | Fast lane status stored on-chain | ✅ Strong |

**Priority Risks**: 🟡 Quorum failure scenarios, member collusion potential, submission ordering

---

### C-9: Monitoring & Metrics System

**Component Description**: Prometheus metrics endpoint and health check server.

| STRIDE Category | Threat | Impact | Likelihood | Mitigations | Status |
|-----------------|--------|--------|------------|-------------|--------|
| **Spoofing** | Fake metrics endpoint impersonates oracle | Medium - False monitoring data | Low | Prometheus scrape configuration controls targets | ⚠️ Partial |
| **Spoofing** | Attacker sends fake metrics | Low - Minimal impact | Low | Prometheus pulls, not pushed | ✅ Adequate |
| **Tampering** | Metrics manipulated in transit | Low - Misleading monitoring | Medium | No authentication/encryption on metrics | ❌ Missing |
| **Tampering** | Health check response manipulated | Medium - False health status | Low | HTTP only, no authentication | ❌ Missing |
| **Repudiation** | Oracle denies specific metric values | Low - Metrics not authoritative | Low | No audit trail for metrics | ❌ Missing |
| **Information Disclosure** | Sensitive metrics exposed | Medium - Operational data leak | High | Account balance, oracle address, activity visible | ⚠️ Partial |
| **Information Disclosure** | Metrics reveal oracle strategy | Medium - Competitive information | Medium | Slot numbers, frame timing, transaction counts exposed | ⚠️ Partial |
| **Information Disclosure** | Unauthorized access to metrics | Medium - Information gathering | Medium | No authentication on port 9000 | ❌ Missing |
| **Denial of Service** | Metrics endpoint flooded | Medium - Monitoring unavailable | Low | No rate limiting on endpoint | ❌ Missing |
| **Denial of Service** | Health check abused | Low - Limited impact | Low | Docker controls health check frequency | ✅ Adequate |
| **Denial of Service** | Large metric cardinality | Medium - Memory exhaustion | Low | Controlled metric labels, no user input | ✅ Adequate |
| **Elevation of Privilege** | Metrics endpoint used to gain container access | Low - Read-only endpoint | Very Low | Endpoint serves static data only | ✅ Adequate |

**Priority Risks**: 🟡 No authentication on metrics, information disclosure, no rate limiting

---

## Data Flow Analysis

### DF-1: Private Key Loading (DF-1.1, DF-1.2)

| STRIDE Category | Threat | Impact | Likelihood | Mitigations | Status |
|-----------------|--------|--------|------------|-------------|--------|
| **Spoofing** | Fake key file loaded instead of real key | Critical - Wrong account | Low | File path controlled by operator | ⚠️ Partial |
| **Tampering** | Key file modified before loading | Critical - Compromised key | Low | Container immutability, file permissions | ⚠️ Partial |
| **Repudiation** | Oracle denies using specific key | Low - Transactions prove key usage | Very Low | On-chain signature verification | ✅ Strong |
| **Information Disclosure** | Key exposed during file read | Critical - Key theft | Low | File read only at startup, not logged | ⚠️ Partial |
| **Information Disclosure** | Environment variable key exposed | Critical - Key visible in env | Medium | Docker inspect, process listing can see env | ❌ Critical Gap |
| **Denial of Service** | Key file unavailable at startup | High - Oracle cannot start | Low | Fail-safe to dry mode, startup validation | ✅ Adequate |
| **Elevation of Privilege** | N/A | N/A | N/A | N/A | N/A |

**Priority Risks**: 🔴 Environment variable key exposure, no HSM support

---

### DF-2: Blockchain Data Collection (DF-2.x, DF-3.x)

| STRIDE Category | Threat | Impact | Likelihood | Mitigations | Status |
|-----------------|--------|--------|------------|-------------|--------|
| **Spoofing** | MITM attack on RPC/API requests | Critical - False blockchain data | Medium | HTTPS optional (not enforced) | ❌ Critical Gap |
| **Spoofing** | DNS hijacking redirects to fake node | Critical - Wrong data source | Low | Direct IP usage recommended, not enforced | ⚠️ Partial |
| **Tampering** | Node returns incorrect state | Critical - Wrong report calculations | Low | No cross-provider validation | ❌ Critical Gap |
| **Tampering** | Response modified in transit | High - Data corruption | Medium | No response signing | ❌ Missing |
| **Repudiation** | Node denies providing data | Low - Limited impact | Low | Request logging | ⚠️ Partial |
| **Information Disclosure** | Query patterns reveal strategy | Medium - Competitive information | High | No query obfuscation | ❌ Missing |
| **Information Disclosure** | Response intercepted | High - Validator data exposed | Medium | HTTPS optional | ❌ Missing |
| **Denial of Service** | Node unavailable | High - Data collection fails | Medium | Multi-provider fallback, retry logic | ✅ Strong |
| **Denial of Service** | Rate limiting on node | Medium - Slow collection | Low | Retry with backoff | ✅ Adequate |
| **Elevation of Privilege** | N/A - Read-only operations | N/A | N/A | N/A | N/A |

**Priority Risks**: 🔴 HTTPS not enforced, no response validation, MITM vulnerability

---

### DF-3: Keys API Queries (DF-4.x)

| STRIDE Category | Threat | Impact | Likelihood | Mitigations | Status |
|-----------------|--------|--------|------------|-------------|--------|
| **Spoofing** | MITM on Keys API connection | High - Wrong keys retrieved | Medium | No authentication, HTTPS optional | ❌ Critical Gap |
| **Spoofing** | Fake Keys API service | High - Incorrect key data | Low | Multi-provider support, version check | ⚠️ Partial |
| **Tampering** | Keys modified in transit | High - Wrong validators used | Medium | No response signing/validation | ❌ Missing |
| **Tampering** | Block number manipulated | Medium - Stale data accepted | Low | Freshness check implemented | ✅ Adequate |
| **Repudiation** | Keys API denies serving data | Low - Limited impact | Low | Request logging | ⚠️ Partial |
| **Information Disclosure** | Unauthorized access to keys | High - Key enumeration | Medium | No authentication | ❌ Critical Gap |
| **Information Disclosure** | Query patterns reveal interests | Medium - Strategy disclosure | High | No obfuscation | ❌ Missing |
| **Denial of Service** | Keys API unavailable | Critical - Oracle blocked | Medium | Extensive retry (300 attempts) | ✅ Strong |
| **Denial of Service** | Slow response times | High - Delayed reports | Low | 120s timeout, retry | ✅ Adequate |
| **Elevation of Privilege** | N/A - Read-only API | N/A | N/A | N/A | N/A |

**Priority Risks**: 🔴 No authentication, HTTPS not enforced, no key validation

---

### DF-4: IPFS Uploads (DF-5.x)

| STRIDE Category | Threat | Impact | Likelihood | Mitigations | Status |
|-----------------|--------|--------|------------|-------------|--------|
| **Spoofing** | MITM on IPFS upload | High - Wrong CID returned | Low | HTTPS enforced, authentication | ✅ Strong |
| **Spoofing** | Fake IPFS provider | Medium - Upload to wrong location | Low | Provider URLs hardcoded, authentication | ✅ Adequate |
| **Tampering** | Uploaded content modified | Medium - Data integrity | Very Low | IPFS content-addressing prevents modification | ✅ Strong |
| **Tampering** | CID consensus manipulated | Medium - Wrong CID selected | Low | Multi-provider consensus, Storacha priority | ✅ Adequate |
| **Repudiation** | Provider denies receiving upload | Low - Multiple providers | Low | Multi-provider redundancy | ✅ Adequate |
| **Information Disclosure** | Performance data exposed to third parties | Medium - Provider sees data | High | Data intended for public consumption | ✅ Accepted Risk |
| **Information Disclosure** | Upload credentials leaked | High - Unauthorized uploads | Low | Credentials in PRIVATE_ENV_VARS | ✅ Adequate |
| **Denial of Service** | All providers unavailable | High - Report submission fails | Low | Multiple independent providers | ✅ Strong |
| **Denial of Service** | Upload size limits | Medium - Large reports fail | Low | Not documented, could be issue | ⚠️ Partial |
| **Elevation of Privilege** | Compromised credentials used maliciously | Medium - Spam uploads | Low | Isolated credentials per provider | ✅ Adequate |

**Priority Risks**: 🟡 Upload size limits unclear, multiple providers mitigate most risks

---

### DF-5: Transaction Submission (DF-6.x)

| STRIDE Category | Threat | Impact | Likelihood | Mitigations | Status |
|-----------------|--------|--------|------------|-------------|--------|
| **Spoofing** | Fake transaction receipt | High - False success status | Low | Receipt from trusted EL node | ⚠️ Partial |
| **Spoofing** | MITM on sendRawTransaction | Critical - Transaction intercepted | Low | HTTPS optional, signed tx prevents modification | ⚠️ Partial |
| **Tampering** | Transaction modified in transit | Critical - Wrong report | Very Low | Signed transaction prevents modification | ✅ Strong |
| **Tampering** | Gas parameters manipulated | Medium - Transaction failure | Low | Static call validation before submission | ✅ Adequate |
| **Repudiation** | Oracle denies submitting transaction | Low - On-chain proof | Very Low | Transaction on blockchain with signature | ✅ Strong |
| **Information Disclosure** | Transaction visible in mempool | High - Front-running risk | High | SUBMIT_DATA_DELAY_IN_SLOTS mitigates oracle competition | ⚠️ Partial |
| **Information Disclosure** | Report data exposed before confirmation | Medium - Data leak | High | Public blockchain - accepted | ✅ Accepted Risk |
| **Denial of Service** | Node refuses to broadcast | High - Censorship | Medium | Multi-provider fallback | ✅ Adequate |
| **Denial of Service** | Transaction reverts on-chain | High - Report not processed | Low | Static call pre-validation, gas estimation | ✅ Strong |
| **Denial of Service** | Gas price too low | Medium - Transaction stuck | Low | Dynamic fee calculation with percentiles | ✅ Adequate |
| **Elevation of Privilege** | Transaction impersonates oracle | Critical - Unauthorized report | Very Low | ECDSA signature verification on-chain | ✅ Strong |

**Priority Risks**: 🟡 Mempool visibility/front-running, HTTPS enforcement

---

### DF-6: Report Consensus (DF-7.7, DF-8.6, DF-9.8)

| STRIDE Category | Threat | Impact | Likelihood | Mitigations | Status |
|-----------------|--------|--------|------------|-------------|--------|
| **Spoofing** | Non-member submits hash | High - Consensus manipulation | Very Low | Member verification on-chain | ✅ Strong |
| **Spoofing** | Member submits with wrong identity | Critical - Impersonation | Very Low | Transaction signature verification | ✅ Strong |
| **Tampering** | Hash modified in transaction | High - Wrong consensus | Very Low | Signed transaction | ✅ Strong |
| **Tampering** | Consensus threshold manipulated | Critical - Unauthorized quorum | Very Low | On-chain immutable threshold | ✅ Strong |
| **Repudiation** | Member denies submitting hash | Low - On-chain record | Very Low | Transaction on blockchain | ✅ Strong |
| **Information Disclosure** | Hash submission order reveals priority | Medium - Strategy visible | High | On-chain transparency | ⚠️ Accepted Risk |
| **Denial of Service** | Quorum not reached | High - No report processed | Medium | Requires multiple members to fail/collude | ⚠️ Partial |
| **Denial of Service** | Member submits wrong hash repeatedly | Medium - Delays consensus | Low | No cost for submission, social accountability | ⚠️ Partial |
| **Elevation of Privilege** | Member submits without meeting criteria | High - Bypassing checks | Very Low | Smart contract enforces all criteria | ✅ Strong |

**Priority Risks**: 🟡 Quorum failure scenarios, no direct penalties for wrong submissions

---

## Attack Scenario Analysis

### Scenario 1: Private Key Compromise (Critical)

**Attack Path**:
1. Attacker gains access to host running oracle container
2. Uses `docker inspect` or process memory inspection to extract MEMBER_PRIV_KEY
3. Uses stolen key to submit malicious reports to smart contracts
4. Manipulates protocol state (incorrect balances, false validator exits)

**Impact**: 🔴 Critical - Complete compromise of oracle functionality, potential protocol damage

**Current Defenses**:
- Non-root container user limits but doesn't prevent memory access
- Private key not logged
- Transaction validation on smart contracts

**Gaps**:
- ❌ No HSM or secure enclave for key storage
- ❌ No memory encryption for sensitive data
- ❌ Key visible in environment variables
- ❌ No core dump protection

**Recommendations**:
1. 🔴 HIGH: Implement HSM or key management service integration
2. 🔴 HIGH: Use encrypted key files with password/PIN
3. 🟡 MEDIUM: Implement memory locking (mlock) for key storage
4. 🟡 MEDIUM: Enable address space layout randomization (ASLR)
5. 🟢 LOW: Add monitoring for unexpected transaction patterns

---

### Scenario 2: Malicious Node Operator (High)

**Attack Path**:
1. Oracle connects to compromised EL/CL node
2. Node returns fabricated blockchain state (validator balances, withdrawal queue)
3. Oracle calculates incorrect report based on false data
4. Report submitted to smart contract, causing incorrect protocol state update

**Impact**: 🔴 High - Wrong protocol TVL, incorrect rebases, inappropriate validator exits

**Current Defenses**:
- Multi-provider fallback available
- Chain ID validation across providers
- Static call validation before transaction submission

**Gaps**:
- ❌ No cross-provider data validation
- ❌ No anomaly detection on received data
- ❌ HTTPS not enforced
- ⚠️ Trust in first responsive provider

**Recommendations**:
1. 🔴 HIGH: Implement cross-provider consensus on critical data (validator balances, state roots)
2. 🔴 HIGH: Enforce HTTPS/TLS for all provider connections
3. 🟡 MEDIUM: Add data anomaly detection (sudden large changes trigger alerts)
4. 🟡 MEDIUM: Require minimum N of M providers to agree on critical values
5. 🟢 LOW: Regular node operator security audits

---

### Scenario 3: Keys API Compromise (High)

**Attack Path**:
1. Attacker compromises Keys API service or performs MITM attack
2. Returns incorrect validator keys or wrong module assignments
3. Oracle builds report with wrong validator set
4. Report submitted, causing incorrect node operator rewards or performance scores

**Impact**: 🔴 High - Financial impact on node operators, trust in protocol damaged

**Current Defenses**:
- Version compatibility checking
- Block number freshness validation
- Module address consistency check

**Gaps**:
- ❌ No authentication on Keys API
- ❌ No validation of keys against on-chain contracts
- ❌ No response signing
- ❌ HTTPS not enforced

**Recommendations**:
1. 🔴 HIGH: Implement mutual TLS or API key authentication
2. 🔴 HIGH: Cross-validate Keys API data against on-chain staking router contracts
3. 🟡 MEDIUM: Response signing by Keys API (verify signature in oracle)
4. 🟡 MEDIUM: Regular comparison of Keys API data vs on-chain state
5. 🟢 LOW: Keys API security hardening and penetration testing

---

### Scenario 4: Oracle Collusion Attack (Medium)

**Attack Path**:
1. Subset of oracle members collude or are compromised
2. All submit same incorrect report hash to HashConsensus
3. Quorum reached with false data
4. Malicious report submitted and processed by smart contract

**Impact**: 🔴 High - Protocol state corruption, potential fund loss

**Current Defenses**:
- Quorum threshold requires multiple members
- Governance controls member list
- All submissions on-chain and auditable
- Oracle members operated by different entities (assumed)

**Gaps**:
- ⚠️ No automated detection of consistently wrong reports
- ⚠️ No slashing or penalties for incorrect submissions
- ⚠️ Dependence on social consensus and reputation

**Recommendations**:
1. 🟡 MEDIUM: Implement on-chain slashing for provably incorrect reports
2. 🟡 MEDIUM: Automated monitoring for data source discrepancies between oracles
3. 🟡 MEDIUM: Increased quorum threshold or higher member diversity requirements
4. 🟢 LOW: Regular review of oracle member performance and independence
5. 🟢 LOW: Out-of-band communication channels for incident response

---

### Scenario 5: IPFS CID Manipulation (CSM Module) (Medium)

**Attack Path**:
1. Attacker compromises one or more IPFS providers
2. Providers return different CIDs for same uploaded content
3. CID consensus fails or selects wrong CID
4. Oracle submits report with incorrect IPFS reference
5. CSM contract processes report, but referenced data is wrong or unavailable

**Impact**: 🟡 Medium - CSM performance reports incorrect, operator rewards affected

**Current Defenses**:
- Multi-provider CID consensus
- Priority fallback to Storacha (controlled CAR assembly)
- CID validation enabled by default
- HTTPS and authentication for all providers

**Gaps**:
- ⚠️ CID consensus can fail with no clear resolution
- ⚠️ No secondary verification of retrieved content
- ⚠️ Uploaded data not encrypted (public visibility accepted)

**Recommendations**:
1. 🟡 MEDIUM: Enhanced CID consensus algorithm (require 2 of 3 minimum)
2. 🟡 MEDIUM: Secondary hash verification of retrieved content
3. 🟢 LOW: Monitoring and alerting for CID consensus failures
4. 🟢 LOW: Regular IPFS provider availability and integrity testing
5. 🟢 LOW: Consider encryption of sensitive performance data if needed

---

### Scenario 6: Container Escape & Host Compromise (Medium)

**Attack Path**:
1. Attacker exploits vulnerability in container runtime or kernel
2. Escapes from oracle container to host system
3. Gains access to other containers or host resources
4. Extracts private keys, credentials, or manipulates other services

**Impact**: 🔴 Critical - Full compromise of oracle infrastructure, potential key theft

**Current Defenses**:
- Non-root user (www-data) in container
- Minimal base image with few packages
- No privileged capabilities
- Docker default security controls

**Gaps**:
- ⚠️ No AppArmor/SELinux profiles
- ❌ No read-only root filesystem
- ❌ No capability dropping
- ❌ No resource limits (CPU, memory, file descriptors)

**Recommendations**:
1. 🟡 MEDIUM: Enable read-only root filesystem where possible
2. 🟡 MEDIUM: Drop all unnecessary Linux capabilities
3. 🟡 MEDIUM: Apply AppArmor or SELinux profile
4. 🟡 MEDIUM: Set container resource limits (memory, CPU, PIDs)
5. 🟢 LOW: Regular container image scanning for vulnerabilities
6. 🟢 LOW: Network policies restricting container egress

---

### Scenario 7: Denial of Service via Resource Exhaustion (Medium)

**Attack Path**:
1. Oracle encounters pathological blockchain state (many events, large state)
2. Data collection queries overwhelm provider nodes or exhaust oracle resources
3. Oracle process crashes or becomes unresponsive
4. Reports not submitted within frame deadline
5. Protocol state becomes stale

**Impact**: 🟡 Medium - Oracle unavailable, protocol updates delayed

**Current Defenses**:
- Timeout controls on all HTTP requests
- MAX_CYCLE_LIFETIME_IN_SECONDS prevents infinite cycles
- Multi-provider fallback reduces single point of failure
- Docker health checks detect unresponsive container

**Gaps**:
- ❌ No container resource limits (CPU, memory)
- ⚠️ No request rate limiting on providers
- ⚠️ No circuit breaker for failing providers
- ⚠️ Limited backpressure mechanisms

**Recommendations**:
1. 🟡 MEDIUM: Set Docker resource limits (memory, CPU)
2. 🟡 MEDIUM: Implement circuit breaker for consistently failing providers
3. 🟡 MEDIUM: Add request rate limiting and backpressure
4. 🟢 LOW: Memory profiling and leak detection in monitoring
5. 🟢 LOW: Load testing with pathological blockchain states

---

## Summary & Prioritized Recommendations

### Critical Priority (🔴)

1. **Private Key Protection**
   - Implement HSM or secure key management service
   - Remove plaintext key from environment variables
   - Use encrypted key files with passphrase/PIN
   - Enable memory protection (mlock, no core dumps)

2. **Node Response Validation**
   - Enforce HTTPS/TLS for all provider connections
   - Implement cross-provider consensus on critical data (balances, state roots)
   - Add anomaly detection for blockchain data

3. **Keys API Security**
   - Add authentication (mutual TLS or API keys)
   - Validate Keys API responses against on-chain contracts
   - Enforce HTTPS

### High Priority (🟡)

4. **Container Security**
   - Enable read-only root filesystem
   - Drop unnecessary Linux capabilities
   - Apply AppArmor/SELinux profile
   - Set resource limits

5. **Monitoring Authentication**
   - Add authentication to Prometheus metrics endpoint
   - Implement network policies for metrics access
   - Rate limit metrics endpoint

6. **IPFS Robustness**
   - Enhanced CID consensus algorithms
   - Secondary content verification
   - Upload size limit documentation and handling

7. **Oracle Consensus**
   - Implement slashing for provably wrong reports
   - Automated monitoring for oracle member discrepancies
   - Incident response procedures

### Medium Priority (🟢)

8. **Operational Security**
   - Regular security audits and penetration testing
   - Image signing and verification
   - Automated vulnerability scanning
   - Improved logging and audit trails

9. **Resilience**
   - Circuit breakers for provider failures
   - Advanced retry and backpressure strategies
   - Load testing with edge cases

10. **Documentation**
    - Security best practices for operators
    - Incident response playbooks
    - Disaster recovery procedures

### Metrics Summary

**Total Threats Identified**: 150+ across components and data flows

**Risk Distribution**:
- 🔴 Critical: 8 major threats
- 🟡 High: 15 significant threats
- 🟢 Medium/Low: 30+ operational concerns

**Control Effectiveness**:
- ✅ Strong: ~40% (mainly cryptographic and blockchain-based controls)
- ⚠️ Partial: ~35% (some mitigation but gaps exist)
- ❌ Missing: ~25% (significant control gaps requiring attention)
