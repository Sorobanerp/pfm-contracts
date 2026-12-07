# Changelog — `pfm-contracts`

Todas as alterações notáveis neste repositório são documentadas neste arquivo seguindo o padrão [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/) e versionamento semântico [SemVer 2.0.0](https://semver.org/lang/pt-BR/).

---

## [Unreleased]

---

## [2.0.0] - 2026-12-06

### Breaking Changes
- **Domínio Single-Owner (PF / PJ):** Removidos completamente contratos, RPCs, schemas OpenAPI e enums de família, membros e convites (`FamilyRole`, `FamilyMember`, `InviteFamilyMember`, `ListFamilyMembers`, `RemoveFamilyMember`, `spending_allowance`, `invitation_token`, `max_members`).
- Consolidado `UserProfile` e `TenantSummary` com `AccountHolderType` (`PF` | `PJ`), `owner_user_id`, `document_hash`, `display_name`, `plan` (`FREE`, `INDIVIDUAL_PRO`, `BUSINESS_PJ`) e `status` (incluindo `CRYPTO_SHREDDED`).

---

## [0.2.0] - 2026-11-20

### Added
- Contratos `TenantAdminService` (`US-12`) e `UserProfileService` (`US-13`) adicionados em `proto/` e `openapi/`.

### Changed
- Alinhamento com a arquitetura **PFM Core Banking V3.0 (Production-Ready FinOps & Multi-Cloud)**.

### Security
- Aplicação estrita de políticas Zero-Trust (OIDC sem chaves estáticas, Trivy/Semgrep/Gitleaks gates e isolamento por tenant).

### Infrastructure
- Governança de compatibilidade de schema e validação de Conventional Commits.

---

## [0.1.0] - 2026-11-15

### Added
- Estrutura inicial do repositório `pfm-contracts`, pipelines GitHub Actions e integração ao ecossistema Gitflow `Sorobanerp`.
