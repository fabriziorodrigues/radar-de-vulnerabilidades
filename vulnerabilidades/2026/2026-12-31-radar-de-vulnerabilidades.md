# Radar das Vulnerabilidades — 31/12/2026

O Cara da Barba | Fabrizio Rodrigues | janela 30/12 05h–31/12 05h (Campo Grande).

## Resumo executivo

454 fichas elegíveis: 78 críticas, 167 altas, 170 médias, 38 baixas e 1 sem nota. NVD: 506 publicadas / 993 modificadas (487 exclusivamente modificadas). 8 inclusões no CISA KEV. EPSS preenchido em 43 fichas. O conjunto não é soma dos indicadores.

Prioridade: oito inclusões KEV em 30/12: quatro PaperCut, três Trellix HX e uma VMware vCenter. Correções já disponíveis; priorize ativos expostos e investigue sinais de comprometimento.

## Prioridades e ações

| Produto | CVE | CVSS (versão; emissor) | KEV | Ação |

|---|---|---|---|---|

| PaperCut MF | CVE-2026-160619 | 9.8 (3.1; NVD) | Sim | Bloqueie acesso público até atualizar; confira checklist do fabricante, atualize servidores em conjunto e confirme versão. |

| PaperCut NG/MF | CVE-2026-160616 | 6.5 (3.1; NVD) | Sim | Bloqueie acesso público até atualizar; confira checklist do fabricante, atualize servidores em conjunto e confirme versão. |

| PaperCut MF | CVE-2026-160618 | 4.9 (3.1; NVD) | Sim | Bloqueie acesso público até atualizar; confira checklist do fabricante, atualize servidores em conjunto e confirme versão. |

| PaperCut NG/MF | CVE-2026-94182 | 9.8 (3.1; NVD) | Sim | Bloqueie acesso público até atualizar; confira checklist do fabricante, atualize servidores em conjunto e confirme versão. |

| VMware vCenter | CVE-2026-149566 | 7.2 (3.1; Broadcom / VMware CNA) | Sim | Aplique correção da matriz VMSA-2026-0012; restrinja acesso administrativo, revise sessões e registros. |

| Trellix HX Console | CVE-2026-107105 | 9.1 (3.1; NVD) | Sim | Aplique hotfix e conteúdo de segurança orientados pelo fabricante; mantenha HX-DMZ desconectado até remediação. |

| Trellix HX Console | CVE-2026-13403 | 9.8 (3.1; NVD) | Sim | Aplique hotfix e conteúdo de segurança orientados pelo fabricante; mantenha HX-DMZ desconectado até remediação. |

| Trellix HX Console | CVE-2026-107101 | 10.0 (3.1; NVD) | Sim | Aplique hotfix e conteúdo de segurança orientados pelo fabricante; mantenha HX-DMZ desconectado até remediação. |

## Detalhes

### PaperCut MF — CVE-2026-160619

Falha pode comprometer execução e integridade do servidor de impressão.

Aplicações PaperCut NG/MF no Windows, Linux ou macOS; consulte condições específicas do boletim. Não se aplica a PaperCut Hive, Pocket, Mobility Print ou Print Deploy nas falhas de 29/12.

Correção: 26.0.8, 25.0.15 (ramo 25; ver ressalva de Print Provider)

Ações: Bloqueie acesso público até atualizar; confira checklist do fabricante, atualize servidores em conjunto e confirme versão. Investigue alterações indevidas e sinais de comprometimento; se suspeito, siga procedimento de resposta do fabricante.

[PaperCut](https://www.papercut.com/kb/Main/papercut-ng-mf-security-bulletin-29-dec-2026/); [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160619); [CISA](https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-160619)

### PaperCut NG/MF — CVE-2026-160616

Falha pode permitir alterações indevidas de configuração.

Aplicações PaperCut NG/MF no Windows, Linux ou macOS; consulte condições específicas do boletim. Não se aplica a PaperCut Hive, Pocket, Mobility Print ou Print Deploy nas falhas de 29/12.

Correção: 26.0.8, 25.0.15 (ramo 25; ver ressalva de Print Provider)

Ações: Bloqueie acesso público até atualizar; confira checklist do fabricante, atualize servidores em conjunto e confirme versão. Investigue alterações indevidas e sinais de comprometimento; se suspeito, siga procedimento de resposta do fabricante.

[PaperCut](https://www.papercut.com/kb/Main/papercut-ng-mf-security-bulletin-29-dec-2026/); [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160616); [CISA](https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-160616)

### PaperCut MF — CVE-2026-160618

Falha pode afetar integridade de arquivos no servidor.

Aplicações PaperCut NG/MF no Windows, Linux ou macOS; consulte condições específicas do boletim. Não se aplica a PaperCut Hive, Pocket, Mobility Print ou Print Deploy nas falhas de 29/12.

Correção: 26.0.8, 25.0.15 (ramo 25; ver ressalva de Print Provider)

Ações: Bloqueie acesso público até atualizar; confira checklist do fabricante, atualize servidores em conjunto e confirme versão. Investigue alterações indevidas e sinais de comprometimento; se suspeito, siga procedimento de resposta do fabricante.

[PaperCut](https://www.papercut.com/kb/Main/papercut-ng-mf-security-bulletin-29-dec-2026/); [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160618); [CISA](https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-160618)

### PaperCut NG/MF — CVE-2026-94182

Falha de autenticação pode comprometer operações de impressão.

PaperCut NG/MF em versões anteriores a 26.0.7 ou 25.0.14, nas condições do boletim de 10/12; a recomendação atual é aplicar também o boletim de 29/12.

Correção: 26.0.8, 25.0.15 (ramo 25; ver ressalva de Print Provider)

Ações: Bloqueie acesso público até atualizar; confira checklist do fabricante, atualize servidores em conjunto e confirme versão. Investigue alterações indevidas e sinais de comprometimento; se suspeito, siga procedimento de resposta do fabricante.

[PaperCut](https://www.papercut.com/kb/Main/security-bulletin-dec-2026/); [PaperCut](https://www.papercut.com/kb/Main/papercut-ng-mf-security-bulletin-29-dec-2026/); [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-94182); [CISA](https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-94182)

### VMware vCenter — CVE-2026-149566

Falha pode comprometer execução no servidor de gestão de virtualização.

vCenter; acesso administrativo prévio necessário; confira matriz do fornecedor.

Correção: 9.1.2.0100, 9.0.2.0400, 8.0 U3n

Ações: Aplique correção da matriz VMSA-2026-0012; restrinja acesso administrativo, revise sessões e registros.

[Broadcom](https://support.broadcom.com/web/ecx/support-content-notification/-/external/content/SecurityAdvisories/0/39937); [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-149566); [CISA](https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-149566)

### Trellix HX Console — CVE-2026-107105

Falha pode comprometer dados e integridade do console.

Appliances HX e HX-DMZ; confirme modelo, versão de hotfix e conteúdo de segurança com o fornecedor.

Correção: HX Primary: Security Content 999.108/999.208 ou 999.109/999.209 conforme ramo, HX-DMZ: 999.110/999.210 e HF1 obrigatório

Ações: Aplique hotfix e conteúdo de segurança orientados pelo fabricante; mantenha HX-DMZ desconectado até remediação. Investigue comprometimento com verificação fornecida pela Trellix ou imagem de disco offline; não confie apenas em checagens do próprio appliance.

[Trellix](https://www.trellix.com/trust/security-update-for-trellix-hx-appliances/); [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-107105); [CISA](https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-107105)

### Trellix HX Console — CVE-2026-13403

Falha pode comprometer controle do appliance.

Appliances HX e HX-DMZ; confirme modelo, versão de hotfix e conteúdo de segurança com o fornecedor.

Correção: HX Primary: Security Content 999.108/999.208 ou 999.109/999.209 conforme ramo, HX-DMZ: 999.110/999.210 e HF1 obrigatório

Ações: Aplique hotfix e conteúdo de segurança orientados pelo fabricante; mantenha HX-DMZ desconectado até remediação. Investigue comprometimento com verificação fornecida pela Trellix ou imagem de disco offline; não confie apenas em checagens do próprio appliance.

[Trellix](https://www.trellix.com/trust/security-update-for-trellix-hx-appliances/); [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-13403); [CISA](https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-13403)

### Trellix HX Console — CVE-2026-107101

Falha pode comprometer execução no appliance.

Appliances HX e HX-DMZ; confirme modelo, versão de hotfix e conteúdo de segurança com o fornecedor.

Correção: HX Primary: Security Content 999.108/999.208 ou 999.109/999.209 conforme ramo, HX-DMZ: 999.110/999.210 e HF1 obrigatório

Ações: Aplique hotfix e conteúdo de segurança orientados pelo fabricante; mantenha HX-DMZ desconectado até remediação. Investigue comprometimento com verificação fornecida pela Trellix ou imagem de disco offline; não confie apenas em checagens do próprio appliance.

[Trellix](https://www.trellix.com/trust/security-update-for-trellix-hx-appliances/); [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-107101); [CISA](https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-107101)

## Visão por tecnologia

A coleção completa está disponível no [arquivo JSON](../../dados/2026-12-31-radar-de-vulnerabilidades.json). Priorize primeiro ativos expostos e serviços essenciais; revise dependências e software instalado.

## Checklist

- Inventariar versões, exposição e responsável.

- Confirmar patch com fornecedor, testar e aplicar.

- Investigar sinais de comprometimento quando houver exploração catalogada; correção não prova ausência de incidente.

- Registrar resultado e revisar monitoramento.

## Fontes e metodologia

- NVD API 2.0: consultas publicadas e modificadas distintas, paginação integral, exclusão de REJECTED, registros sem produto verificável e alterações antigas sem mudança defensiva material confirmada. Novo registro não significa patch novo.

- CISA KEV: catálogo 2026.12.30 lançado 2026-12-30T15:51:05.4745Z; oito inclusões em 30/12. Ausência não prova ausência de exploração. Prazos são federais dos EUA.

- FIRST EPSS: 53 valores retornados, null quando não disponível.

- GHSA API consultada para published e updated: 900 resultados por consulta, mas somente 100 IDs únicos em cada (paginação repetida); cobertura parcial, sem garantia de integralidade. Avisos primários PaperCut 10 e 29/12, Trellix e Broadcom consultados; CVE Program e registros NVD como fontes oficiais.

- Busca complementar nos avisos de fornecedores e ecossistemas relevantes, sem alegação de cobertura universal. Datas de publicação/alteração não são evidência de incidentes no Brasil. CVSS NVD preferencial, depois CNA/ADP versão mais recente.

- [NVD API](https://nvd.nist.gov/developers/vulnerabilities)

- [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)

- [FIRST EPSS](https://api.first.org/data/v1/epss)
