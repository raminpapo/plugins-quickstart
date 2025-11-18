# Keywords Index for requirements.txt

## A

### ASGI
**Description**: Asynchronous Server Gateway Interface standard that Quart framework is built upon, enabling async Python web applications.
**Links**: [requirements.txt_docs.md#what-is-quart](requirements.txt_docs.md#what-is-quart)

### Async/Await
**Description**: Python asynchronous programming syntax supported by Quart framework for non-blocking I/O operations.
**Links**: [requirements.txt_docs.md#key-features](requirements.txt_docs.md#key-features), [requirements.txt_docs.md#why-quart-for-this-plugin](requirements.txt_docs.md#why-quart-for-this-plugin)

---

## C

### CORS
**Description**: Cross-Origin Resource Sharing security mechanism enabled by quart-cors package allowing ChatGPT to call plugin API.
**Links**: [requirements.txt_docs.md#what-is-cors](requirements.txt_docs.md#what-is-cors), [requirements.txt_docs.md#why-needed-for-chatgpt-plugin](requirements.txt_docs.md#why-needed-for-chatgpt-plugin)

---

## D

### Dependency Tree
**Description**: Hierarchical structure showing quart and quart-cors plus ~10 transitive dependencies totaling 5-10 MB.
**Links**: [requirements.txt_docs.md#dependency-tree](requirements.txt_docs.md#dependency-tree)

### Dependencies
**Description**: External Python packages required for project: quart (web framework) and quart-cors (CORS support).
**Links**: [requirements.txt_docs.md#high-level-overview](requirements.txt_docs.md#high-level-overview)

---

## H

### Hash Verification
**Description**: Cryptographic integrity checking for packages; missing from requirements file, creating supply chain security risk.
**Links**: [requirements.txt_docs.md#no-hash-verification-medium](requirements.txt_docs.md#no-hash-verification-medium), [requirements.txt_docs.md#mitigations](requirements.txt_docs.md#mitigations)

### Hypercorn
**Description**: ASGI server recommended for production deployment of Quart applications; transitive dependency.
**Links**: [requirements.txt_docs.md#dependencies-transitive---installed-automatically](requirements.txt_docs.md#dependencies-transitive---installed-automatically)

---

## P

### Package Manager
**Description**: pip tool used to install Python dependencies from requirements.txt file via 'pip install -r requirements.txt'.
**Links**: [requirements.txt_docs.md#usage](requirements.txt_docs.md#usage), [requirements.txt_docs.md#basic-installation](requirements.txt_docs.md#basic-installation)

### pip
**Description**: Python package installer reading requirements.txt to install quart and quart-cors dependencies.
**Links**: [requirements.txt_docs.md#format](requirements.txt_docs.md#format), [requirements.txt_docs.md#installation-and-usage](requirements.txt_docs.md#installation-and-usage)

### pip-audit
**Description**: Security auditing tool for checking known vulnerabilities in Python dependencies.
**Links**: [requirements.txt_docs.md#security-audit](requirements.txt_docs.md#security-audit), [requirements.txt_docs.md#mitigations](requirements.txt_docs.md#mitigations)

### pip-tools
**Description**: Dependency management toolset for pinning versions and generating requirement hashes.
**Links**: [requirements.txt_docs.md#pip-tools](requirements.txt_docs.md#pip-tools)

---

## Q

### quart
**Description**: Async Python web framework (Flask-like API) providing server foundation for TODO plugin; first dependency in requirements.txt.
**Links**: [requirements.txt_docs.md#line-1-quart](requirements.txt_docs.md#line-1-quart), [requirements.txt_docs.md#what-is-quart](requirements.txt_docs.md#what-is-quart)

### quart-cors
**Description**: Quart extension enabling CORS headers allowing ChatGPT origin to access plugin endpoints; second dependency in requirements.txt.
**Links**: [requirements.txt_docs.md#line-2-quart-cors](requirements.txt_docs.md#line-2-quart-cors), [requirements.txt_docs.md#why-needed-for-chatgpt-plugin](requirements.txt_docs.md#why-needed-for-chatgpt-plugin)

---

## R

### requirements.txt
**Description**: Standard Python convention file specifying project dependencies for reproducible pip installation.
**Links**: [requirements.txt_docs.md#high-level-overview](requirements.txt_docs.md#high-level-overview)

### Reproducibility
**Description**: Ability to recreate identical environment; compromised by unpinned version specifications.
**Links**: [requirements.txt_docs.md#unpinned-versions-high](requirements.txt_docs.md#unpinned-versions-high), [requirements.txt_docs.md#version-management](requirements.txt_docs.md#version-management)

---

## S

### Security Audit
**Description**: Vulnerability scanning process using tools like safety or pip-audit; not performed due to unpinned versions.
**Links**: [requirements.txt_docs.md#security-audit](requirements.txt_docs.md#security-audit), [requirements.txt_docs.md#security](requirements.txt_docs.md#security)

### Supply Chain Security
**Description**: Protection against malicious packages in dependency chain; weakened by lack of hash verification.
**Links**: [requirements.txt_docs.md#supply-chain-security](requirements.txt_docs.md#supply-chain-security), [requirements.txt_docs.md#no-hash-verification-medium](requirements.txt_docs.md#no-hash-verification-medium)

---

## T

### Transitive Dependencies
**Description**: Indirect package requirements installed automatically; includes aiofiles, blinker, click, hypercorn, werkzeug, jinja2, etc.
**Links**: [requirements.txt_docs.md#dependencies-transitive---installed-automatically](requirements.txt_docs.md#dependencies-transitive---installed-automatically)

---

## U

### Unpinned Versions
**Description**: Security vulnerability where no specific version numbers specified, allowing installation of any release including vulnerable ones.
**Links**: [requirements.txt_docs.md#version-pinning-issue](requirements.txt_docs.md#version-pinning-issue), [requirements.txt_docs.md#unpinned-versions-high](requirements.txt_docs.md#unpinned-versions-high)

---

## V

### Version Pinning
**Description**: Practice of specifying exact package versions (e.g., quart==0.19.4) for reproducibility; currently missing.
**Links**: [requirements.txt_docs.md#version-pinning-issue](requirements.txt_docs.md#version-pinning-issue), [requirements.txt_docs.md#best-practices](requirements.txt_docs.md#best-practices)

### Virtual Environment
**Description**: Isolated Python environment for project dependencies; recommended setup using 'python3 -m venv venv'.
**Links**: [requirements.txt_docs.md#virtual-environment-recommended](requirements.txt_docs.md#virtual-environment-recommended)

---

## W

### Web Framework
**Description**: Software providing foundation for web application development; Quart chosen for async capabilities.
**Links**: [requirements.txt_docs.md#type](requirements.txt_docs.md#type), [requirements.txt_docs.md#alternative-frameworks](requirements.txt_docs.md#alternative-frameworks)

---

## Total Keywords

**Count**: 22 keywords across 11 alphabetical categories

**Categories**: A(2), C(1), D(2), H(2), P(4), Q(2), R(2), S(2), T(1), U(1), V(2), W(1)

---

**Index Generation Details:**
- Source File: requirements.txt
- Generated: 2025-11-18
- Repository: plugins-quickstart
- Commit: 0763ac2bc52f45f3c09f71f6c1a7890b75277dc5
