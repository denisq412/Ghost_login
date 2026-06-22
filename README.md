# GHOSTLOGIN Framework

## Overview
GHOSTLOGIN is an automated, Bash-based post-exploitation framework designed for Linux environments. It streamlines the post-compromise workflow through a highly structured, modular execution path, demonstrating automated system administration and security testing concepts.

## Core Architecture & Features
* **Dynamic Payload Generation:** To ensure operational security and portability, all binary files and graphical payloads are generated dynamically within the script at runtime. The framework does not rely on static external files or hardcoded local machine references.
* **Controlled Execution Flow:** The core logic is strictly organized into a 6-phase operational structure. This modularity ensures that the script's actions are predictable, trackable, and easy to evaluate.

## Operational Phases
* **Phase 1: Environment Validation & Setup:** Validates administrative privileges and verifies required system dependencies (`nmap` and `hydra`), automatically installing them if missing and establishing a secure workspace directory.
* **Phase 2: Target Scope Configuration:** Configures the target scope through strict input validation, supporting single IPs, CIDR blocks, and IP ranges while rejecting invalid octets and subnet masks.
* **Phase 3: Network Service Discovery:** Executes a stealth SYN scan via Nmap to discover active hosts with open SSH services on Port 22, generating a target state file for subsequent phases.
* **Phase 4: Credential Strategy Selection:** Establishes the credential strategy by allowing the selection of built-in dynamic dictionaries or custom, user-provided wordlists with full path verification.
* **Phase 5: Automated Authentication Testing:** Initiates automated sequential brute-force testing against the discovered targets, logging both successful and failed authentication attempts into a credential report.
* **Phase 6: Remote Execution & Environmental Cleanup:** Establishes remote SSH connections using validated credentials to dynamically generate and deliver a graphical proof-of-concept alert, followed by compiling a final execution audit and triggering an automated workspace cleanup.

## Environment & Testing
This framework was developed and tested within a bridged Kali Linux virtual environment to accurately simulate real network node interactions. It is designed to be easily deployed for review or executed in controlled, authorized environments.

## Disclaimer
This script was developed for educational purposes, security research, and academic evaluation. It is intended to demonstrate post-exploitation logic and should only be used on systems where you have explicit permission to operate.
