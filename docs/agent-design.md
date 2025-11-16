# Endpoint Agent Design

## Overview

The Endpoint Agent (similar to CrowdStrike Falcon Sensor) is a lightweight, high-performance security agent deployed on endpoints to provide real-time threat detection, prevention, and response capabilities.

## Design Goals

1. **Minimal Performance Impact**
   - CPU usage: <1% average, <5% peak
   - Memory footprint: <100MB
   - Network bandwidth: <100KB/s average
   - Disk I/O: Minimal impact
   - Boot time overhead: <2 seconds

2. **Maximum Visibility**
   - Kernel-level event capture
   - Process, file, network, registry monitoring
   - User authentication and session tracking
   - System call interception

3. **Real-time Protection**
   - Local threat detection
   - Exploit prevention
   - Behavioral analysis
   - Immediate response actions

4. **Resilience & Security**
   - Tamper protection
   - Self-healing capabilities
   - Secure communication with backend
   - Offline operation mode

---

## Architecture

### Component Stack

```
┌──────────────────────────────────────────────────────────┐
│                   User Space                             │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  ┌────────────────────────────────────────────────┐    │
│  │          Agent Service (Main Process)          │    │
│  │                                                │    │
│  │  ┌──────────────────────────────────────────┐ │    │
│  │  │  Configuration Manager                   │ │    │
│  │  │  - Policy updates                        │ │    │
│  │  │  - Rule synchronization                  │ │    │
│  │  │  - Feature flags                         │ │    │
│  │  └──────────────────────────────────────────┘ │    │
│  │                                                │    │
│  │  ┌──────────────────────────────────────────┐ │    │
│  │  │  Event Processing Pipeline               │ │    │
│  │  │  - Event queue management                │ │    │
│  │  │  - Normalization & enrichment            │ │    │
│  │  │  - Filtering & deduplication             │ │    │
│  │  └──────────────────────────────────────────┘ │    │
│  │                                                │    │
│  │  ┌──────────────────────────────────────────┐ │    │
│  │  │  Detection Engine                        │ │    │
│  │  │  - Signature matching                    │ │    │
│  │  │  - Behavioral rules engine               │ │    │
│  │  │  - ML model inference                    │ │    │
│  │  │  - Exploit prevention                    │ │    │
│  │  └──────────────────────────────────────────┘ │    │
│  │                                                │    │
│  │  ┌──────────────────────────────────────────┐ │    │
│  │  │  Response & Remediation                  │ │    │
│  │  │  - Process termination                   │ │    │
│  │  │  - File quarantine                       │ │    │
│  │  │  - Network isolation                     │ │    │
│  │  │  - Registry rollback                     │ │    │
│  │  └──────────────────────────────────────────┘ │    │
│  │                                                │    │
│  │  ┌──────────────────────────────────────────┐ │    │
│  │  │  Communication Module                    │ │    │
│  │  │  - TLS 1.3 encrypted channel             │ │    │
│  │  │  - Event streaming (Protocol Buffers)    │ │    │
│  │  │  - Command/control reception             │ │    │
│  │  │  - Certificate pinning                   │ │    │
│  │  └──────────────────────────────────────────┘ │    │
│  │                                                │    │
│  │  ┌──────────────────────────────────────────┐ │    │
│  │  │  Local Storage & Cache                   │ │    │
│  │  │  - Event buffer (offline mode)           │ │    │
│  │  │  - Detection rules cache                 │ │    │
│  │  │  - ML models                             │ │    │
│  │  │  - Quarantine vault                      │ │    │
│  │  └──────────────────────────────────────────┘ │    │
│  │                                                │    │
│  └────────────────────────────────────────────────┘    │
│                                                          │
└──────────────────────────────────────────────────────────┘
                          ↕
┌──────────────────────────────────────────────────────────┐
│                 Kernel Space                             │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  ┌────────────────────────────────────────────────┐    │
│  │         Kernel Module / Driver                 │    │
│  │                                                │    │
│  │  ┌──────────────────────────────────────────┐ │    │
│  │  │  Event Capture Subsystem                 │ │    │
│  │  │                                          │ │    │
│  │  │  - Process events (create, exit)        │ │    │
│  │  │  - File operations (open, read, write)  │ │    │
│  │  │  - Network events (connect, send, recv) │ │    │
│  │  │  - Registry operations (Windows)        │ │    │
│  │  │  - Module loading (DLL, .so, .dylib)    │ │    │
│  │  └──────────────────────────────────────────┘ │    │
│  │                                                │    │
│  │  ┌──────────────────────────────────────────┐ │    │
│  │  │  Interception & Hooks                    │ │    │
│  │  │                                          │ │    │
│  │  │  - System call hooking                  │ │    │
│  │  │  - Callback registration                │ │    │
│  │  │  - Mini-filter (Windows)                │ │    │
│  │  │  - eBPF probes (Linux)                  │ │    │
│  │  │  - Endpoint Security (macOS)            │ │    │
│  │  └──────────────────────────────────────────┘ │    │
│  │                                                │    │
│  │  ┌──────────────────────────────────────────┐ │    │
│  │  │  Prevention Subsystem                    │ │    │
│  │  │                                          │ │    │
│  │  │  - Process injection blocking           │ │    │
│  │  │  - Exploit mitigation (DEP, ASLR, CFG)  │ │    │
│  │  │  - Memory protection                    │ │    │
│  │  │  - Kernel callback blocking             │ │    │
│  │  └──────────────────────────────────────────┘ │    │
│  │                                                │    │
│  │  ┌──────────────────────────────────────────┐ │    │
│  │  │  Self-Protection                         │ │    │
│  │  │                                          │ │    │
│  │  │  - Tamper protection                    │ │    │
│  │  │  - Anti-termination                     │ │    │
│  │  │  - Code integrity verification          │ │    │
│  │  └──────────────────────────────────────────┘ │    │
│  │                                                │    │
│  └────────────────────────────────────────────────┘    │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

---

## Platform-Specific Implementation

### Windows Agent

**Kernel Driver:**
- **Framework**: Windows Driver Framework (WDF)
- **Type**: Minifilter driver + Network filter driver
- **Language**: C/C++

**Key Components:**

1. **File System Minifilter**
   ```c
   // Registers for file system operations
   IRP_MJ_CREATE, IRP_MJ_READ, IRP_MJ_WRITE,
   IRP_MJ_SET_INFORMATION, IRP_MJ_CLEANUP
   ```

2. **Process Monitoring**
   - `PsSetCreateProcessNotifyRoutineEx()` - Process creation/termination
   - `PsSetCreateThreadNotifyRoutine()` - Thread creation
   - `PsSetLoadImageNotifyRoutine()` - DLL/driver loading

3. **Registry Monitoring**
   - `CmRegisterCallbackEx()` - Registry operations
   - Monitor `HKLM\Software\Microsoft\Windows\CurrentVersion\Run`
   - Autostart locations tracking

4. **Network Monitoring**
   - Windows Filtering Platform (WFP)
   - Callout drivers for packet inspection
   - Connection tracking

**User-Space Service:**
- **Framework**: Windows Service
- **Communication**: Named pipes, IOCTL for kernel communication
- **Language**: C++/Rust

**Event Tracing:**
- **ETW (Event Tracing for Windows)** for system-wide telemetry
- **Sysmon** integration for enhanced visibility

---

### Linux Agent

**Kernel Module:**
- **Framework**: eBPF (Extended Berkeley Packet Filter)
- **Fallback**: Traditional LKM (Loadable Kernel Module)
- **Language**: C (eBPF), C++ (LKM)

**Key Components:**

1. **eBPF Programs** (Preferred - no kernel module required)
   ```c
   // Attach to various kernel events
   - kprobe/kretprobe (kernel function tracing)
   - tracepoint (stable kernel events)
   - perf_event (performance counters)
   - socket filters (network monitoring)
   ```

   **Monitored Events:**
   - `sys_execve`, `sys_execveat` - Process execution
   - `sys_open`, `sys_openat` - File access
   - `sys_connect`, `sys_accept` - Network connections
   - `sys_ptrace` - Process debugging/injection
   - `do_init_module` - Kernel module loading

2. **LSM (Linux Security Module) Integration**
   - BPF LSM hooks (Linux 5.7+)
   - Mandatory Access Control

3. **Netfilter Hooks**
   - Packet filtering and inspection
   - Connection tracking

**User-Space Daemon:**
- **Type**: systemd service
- **Communication**: BPF maps, perf ring buffers
- **Language**: Rust/Go

**Audit Integration:**
- **auditd** integration for comprehensive logging
- **inotify/fanotify** for file system monitoring

---

### macOS Agent

**Kernel Extension (Legacy):**
- **Framework**: I/O Kit
- **Type**: KEXT (deprecated, limited to older macOS)

**Endpoint Security Framework (Modern - macOS 10.15+):**
- **Framework**: EndpointSecurity.framework
- **Language**: Swift/Objective-C/C++
- **Approach**: User-space with kernel-level visibility (no KEXT required)

**Key Components:**

1. **ES Client**
   ```objc
   // Event subscriptions
   ES_EVENT_TYPE_AUTH_EXEC       // Process execution (auth)
   ES_EVENT_TYPE_NOTIFY_EXEC     // Process execution (notify)
   ES_EVENT_TYPE_AUTH_OPEN       // File open (auth)
   ES_EVENT_TYPE_NOTIFY_WRITE    // File write
   ES_EVENT_TYPE_AUTH_SIGNAL     // Signal delivery
   ES_EVENT_TYPE_NOTIFY_FORK     // Process fork
   ```

2. **Network Extension**
   - Content Filter provider
   - DNS proxy
   - Packet tunnel provider

3. **System Extension**
   - Driver extension (DriverKit)
   - Network extension
   - Endpoint security extension

**User-Space Daemon:**
- **Type**: Launch Daemon
- **Entitlements**: com.apple.developer.endpoint-security.client
- **Language**: Swift/C++

---

## Event Collection

### Event Types

#### 1. Process Events
```protobuf
message ProcessEvent {
  uint64 timestamp = 1;
  uint64 process_id = 2;
  uint64 parent_process_id = 3;
  string process_name = 4;
  string command_line = 5;
  string executable_path = 6;
  string executable_hash_sha256 = 7;
  string user = 8;
  string integrity_level = 9;  // Windows
  repeated string loaded_modules = 10;
  ProcessAction action = 11;  // CREATE, TERMINATE, INJECT

  // Enrichment
  bool signed = 12;
  string signer = 13;
  string company = 14;
  string version = 15;
}
```

#### 2. File Events
```protobuf
message FileEvent {
  uint64 timestamp = 1;
  uint64 process_id = 2;
  string process_name = 3;
  string file_path = 4;
  string file_hash_sha256 = 5;
  FileAction action = 6;  // CREATE, READ, WRITE, DELETE, RENAME
  uint64 bytes_transferred = 7;

  // File metadata
  uint64 file_size = 8;
  string file_type = 9;
  string file_extension = 10;
  bool hidden = 11;
  bool system = 12;
}
```

#### 3. Network Events
```protobuf
message NetworkEvent {
  uint64 timestamp = 1;
  uint64 process_id = 2;
  string process_name = 3;
  NetworkAction action = 4;  // CONNECT, LISTEN, SEND, RECEIVE

  string local_ip = 5;
  uint32 local_port = 6;
  string remote_ip = 7;
  uint32 remote_port = 8;
  string protocol = 9;  // TCP, UDP, ICMP

  uint64 bytes_sent = 10;
  uint64 bytes_received = 11;

  // DNS
  string dns_query = 12;
  repeated string dns_response = 13;

  // TLS
  string tls_sni = 14;
  string tls_version = 15;
  repeated string certificate_chain = 16;
}
```

#### 4. Registry Events (Windows)
```protobuf
message RegistryEvent {
  uint64 timestamp = 1;
  uint64 process_id = 2;
  string process_name = 3;
  string registry_path = 4;
  RegistryAction action = 5;  // CREATE, SET, DELETE, RENAME
  string value_name = 6;
  string value_data = 7;
  string value_type = 8;  // REG_SZ, REG_DWORD, etc.
}
```

#### 5. Authentication Events
```protobuf
message AuthEvent {
  uint64 timestamp = 1;
  AuthAction action = 2;  // LOGIN, LOGOUT, LOCK, UNLOCK, FAILED_LOGIN
  string username = 3;
  string domain = 4;
  string logon_type = 5;  // Interactive, Network, Service, etc.
  string source_ip = 6;
  bool success = 7;
  string failure_reason = 8;
}
```

### Event Filtering

**Local Filtering Rules:**
- Whitelist known-good processes (e.g., system processes)
- Sample high-volume events (e.g., file reads)
- Prioritize security-relevant events
- Reduce bandwidth and storage costs

```yaml
filter_rules:
  # Whitelist trusted processes
  - type: process
    action: exclude
    conditions:
      - path: "C:\\Windows\\System32\\svchost.exe"
        signed: true
        signer: "Microsoft Corporation"

  # Sample high-volume file reads
  - type: file
    action: sample
    sample_rate: 0.1  # 10%
    conditions:
      - action: READ

  # Always collect security-critical events
  - type: process
    action: include
    priority: high
    conditions:
      - name: ["powershell.exe", "cmd.exe", "bash", "sh"]
      - command_line_contains: ["Invoke-", "wget", "curl", "certutil"]
```

---

## Detection Engine

### 1. Signature-Based Detection

**YARA Rules:**
```yara
rule Ransomware_Generic {
  meta:
    description = "Generic ransomware behavior"
    severity = "critical"

  strings:
    $s1 = "encrypt" nocase
    $s2 = "ransom" nocase
    $s3 = ".locked" nocase
    $ext1 = ".crypt"
    $ext2 = ".encrypted"

  condition:
    (2 of ($s*)) or (any of ($ext*))
}
```

**Hash Matching:**
- SHA-256 hash database of known malware
- Fuzzy hashing (ssdeep) for variant detection
- Import hash (imphash) for packer identification

### 2. Behavioral Detection

**Rule Engine:**
```yaml
rules:
  - id: "lateral_movement_psexec"
    name: "Lateral Movement via PSExec"
    severity: high
    mitre_attack: ["T1021.002"]

    conditions:
      - event_type: process
      - process_name: "psexec.exe"
      - network_connection: true
      - remote_admin_share: true

    aggregation:
      group_by: [source_host, destination_host]
      timeframe: 5m
      count: ">= 1"

    actions:
      - alert
      - isolate_host
      - kill_process

  - id: "credential_dumping_lsass"
    name: "LSASS Memory Access (Credential Dumping)"
    severity: critical
    mitre_attack: ["T1003.001"]

    conditions:
      - event_type: process
      - target_process: "lsass.exe"
      - access_rights: "PROCESS_VM_READ"
      - source_process_not_in: ["svchost.exe", "csrss.exe"]

    actions:
      - alert
      - terminate_process
      - collect_memory_dump

  - id: "persistence_registry_run"
    name: "Persistence via Registry Run Key"
    severity: medium
    mitre_attack: ["T1547.001"]

    conditions:
      - event_type: registry
      - action: SET_VALUE
      - path_contains: "\\CurrentVersion\\Run"
      - value_not_signed: true

    actions:
      - alert
      - quarantine_file
      - delete_registry_value
```

### 3. Machine Learning Models

**Model Types:**

1. **Random Forest - Malware Classification**
   - Features: PE headers, imports, strings, entropy
   - Training: Labeled malware corpus
   - Output: Benign/Malware probability

2. **LSTM - Command Line Anomaly**
   - Features: Command line sequences, argument patterns
   - Training: Baseline normal commands
   - Output: Anomaly score

3. **Isolation Forest - Behavioral Anomaly**
   - Features: Process behavior, network patterns, file access
   - Training: Unsupervised on normal activity
   - Output: Outlier score

**Model Deployment:**
- ONNX Runtime for cross-platform inference
- Models deployed to agents (10-50MB)
- Periodic model updates from cloud
- A/B testing framework

---

## Response Actions

### Local Actions (Agent-Executed)

1. **Process Control**
   - `TerminateProcess()` - Kill malicious process
   - `SuspendProcess()` - Pause for investigation
   - `SetProcessMitigations()` - Apply hardening

2. **File Operations**
   - Quarantine to secure vault (encrypted, isolated)
   - Delete malicious file
   - Restore from quarantine

3. **Network Control**
   - Block outbound connections
   - Drop packets to C2 servers
   - Full host isolation (network cut)

4. **Registry Operations**
   - Delete malicious registry keys
   - Restore to known-good state
   - Prevent persistence mechanisms

### Remote Actions (Cloud-Initiated)

1. **Investigation**
   - Live response session
   - Memory dump collection
   - File retrieval
   - Screenshot capture

2. **Advanced Remediation**
   - Script execution (PowerShell, bash)
   - Software deployment
   - Configuration changes

---

## Communication Protocol

### Agent-to-Cloud

**Transport:**
- TLS 1.3 encrypted channel
- Certificate pinning
- Mutual TLS (optional)

**Protocols:**
- gRPC for command/control
- Protocol Buffers for event serialization
- WebSocket for real-time streaming

**Event Streaming:**
```protobuf
service AgentService {
  // Stream events to cloud
  rpc StreamEvents(stream Event) returns (StreamResponse);

  // Receive commands from cloud
  rpc ReceiveCommands(AgentInfo) returns (stream Command);

  // Heartbeat
  rpc Heartbeat(HeartbeatRequest) returns (HeartbeatResponse);

  // Configuration updates
  rpc GetConfiguration(ConfigRequest) returns (Configuration);
}
```

**Offline Mode:**
- Local event buffer (max 10GB)
- Automatic sync when connectivity restored
- Critical alerts queued with priority

---

## Performance Optimization

### CPU Optimization
- Event filtering at kernel level
- Lock-free queues for event passing
- Async I/O for non-blocking operations
- CPU affinity for dedicated cores

### Memory Optimization
- Ring buffers for event storage
- Memory-mapped files for large data
- Zero-copy techniques
- Garbage collection tuning (Rust/Go)

### Network Optimization
- Event batching (100-1000 events/batch)
- Compression (Zstandard, LZ4)
- Adaptive sampling based on bandwidth
- Edge caching for configurations

### Disk I/O Optimization
- Append-only writes
- Async fsync for durability
- Minimal disk footprint (<500MB)
- Automatic log rotation

---

## Security Hardening

### Tamper Protection

1. **Process Protection**
   - Protected process (Windows)
   - SELinux policies (Linux)
   - System Integrity Protection (macOS)

2. **Code Integrity**
   - Signed binaries
   - Runtime integrity checks
   - Anti-debugging techniques

3. **Self-Defense**
   - Prevent termination
   - Prevent service stop
   - Prevent driver unload
   - Monitor agent files for modification

### Secure Storage

- Encrypted local cache (AES-256)
- Secure key storage (Keychain, DPAPI, keyring)
- Quarantine vault encryption
- Secure deletion (overwrite)

---

## Testing Strategy

### Unit Tests
- Component-level testing
- Mock kernel events
- Test detection rules
- Performance benchmarks

### Integration Tests
- End-to-end event flow
- Cloud communication
- Response action execution
- Cross-platform compatibility

### Security Tests
- Penetration testing
- Fuzzing (AFL, libFuzzer)
- Anti-evasion testing
- Tamper resistance testing

### Performance Tests
- CPU/memory profiling
- Stress testing (millions of events)
- Network latency testing
- Boot time impact

---

## Deployment

### Installation

**Windows:**
```powershell
# MSI installer with silent mode
msiexec /i FalconAgent.msi /qn CID=<customer_id>

# Or PowerShell script
Install-FalconAgent -CustomerId <id> -Cloud <region>
```

**Linux:**
```bash
# Debian/Ubuntu
sudo dpkg -i falcon-agent.deb
sudo systemctl start falcon-agent

# RHEL/CentOS
sudo rpm -ivh falcon-agent.rpm
sudo systemctl start falcon-agent
```

**macOS:**
```bash
# PKG installer
sudo installer -pkg FalconAgent.pkg -target /

# Or via MDM (Jamf, Intune)
```

### Uninstallation

- Requires maintenance token for security
- Optional telemetry upload before removal
- Clean uninstall (no residual files)

---

## Monitoring & Diagnostics

### Agent Health Metrics

- CPU/Memory usage
- Event queue depth
- Network connectivity status
- Last heartbeat timestamp
- Error rates
- Detection statistics

### Logging

```json
{
  "level": "INFO",
  "timestamp": "2025-01-15T10:30:00Z",
  "component": "detection_engine",
  "message": "Rule matched: lateral_movement_psexec",
  "metadata": {
    "rule_id": "lateral_movement_psexec",
    "process_id": 1234,
    "severity": "high"
  }
}
```

### Troubleshooting

- Debug mode for verbose logging
- Network diagnostics (connectivity tests)
- Event trace collection
- Performance profiling mode

---

## Future Enhancements

### Phase 1
- Container runtime monitoring (Docker, containerd)
- Kubernetes node agent
- IoT/embedded device support

### Phase 2
- User behavior analytics (UBA)
- Deception technology (honeytokens)
- Autonomous response (self-learning)

### Phase 3
- Quantum-safe cryptography
- Hardware-backed security (TPM, SGX)
- Zero-knowledge telemetry
