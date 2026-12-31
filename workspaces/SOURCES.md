# Sources & methodology — DevForge Archify Workspace

- Repository: https://github.com/IamLongLou/DevForge_Lou
- Branch: main
- Source tree snapshot: 4e95a437e013cf75657bfa439f6dde8f6375b137
- Workspace root: .archify/
- Referenced method: .junie/skills/archify/SKILL.md and its repository-authoring, authoring-defaults and delivery-contract references.

## Evidence sources
- Repository map: projects/README.md, .gitmodules, .github/workflows/, .junie/skills/README.md, docs/, profile/.
- ARTEX: projects/He-thong-kiem-thu-lo-hong-bang-AI/README.md; docs/ARCHITECTURE.md; docs/OPS.md; SECURITY.md; db/schema.sql; docker-compose.yml.
- IRAS: projects/information-research-analysis/README.md; website-access-compatibility.md.
- Software Factory: projects/software-factory/README.md; MultiAiChat DEV/RELEASE docs/ARCHITECTURE.md and PROJECT_STATE.md; junie-mcp-broker/README.md; tai_lieu/headless-qa-system.md; root .github/workflows/headless-qa.yml.
- Open Science: projects/open-science/README.md.
- X01: projects/X01/README.md; Happynewyear2027/README.md; ProjectPy/README.md; TEST_xmas-tree/README.md; FlowerForGV/README.md.

## Interpretation rules
1. Implemented vs planned: architecture only described in design docs is labelled proposed/design; no operational claim without source/test evidence.
2. Project boundaries: projects keep their own runtime and lifecycle. Similar naming does not prove shared runtime.
3. Submodule boundary: projects/worldmonitor is a Git submodule/gitlink. The parent tree stores only a pinned commit, so this workspace does not claim complete internal-source analysis.
4. FlowerForGV privacy scope: only a generic high-level description is included; personal/private material is not inferred or reproduced.
5. Skills counts are file counts, not deduplicated Skill-name counts. MultiAiChat includes .agents and .junie copies.
6. No application was launched, no CI workflow or tests were run, and Archify CLI finalization was not performed. The Archify runtime is not included in this repository.

## Workspace pages
- index.html — DevForge top-level map.
- projects/artex/index.html — ARTEX deep architecture.
- projects/iras/index.html — IRAS proposed architecture.
- projects/software-factory/index.html — Software Factory overview.
- projects/software-factory/multiaichat.html — MultiAiChat architecture.
- projects/software-factory/broker.html — Junie MCP Broker PoC.
- projects/software-factory/qa.html — Headless QA.
- projects/open-science/index.html — Open Science design.
- projects/x01/index.html — X01 and generic FlowerForGV summary.
- skills/index.html — Skills catalog and governance map.
