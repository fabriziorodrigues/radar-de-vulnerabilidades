# Radar das Vulnerabilidades — 01/01/2027

O Cara da Barba | Fabrizio Rodrigues | janela 31/12 05h–01/01 05h (Campo Grande).

## Resumo executivo

407 fichas elegíveis: 17 críticas, 136 altas, 227 médias, 27 baixas, 0 sem severidade e 0 sem nota. NVD: 512 publicadas / 592 modificadas (80 exclusivamente modificadas). 1 inclusão no CISA KEV. EPSS preenchido em 24 fichas. As consultas se sobrepõem; não somá-las.

Prioridade: HaloPSA entrou no KEV em 31/12. Pexip Infinity, Elementor Website Builder e Ansible Automation Platform têm registros recentes; confira exposição e correções.

## Prioridades e ações

| Produto | CVE | CVSS (versão; emissor) | KEV | Ação |
|---|---|---|---|---|
| Elementor Website Builder | CVE-2026-109880 | 8.8 (3.1; Patchstack CNA) | Não listado | Confira a versão no painel de plugins, faça backup e atualize; valide o site depois. |
| Ansible Automation Platform / Automation Hub | CVE-2026-146619 | 8.8 (3.1; Red Hat CNA) | Não listado | Aplique a mitigação no pacote ou contêiner conforme a modalidade de implantação; siga o KB 7152108. Não reative geração de documentação até orientação do fabricante. |
| Pexip Infinity | CVE-2026-156884 | 9.8 (3.1; MITRE CNA) | Não listado | Planeje atualização para a versão recomendada; fabricante não lista mitigação alternativa. Valide disponibilidade após atualização. |
| HaloPSA | CVE-2026-160777 | 9.3 (4.0; VulnCheck CNA) | Sim | Atualize e execute a revisão de comprometimento recomendada pelo fabricante, inclusive se já atualizado. Verifique credenciais, contas e registros; preserve evidências. |

## Detalhes

### Elementor Website Builder — CVE-2026-109880

Proteção contra solicitações indevidas pode falhar, exigindo interação de usuário privilegiado.

Plugin Elementor Website Builder para WordPress, não o núcleo WordPress. Aviso Patchstack publicado 29/12; registro NVD em 31/12. Patchstack classifica prioridade própria como média, embora o CVSS 3.1 seja 8,8.

Correção: 4.4.4 ou posterior

Ações: Confira a versão no painel de plugins, faça backup e atualize; valide o site depois.

[Patchstack CNA](https://patchstack.com/database/wordpress/plugin/elementor/vulnerability/wordpress-elementor-website-builder-plugin-4-4-3-cross-site-request-forgery-csrf-vulnerability?_s_id=cve); [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-109880)

### Ansible Automation Platform / Automation Hub — CVE-2026-146619

Falha no processamento de coleções pode comprometer execução e integridade da automação.

Automation Hub e galaxy-importer; a atualização desativa processamento automático de documentação e lint por padrão. O código subjacente continua afetado; correção definitiva pendente.

Correção: mitigação disponível; correção definitiva pendente

Ações: Aplique a mitigação no pacote ou contêiner conforme a modalidade de implantação; siga o KB 7152108. Não reative geração de documentação até orientação do fabricante.

[Red Hat](https://access.redhat.com/kb/7152108); [Red Hat](https://access.redhat.com/security/cve/cve-2026-146619); [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-146619)

### Pexip Infinity — CVE-2026-156884

Falha pode interromper conferências ou comprometer execução no nó de conferência.

Nó de conferência Pexip Infinity; boletim de dezembro de 2026, registro NVD publicado nesta janela.

Correção: 41.3, 42.2

Ações: Planeje atualização para a versão recomendada; fabricante não lista mitigação alternativa. Valide disponibilidade após atualização.

[Pexip](https://docs.pexip.com/admin/security_bulletins.htm); [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-156884)

### HaloPSA — CVE-2026-160777

Falha crítica de autenticação pode comprometer dados e controle da plataforma de atendimento.

Instalações próprias com versão vulnerável; foco nas que estiveram expostas à internet antes da atualização.

Correção: 2.250.115 estável, 2.264.9 beta

Ações: Atualize e execute a revisão de comprometimento recomendada pelo fabricante, inclusive se já atualizado. Verifique credenciais, contas e registros; preserve evidências.

[Halo Service Solutions](https://www.usehalo.com/security); [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160777); [CISA](https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-160777)

## Visão por tecnologia

[Dados JSON completos](../../dados/2027-01-01-radar-de-vulnerabilidades.json). WordPress: inventário de plugins; automação: dependências e coleções; conferência e suporte: servidores e exposição.

## Checklist

- Confirme versões e responsável pelo ativo.

- Aplique a orientação específica de correção/mitigação, valide em ambiente controlado.

- Priorize o KEV para investigação além de correção.

- Registre o resultado e monitore.

## Fontes e metodologia

- NVD API 2.0 com paginação integral: consultas distintas de publicação e modificação, exclusão de REJECTED e registros sem produto verificável. Alterações antigas sem novidade defensiva material confirmada não entram automaticamente.

- CISA KEV: catálogo 2026.12.31 lançado 2026-12-31T16:00:17.7836Z; uma inclusão em 31/12. Ausência não exclui exploração. Prazo federal dos EUA não é prazo legal brasileiro.

- FIRST EPSS: 26 valores retornados; ausente é null, não zero.

- GHSA API: ghsa: 900 retornos, 100 IDs distintos; ghsa_modified: 900 retornos, 100 IDs distintos; cobertura parcial se repetição ou erro, sem garantia de integralidade.

- Consultas complementares: boletins Red Hat, Pexip, Halo; Elementor pelo aviso direto Patchstack (29/12) e registro NVD (31/12); CVE Program/CNA nos registros estruturados. Datas de registro não são datas de incidente. O CVSS prioriza NVD e, na ausência, versão mais recente do CNA/ADP.

- [NVD API](https://nvd.nist.gov/developers/vulnerabilities)

- [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)

- [FIRST EPSS](https://api.first.org/data/v1/epss)

- [GitHub Advisory Database](https://github.com/advisories)
