# Radar das Vulnerabilidades | 13/12/2026

**Janela:** 12/12/2026 05h00 (inclusive) → 13/12/2026 05h00 (exclusive), America/Campo_Grande (UTC−04:00).

## Resumo executivo

- **207** CVEs publicadas no NVD; **251** modificadas no NVD, das quais **44 somente modificadas**. Não some essas contagens.
- **199** fichas únicas na seleção expandida ([JSON versionado](../../dados/2026-12-13-radar-de-vulnerabilidades.json)). Severidades: **15 críticas**, **61 altas**, **89 médias**, **34 baixas**, **0 sem nota**, **0 sem severidade pela escala do CVSS**.
- **Nenhuma inclusão no KEV observada** no último catálogo acessível (2026.12.11, de 11/12 UTC; defasado em relação à janela). **23** fichas com EPSS de 12/12; faltantes são indisponíveis.
- **Comece pelo inventário:** se opera OpenShift, confira o External Secrets Operator (ESO) e as permissões dele; se mantém WordPress, verifique a versão do Complianz. Equipes de aplicações devem conferir o Better Auth na linha e na integração que efetivamente usam.

## Prioridades condicionais

| Ordem da triagem | Produto | CVE / CVSS | Próxima ação |
|---|---|---|---|
| 1 | External Secrets Operator for Red Hat OpenShift | [CVE-2026-130877](https://www.cve.org/CVERecord?id=CVE-2026-130877) · 9,9 · 3.1 · Red Hat | Revise o operador e suas permissões. Siga a mitigação da Red Hat para a instalação aplicável. |
| 2 | better-auth | [CVE-2026-150674](https://www.cve.org/CVERecord?id=CVE-2026-150674) · 9,1 · 4.0 · VulnCheck | Confira versões do pacote e uso de emailOTP(). Atualize a linha instalada e teste o login. |
| 3 | OpenEMR · Comlink Telehealth | [CVE-2026-150680](https://www.cve.org/CVERecord?id=CVE-2026-150680) · 8,7 · 4.0 · VulnCheck | Confirme versão e uso de Comlink Telehealth. Planeje a atualização para 8.6.0 ou posterior mantida. |
| 4 | Complianz GDPR/CCPA Cookie Consent Banner (WordPress) | [CVE-2026-121654](https://www.cve.org/CVERecord?id=CVE-2026-121654) · 8,1 · 3.1 · Wordfence | Busque o plugin no painel. Se estiver na faixa afetada, atualize pelo canal oficial para 7.5.9 ou posterior mantida. |

As posições acima são os destaques editoriais, não uma classificação fixa de ambientes. Se a sua organização só opera um dos produtos, comece por esse; não presuma incidente com base no escore.

## Escopo e correções

### External Secrets Operator for Red Hat OpenShift · CVE-2026-130877

Falha no operador pode expor credenciais de serviço e elevar privilégios no cluster. Compilações Red Hat External Secrets Operator para OpenShift descritas no registro; aplicabilidade depende do operador e das permissões. Consulte a mitigação específica do ESO no RHSB-2026-022. Não generalize para todo Kubernetes.

- **Correção:** sem versão corrigida confirmada nesta coleta; há orientação de mitigação. **EPSS:** indisponível em 12/12. **KEV:** não listado na versão consultada.
- **Ações:** Identifique quais clusters usam o operador e valide a implantação no boletim e na base Red Hat. Revise os perfis autorizados a administrar recursos do operador e aplique a mitigação oficial para sua configuração. Não trate 9,9 como prova de incidente; investigue divergências via auditoria e preserve registros se houver suspeita.
- **Referências:** [Red Hat · RHSB-2026-022](https://access.redhat.com/security/vulnerabilities/RHSB-2026-022) · [Red Hat · KCS 7151145](https://access.redhat.com/solutions/7151145) · [CVE Program](https://www.cve.org/CVERecord?id=CVE-2026-130877) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-130877)

### better-auth · CVE-2026-150674

Falha no fluxo de verificação por e-mail pode comprometer contas. Aplicações que integram o recurso emailOTP() no pacote better-auth. Não se aplica a todo login por e-mail.

- **Correção:** 1.7.16, 1.8.0-beta.5. **EPSS:** indisponível em 12/12. **KEV:** não listado na versão consultada.
- **Ações:** Confirme no inventário e no lockfile se o pacote está na faixa afetada e se a integração é usada. Atualize a linha adotada para a versão corrigida e teste os fluxos legítimos de autenticação em homologação antes do deploy.
- **Referências:** [Better Auth · v1.7.16](https://github.com/better-auth/better-auth/releases/tag/v1.7.16) · [Better Auth · v1.8.0-beta.5](https://github.com/better-auth/better-auth/releases/tag/v1.8.0-beta.5) · [CVE Program](https://www.cve.org/CVERecord?id=CVE-2026-150674) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150674)

### OpenEMR · Comlink Telehealth · CVE-2026-150680

Falha de controle de acesso no módulo de teleatendimento. Instalações do OpenEMR anteriores a 8.6.0; priorize verificar se o módulo Comlink Telehealth é utilizado. Não há indicação de um incidente nesta ficha.

- **Correção:** 8.6.0. **EPSS:** indisponível em 12/12. **KEV:** não listado na versão consultada.
- **Ações:** Confirme versão e uso do módulo com a equipe do prontuário. Planeje a atualização pelo release oficial, com backup e teste do fluxo de atendimento.
- **Referências:** [OpenEMR v8.6.0](https://github.com/openemr/openemr/releases/tag/v8_6_0) · [CVE Program](https://www.cve.org/CVERecord?id=CVE-2026-150680) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-150680)

### Complianz GDPR/CCPA Cookie Consent Banner (WordPress) · CVE-2026-121654

Falha pode expor arquivos do servidor em instalações afetadas. Somente o plugin Complianz GDPR/CCPA Cookie Consent Banner na faixa afetada; não é uma falha do núcleo do WordPress. O impacto real depende do ambiente.

- **Correção:** 7.5.9. **EPSS:** indisponível em 12/12. **KEV:** não listado na versão consultada.
- **Ações:** No admin do WordPress, abra Plugins e confira a versão do Complianz. Atualize para 7.5.9 (ou posterior mantida) pelo canal oficial. Revise o banner e a política de consentimento após atualizar. Se houver indícios de acesso indevido, preserve logs e acione o processo de resposta a incidentes.
- **Referências:** [WordPress.org / Complianz](https://wordpress.org/plugins/complianz-gdpr/#developers) · [CVE Program](https://www.cve.org/CVERecord?id=CVE-2026-121654) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-121654)

## Outras tecnologias no arquivo de dados

- **Incus:** cinco CVEs novas no NVD, relacionadas a autenticação, certificados e isolamento. A versão upstream 7.7.0 já está disponível; leia o pacote da sua distribuição. Essas fichas novas não significam que saiu outro pacote para a mesma linha.
- **Mint/Elixir:** verifique o escopo do CVE-2026-144982 e a correção 1.12.0 para aplicações que usam o cliente TLS.
- **WordPress e demais CMS, IoT, bibliotecas e sistemas:** veja filtros de fornecedor, produto, versões e correção no JSON. Para um ativo seu, o registro do fabricante/distribuidor prevalece sobre uma regra genérica.

## Checklist defensivo

1. Cruze fornecedor, nome do componente, versão e configuração efetivamente usada com o inventário.
2. Reordene o trabalho pela exposição, criticidade do ativo e evidência de exploração; não só pelo CVSS.
3. Aplique atualização ou mitigação oficial; teste o fluxo legítimo e registre a mudança.
4. Revise logs e siga seu processo de incidentes se encontrar evidências de comprometimento.

## Fontes e metodologia

- NVD API 2.0: 207 publicadas, 251 modificadas, 44 somente modificadas. Consultas distintas; “modificada” não implica descoberta nova.
- Histórico público de 09–12/12 deduplicado. Nenhuma CVE nova repetida. As 44 somente modificadas foram examinadas como sinal; não entram como novas e não houve mudança de ação suficientemente confirmada para incluí-las.
- KEV: espelho oficial cisagov/kev-data (2026.12.11, 2026-12-11T20:18:40.5654Z). Nenhum dateAdded nos dias 12 ou 13/12 nessa versão. Lacuna temporal: esse catálogo antecede a janela; ausência nele não prova falta de exploração ou estado de uma edição posterior.
- FIRST EPSS: 23 das 199 fichas tiveram valor para 12/12/2026; sem dado confirmado = null, não 0. O EPSS indica probabilidade modelada, não observação de incidente.
- GitHub Global Security Advisories: consultas distintas a publicadas e atualizadas no filtro revisado, sem novidade retornada no recorte. Uma consulta adicional por datas retornou registros de fora da janela; o histórico não revisado não foi coberto integralmente.
- CVE Program/CNAs e avisos de mantenedores foram usados para escopo e versões. A data de publicação do NVD pode ser posterior ao aviso/patch original. A pontuação vem de NVD se houver uma nota dele, senão do CNA (versão mais recente disponível).
- Fontes complementares: MSRC, Red Hat, notas do GitHub Enterprise Server, dotCMS, Undici, FFmpeg, Fortinet, Palo Alto, Broadcom, Rapid7, CrowdStrike, Check Point e Unit 42. Nas consultas complementares concluídas não houve outro destaque novo com ação distinta; cobertura parcial em várias fontes, não uma auditoria exaustiva.
- Lacunas: sem validação independente do boletim Ping SECADV202607 e do índice AVideo nesta execução; Cisco, Apple, Chrome, Ivanti, AWS, Talos, Google Threat Intelligence, ZDI e CERT.br não puderam ser verificados integralmente; não inferimos zero eventos nessas fontes.
- A tabela de prioridades é condicional ao inventário. Pontuação base não substitui função do ativo, exposição, exploração observada e disponibilidade da atualização.
- Seleção expandida: 199 fichas com fornecedor/produto e referência oficial, sem vetores de reprodução ou transcrição de exploração. Versões omitidas quando o dado não era inequívoco; versões de distribuição podem divergir devido a backports.
- Retenção: 8 CVEs novas sem identificação inequívoca de fornecedor e produto ficaram fora da seleção; não foram substituídas por registros repetidos.

- [NVD API 2.0](https://nvd.nist.gov/developers/vulnerabilities) · [CISA KEV (catálogo oficial)](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [CISA KEV (espelho consultado)](https://raw.githubusercontent.com/cisagov/kev-data/develop/known_exploited_vulnerabilities.json) · [FIRST EPSS](https://www.first.org/epss/api) · [GitHub Global Security Advisories](https://docs.github.com/en/rest/security-advisories/global-advisories) · [CVE Program](https://www.cve.org/).
- [Microsoft MSRC](https://msrc.microsoft.com/update-guide/) · [Red Hat](https://access.redhat.com/security/vulnerabilities/RHSB-2026-022) · [WordPress.org: Complianz](https://wordpress.org/plugins/complianz-gdpr/) · [GitHub Enterprise Server](https://docs.github.com/en/enterprise-server@3.23/admin/all-releases) · [FFmpeg](https://ffmpeg.org/security.html) · [Fortinet](https://www.fortiguard.com/psirt) · [Palo Alto Networks](https://security.paloaltonetworks.com/).
