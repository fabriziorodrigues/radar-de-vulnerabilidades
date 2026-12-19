# Radar das Vulnerabilidades | 19 de dezembro de 2026

## Resumo executivo

Mitel MiCollab merece revisão imediata se estiver exposto a redes não confiáveis: o fabricante confirmou exploração e o catálogo KEV ganhou oito entradas do boletim Mitel. Acronis Backup para cPanel e WHM ganhou duas. HAProxy e Node.js têm correções disponíveis para os ramos afetados.

[Dados públicos v1](https://github.com/fabriziorodrigues/radar-de-vulnerabilidades/blob/main/dados/2026-12-19-radar-de-vulnerabilidades.json)

## Prioridades práticas

| Produto | Identificador | Ação |
|---|---|---|
| MiCollab e MiVB SVI | CVE-2026-146868 | Atualize pelo canal Mitel e avalie endurecimento KB000129466; as medidas podem impactar o serviço. |
| MiCollab | CVE-2026-146888 | Atualize pelo canal Mitel e avalie endurecimento KB000129466; as medidas podem impactar o serviço. |
| Acronis Backup plugin para cPanel & WHM (Linux) | CVE-2026-152070 | Confirme a extensão e a versão, aplique a correção indicada e revise alterações inesperadas nos planos de proteção. |
| Acronis Backup plugin para cPanel & WHM (Linux) | CVE-2026-152079 | Confirme a extensão e a versão, aplique a correção indicada e revise alterações inesperadas nos planos de proteção. |
| Node.js 26.x | CVE-2026-143945 | Reconstrua e implante a aplicação com o runtime corrigido e confira a versão em execução. |
| HAProxy Community Edition e linhas relacionadas | CVE-2026-155440 | Confira ramo e edição, aplique atualização correspondente e valide disponibilidade após o rollout. |

## Detalhes e decisão por tecnologia

### MiCollab e MiVB SVI — CVE-2026-146868

Vulnerabilidade de segurança no produto Mitel. O fornecedor confirmou exploração ativa deste identificador. Priorize instalações no escopo acessíveis de redes não confiáveis. Consulte a matriz Mitel; as versões fora de suporte não são avaliadas no boletim.

**Correção:** MiCollab 10.3 HF1 (10.3.0.105) ou posterior; MiVB SVI R2.1.0.9-6 ou posterior.

**CVSS:** 9.9 (v3.1; Mitel (boletim)); **EPSS:** indisponível; **KEV:** incluída 2026-12-18, prazo federal dos EUA 2026-12-21.

[Mitel](https://www.mitel.com/support/security-advisories/mitel-product-security-advisory-misa-2026-0015) [CVE Program / CNA](https://www.cve.org/CVERecord?id=CVE-2026-146868) [NIST NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-146868) [CISA](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)

### MiCollab — CVE-2026-146888

Vulnerabilidade de segurança no produto Mitel. O fornecedor confirmou exploração ativa deste identificador. Priorize instalações no escopo acessíveis de redes não confiáveis. Consulte a matriz Mitel; as versões fora de suporte não são avaliadas no boletim.

**Correção:** MiCollab 10.3 HF1 (10.3.0.105) ou posterior.

**CVSS:** 9.0 (v3.1; Mitel (boletim)); **EPSS:** indisponível; **KEV:** incluída 2026-12-18, prazo federal dos EUA 2026-12-21.

[Mitel](https://www.mitel.com/support/security-advisories/mitel-product-security-advisory-misa-2026-0015) [CVE Program / CNA](https://www.cve.org/CVERecord?id=CVE-2026-146888) [NIST NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-146888) [CISA](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)

### Acronis Backup plugin para cPanel & WHM (Linux) — CVE-2026-152070

Falha que pode ampliar privilégios no componente. A Acronis informa exploração direcionada. O boletim abrange a extensão de hospedagem Linux indicada, não todos os produtos Acronis.

**Correção:** 1.9.3.1039 (HF5); para 1.9.4 consulte a orientação de retorno de ramo do fornecedor.

**CVSS:** 8.8 (v3.0; Acronis (CNA)); **EPSS:** 0.140% (2026-12-18); **KEV:** incluída 2026-12-18, prazo federal dos EUA 2027-01-01.

[Acronis](https://security-advisory.acronis.com/UPD-2612-a721-d5bc) [CVE Program / CNA](https://www.cve.org/CVERecord?id=CVE-2026-152070) [NIST NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-152070) [CISA](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)

### Acronis Backup plugin para cPanel & WHM (Linux) — CVE-2026-152079

Falha que pode ampliar privilégios no componente. A Acronis informa exploração direcionada. O boletim abrange a extensão de hospedagem Linux indicada, não todos os produtos Acronis.

**Correção:** 1.9.3.1039 (HF5); para 1.9.4 consulte a orientação de retorno de ramo do fornecedor.

**CVSS:** 8.8 (v3.0; Acronis (CNA)); **EPSS:** 0.818% (2026-12-18); **KEV:** incluída 2026-12-18, prazo federal dos EUA 2027-01-01.

[Acronis](https://security-advisory.acronis.com/UPD-2612-a721-d5bc) [CVE Program / CNA](https://www.cve.org/CVERecord?id=CVE-2026-152079) [NIST NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-152079) [CISA](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)

### Node.js 26.x — CVE-2026-143945

Falha crítica segundo o projeto, que pode causar indisponibilidade ou comprometer a execução no servidor. O projeto confirma que Node.js 22 e 24 não são afetados por esta CVE. Certifique-se da versão em execução, inclusive nas imagens.

**Correção:** 26.15.1 ou superior.

**CVSS:** 9.8 (v3.0; Node.js (CNA)); **EPSS:** 1.224% (2026-12-18); **KEV:** não localizada no catálogo consultado.

[Node.js](https://nodejs.org/en/blog/vulnerability/december-2026-json-parse-vulnerability) [CVE Program / CNA](https://www.cve.org/CVERecord?id=CVE-2026-143945) [NIST NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-143945)

### HAProxy Community Edition e linhas relacionadas — CVE-2026-155440

Falha de disponibilidade identificada no processamento HTTP/2. Consulte a matriz do fabricante para Enterprise e produtos derivados.

**Correção:** Community 3.4.10; Community 3.5.1.

**CVSS:** 7.5 (v3.1; HAProxy (CNA)); **EPSS:** 0.877% (2026-12-18); **KEV:** não localizada no catálogo consultado.

[HAProxy](https://www.haproxy.com/blog/december-2026-cve-security-bulletin) [CVE Program / CNA](https://www.cve.org/CVERecord?id=CVE-2026-155440) [NIST NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155440)

## Checklist

1. Confirme produto, versão e exposição no inventário.
2. Faça a atualização pela matriz do fornecedor e valide o serviço.
3. Em suspeita de incidente, preserve evidências, acione a resposta e não confunda patch com investigação.

## Fontes e metodologia

- NVD API 2.0: 457 publicadas e 2415 modificadas; 1958 somente modificadas. Janela 18/12 05h inclusive a 19/12 05h exclusiva em Campo Grande, UTC−4. Excluídas rejeitadas; alterações de indexação não contam como publicação.
- CISA KEV 2026.12.18, lançado em 2026-12-18T19:46:51.5617Z UTC (espelho oficial), 10 inclusões civis em 18/12. Prazos da CISA valem para agências federais dos EUA.
- Fichas v1: 329 CVEs únicas elegíveis, com produto e escopo verificáveis; 44 valores EPSS encontrados. Null significa indisponível ou não consultado, não zero. Nem todos os registros CNA tinham escopo verificável.
- Destaques documentados nos boletins Mitel, Acronis, Node.js e HAProxy. GitHub Advisory Database (consultas de publicação e atualização) respondeu 422. Consultados índices de MSRC, dotCMS, GHES, undici, AVideo, FFmpeg, Fortinet, Chrome, Talos, ZDI, Rapid7, CrowdStrike, Check Point e Microsoft Threat Intelligence, sem destaque adicional com novidade validada. Ping retornou 404; Red Hat e Google Threat Intelligence retornaram 403.
- Notas de CVSS preferem NVD/NIST quando disponível, depois CNA e ADP. Severidade técnica não é prioridade operacional. Ausência de KEV não prova ausência de exploração.

[NVD API](https://nvd.nist.gov/developers/vulnerabilities) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [FIRST EPSS](https://www.first.org/epss/api) · [CVE Program](https://www.cve.org/) · [GitHub Advisories](https://github.com/advisories)
