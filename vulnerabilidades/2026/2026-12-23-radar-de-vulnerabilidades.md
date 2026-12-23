# Radar das Vulnerabilidades · 23/12/2026

Janela: 22/12/2026, 05h00 (UTC−04:00) inclusivo a 23/12/2026, 05h00 exclusivo, America/Campo_Grande.

## Resumo executivo

Duas novas inclusões no CISA KEV em 22/12: ServiceNow AI Platform e Apple iOS/iPadOS. A entrada no KEV é a novidade, não a descoberta inicial. Atualize os dispositivos Apple compatíveis; confirme build e hospedagem do ServiceNow, com prioridade para instâncias não corrigidas. A catalogação no GitHub de CVE do OpenClaw também merece verificação se a versão instalada for antiga; o aviso original não é de hoje.

## Prioridades
| Produto | CVE | CVSS | Ação |
|---|---|---|---|
| ServiceNow AI Platform | CVE-2026-138442 | 10,0 (NVD 3.1); ServiceNow CNA 9,3 (4.0) | KEV: priorizar instâncias afetadas; validar KB3241765 e revisar notificações. |
| iOS/iPadOS | CVE-2026-145459 | 7,0 (CISA ADP 3.1) | KEV: verificar 27.3.1 em aparelhos compatíveis. |
| OpenClaw | CVE-2026-100580 | 8,8 (mantenedor 3.1) | Atualizar se anterior a 2026.7.1; revisar permissões de agentes. |

## Decisões defensivas

- [ServiceNow](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3241765): fornecedor registrou exploração limitada antes da correção e atualização das instâncias hospedadas por ele. Para instâncias próprias ou geridas por parceiros, confirme ramo/build na matriz e aplique a atualização suportada. Não presuma que todos clientes sofreram intrusão. Consulte [registro CNA](https://www.cve.org/CVERecord?id=2026-138442).
- [Apple](https://support.apple.com/en-us/150281): atualização de 21/12 abrange iPhone 11 e posteriores e iPads compatíveis. Apple informa relato de possível exploração sofisticada contra alvos específicos em versões iOS anteriores a 27.3. Em Ajustes > Geral > Atualização de Software, confira a atualização disponível. Verifique suporte para aparelhos antigos.
- [OpenClaw](https://github.com/openclaw/openclaw/security/advisories/GHSA-8xxh-v4vc-qvm4): aviso do mantenedor de setembro, entrada no catálogo global em 22/12; já havia correção em 2026.7.1. Restrinja ferramenta de agendamento de agentes expostos a conteúdo não confiável. Não implica exploração constatada.

As duas entradas KEV têm prazo federal EUA em 25/12/2026. Esse prazo não representa obrigação geral no Brasil.

## Visão por tecnologia e checklist
1. Mobilidade: confirme modelo e versão de sistema no inventário; aplique a atualização compatível.
2. Automação corporativa: confirme ambiente, tipo de hospedagem e build; atualize nos canais suportados.
3. Agentes: verifique permissões efetivas e revise as rotinas existentes.
4. Valide a versão instalada e o funcionamento, preservando evidências se houver suspeita de incidente.

## Fontes e metodologia

- [807 fichas defensivas no JSON](../../dados/2026-12-23-radar-de-vulnerabilidades.json).
- [NVD API 2.0](https://nvd.nist.gov/developers/vulnerabilities) · [CVE Program](https://www.cve.org/) · [CISA KEV](https://github.com/cisagov/kev-data) · [FIRST EPSS](https://www.first.org/epss/api) · [GitHub Advisory Database](https://github.com/advisories).
- NVD API 2.0: 1486 publicadas, 2253 modificadas, 767 somente modificadas; consultas separadas e paginação conferida. Excluídas rejeitadas.
- CVE Program: 840 registros carregados até o fechamento; demais consultas não concluídas. Só entradas com escopo rastreável; entradas antigas modificadas não são novidades por si só.
- CISA KEV: snapshot oficial 2026.12.22, 2026-12-22T17:44:22.387Z; duas inclusões em 22/12 (ServiceNow e Apple). Ausência no catálogo não nega exploração.
- FIRST EPSS: 229 escores identificados para 22/12; ausência de retorno fica null.
- GitHub Global Security Advisories: consultadas publicações (56 resultados) e atualizações (1000 resultados nas 10 páginas consultadas, cobertura parcial) em consultas separadas; avisos atualizados não entram automaticamente como novidade. Data de entrada na base GitHub não implica correção nova do fabricante.
- Busca complementar de fabricante e pesquisa: MSRC, Ping Identity, dotCMS, Red Hat, Cisco, Fortinet, Palo Alto, Ivanti, VMware, Google, AWS, FFmpeg, Talos, Mandiant, ZDI, Rapid7, CrowdStrike, Check Point e Microsoft Threat Intelligence; sem cobertura exaustiva. Aviso Apple e ServiceNow confirmados; Apache Traffic Server e SonicWall encontrados, sem ficha ou novidade temporal integralmente validada neste recorte. Esta seleção editorial não substitui os avisos do fornecedor ou o inventário local.
