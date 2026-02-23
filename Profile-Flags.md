This page provides a quick overview of each tool profile available. 
Each category groups related tools for specific security, analysis, or automation tasks.

- Use `--profile full` for the complete arsenal 
- Uses default for the recommended set, if none specified.

**Example usage**:
`hexstrike-env/bin/python3 hexstrike_mcp.py --profile web_fuzz recon`

# Special Profiles
> Used to register tools for a specific workflow.

## `compact`
**Essential gateway tools only.**
> Compact mode for task classification and execution without registering all tools.

## `api_audit`
**Comprehensive API security audit.**
> Uses API fuzzing and scanning tools internally to assess endpoints and schemas.


# Regular Profiles

## `stego_analysis`
**Steganography analysis tools.**
Analyze hidden data in media files (e.g., Steghide).

## `metadata_extract`
**Metadata extraction tools.**
Extract metadata from files (e.g., ExifTool).

## `crypto_attack`
**Cryptographic attack utilities.**
Perform crypto-related attacks (e.g., HashPump).

## `file_carving`
**File carving and data recovery.**
Recover files from raw data (e.g., Foremost).

## `api_fuzz`
**API fuzzing and endpoint discovery.**
Fuzz APIs and discover endpoints with intelligent parameter discovery.

## `api_scan`
**API scanning and analysis.**
Scan GraphQL, analyze JWTs, and inspect API schemas.

## `binary_debug`
**Binary debugging tools.**
Debug binaries using tools like GDB and Radare2.

## `gadget_search`
**ROP gadget discovery.**
Find and analyze gadgets with ROPgadget, OneGadget, and Ropper.

## `binary_analysis`
**Binary analysis suite.**
Analyze binaries with Binwalk, Checksec, xxd, Strings, Objdump, Ghidra, Libc tools, and Angr.

## `credential_harvest`
**Credential harvesting and poisoning.**
Capture credentials and perform network poisoning (e.g., Responder).

## `memory_forensics`
**Memory forensics analysis.**
Analyze memory dumps with Volatility and Volatility3.

## `password_cracking`
**Password cracking tools.**
Brute-force and crack hashes with Hydra, John, and Hashcat.

## `smb_enum`
**SMB and network share enumeration.**
Enumerate SMB shares with Enum4linux, NetExec, SMBMap, NBTSCan, and RPCClient.

## `recon`
**Reconnaissance and subdomain discovery.**
Discover subdomains with Amass, Subfinder, and AutoRecon.

## `net_scan`
**Network scanning and enumeration.**
Scan networks with Nmap, ARP-Scan, Masscan, and Rustscan.

## `net_lookup`
**Network information lookups.**
Perform WHOIS lookups.

## `recon_bot`
**Recon automation bot.**
Automated recon workflows (e.g., BBot).

## `web_fuzz`
**Web content discovery and fuzzing.**
Fuzz and discover web content with Dirb, FFuf, Dirsearch, Gobuster, Feroxbuster, DotDotPwn, and Wfuzz.

## `web_crawl`
**Web crawling and spidering.**
Crawl websites with Katana and Hakrawler.

## `web_scan`
**Web vulnerability scanning.**
Scan web apps with Nikto, WPScan, SQLMap, Jaeles, Dalfox, ZAP, Burp Suite, and XSSer.

## `web_probe`
**Web probing and tech detection.**
Probe targets and detect technologies with httpx.

## `vuln_scan`
**Vulnerability scanning.**
Run vulnerability scans with Nuclei.

## `exploit_framework`
**Exploitation frameworks.**
Automated exploitation tools like Metasploit, MSFVenom, Pwntools, and Pwninit.

## `url_recon`
**URL discovery and reconnaissance.**
Find URLs from sources like Gau and Waybackurls.

## `param_discovery`
**Parameter discovery and fuzzing.**
Find parameters with Arjun, ParamSpider, and x8.

## `param_fuzz`
**Query string parameter replacement.**
Replace and mutate query parameters with qsreplace.

## `data_processing`
**Data processing and unique filtering.**
Filter and deduplicate lines with anew.

## `url_filter`
**URL filtering and deduplication.**
Filter and clean URL lists with uro.

## `web_framework`
**Web testing frameworks.**
Web testing via HTTP Framework and Browser Agent tools.

## `waf_detect`
**WAF detection and fingerprinting.**
Detect WAFs with wafw00f.

## `dns_enum`
**DNS enumeration and takeover detection.**
Enumerate DNS with Fierce and DNSenum.

## `error_handling`
**Error handling and reliability tools.**
Collect error stats and test recovery behavior.

## `cloud_audit`
**Cloud assessment and auditing.**
Audit cloud environments with Prowler and Scout Suite.

## `cloud_visual`
**Cloud visualization and mapping.**
Map cloud infrastructure with CloudMapper.

## `cloud_exploit`
**Cloud exploitation and simulation.**
Simulate attacks with Pacu.

## `k8s_scan`
**Kubernetes scanning and testing.**
Scan clusters with kube-hunter and kube-bench.

## `iac_scan`
**Infrastructure-as-code security scanning.**
Scan IaC with Checkov and Terrascan.

## `container_scan`
**Container vulnerability assessment.**
Scan containers with Trivy, Docker Bench, and Clair.

## `runtime_monitor`
**Runtime monitoring and anomaly detection.**
Monitor runtime behavior with Falco.

## `db_query`
**Database querying and interaction.**
Interact with MySQL, SQLite, and PostgreSQL.

## `python_env`
**Python environment interaction.**
Execute and manage Python environment tooling.

## `file_payload`
**File operations and payload generation.**
File ops plus AI-powered payload generation.

## `wordlist`
**Wordlist management tools.**
Manage and serve wordlists.

## `bug_bounty`
**Bug bounty recon workflows.**
Recon automation focused on bug bounty use cases.

## `ai_payload`
**AI-powered payload generation.**
Generate and test payloads using AI helpers.

## `ai_assist`
**Intelligent decision and tool selection.**
AI-driven tool selection and task guidance.

## `vuln_intel`
**Vulnerability intelligence gathering.**
Gather and analyze vulnerability intelligence.

# System Profiles

## `visual`
**Visual output and reporting.**
Generate visual reports and output.

## `monitoring`
**System monitoring tools.**
Monitor system metrics and status.

## `process_management`
**Process management tools.**
Manage and inspect running processes.