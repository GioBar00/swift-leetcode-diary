# swift-leetcode-diary: notes for coding agents

Read by Claude Code (through CLAUDE.md), Codex and Antigravity.
Specifications: `docs/specs/`.

Tech stack: Swift 6.0+, Swift Package Manager (SPM), Apple Swift Testing Library, Apple swift-argument-parser
Workspace Structure:
  - CLI/: Executable CLI parser and subcommand definitions (leetswift CLI)
  - Sources/leetcodes/: Shared protocols, data structures, and core challenge folders (golden reference: two-sum)
  - Tests/leetcodesTests/: Parameterized unit tests (Swift Testing) and test data inputs (input_large.txt)
Domain: local Swift environment for writing, testing, and benchmarking LeetCode solutions.
Conventions:
  - Namespace structures: namespaces use `public enum <CamelCaseName>: LeetCodeChallenge` pattern.
  - Test runner:subprocess-spawning streaming test runner filtered via PascalCase name matching.
  - Benchmarking: warmups (500 dry runs), absolute physical footprint tracking (mach phys_footprint or Linux VmRSS), continuous clock durations, ASCII charts.
  - Compiler warning prevention: Package.swift dynamically scans and excludes resources (.md, .json, .txt) from compilation targets.
