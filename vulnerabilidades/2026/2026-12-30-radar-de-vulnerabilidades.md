# Radar das Vulnerabilidades — 30/12/2026

O Cara da Barba | Fabrizio Rodrigues | janela 29/12 05h–30/12 05h (Campo Grande).

## Resumo executivo

773 fichas elegíveis: {'critical': 55, 'high': 157, 'medium': 214, 'low': 37, 'unknown': 310}. NVD: 976 publicadas / 2521 modificadas (1545 exclusivamente modificadas). 4 inclusões no CISA KEV. EPSS preenchido em 31 fichas. O conjunto não é soma dos indicadores.

Prioridade: quatro novas inclusões KEV em 29/12 (GLPI, GenericObject, Nu.Validator e CAREL). Pulumi MCP Server recebe novo registro NVD, não está listado no KEV.

## Prioridades e ações

| Produto | CVE | CVSS (versão; emissor) | KEV | Ação |

|---|---|---|---|---|

| Pulumi MCP Server | CVE-2026-82515 | 9.3 (4.0; VulnCheck CNA) | Não listado | Atualize o pacote, restrinja acesso ao serviço e revise credenciais potencialmente expostas. |

| Nu.Validator | CVE-2026-161211 | 9.8 (3.1; GitHub CNA) | Sim | Atualize para 26.12.22 ou posterior; se não puder, não exponha o serviço a clientes não confiáveis. |

| boss Supervisors | CVE-2026-149358 | 9.3 (4.0; CAREL (CVSS-BT)) | Sim | Coordene atualização com equipe de operação; restrinja acesso administrativo e aplique o guia do fornecedor. |

| GenericObject | CVE-2026-52728 | 7.2 (3.1; NVD) | Sim | Atualize o plugin para 2.14.15 ou posterior compatível; revise permissões e registros. |

| GLPI | CVE-2020-15175 | 9.1 (3.1; NVD) | Sim | Verifique versão e migre para ramo suportado; preserve registros e investigue possível exposição de sessões. |

## Detalhes

### Pulumi MCP Server — CVE-2026-82515

Falha de autenticação pode permitir execução indevida de código no servidor e acesso a credenciais da nuvem.

Transporte HTTP das versões 0.1.6 até antes de 0.3.0; não se aplica genericamente a todo Pulumi.

Correção: 0.3.0

Ações: Atualize o pacote, restrinja acesso ao serviço e revise credenciais potencialmente expostas.

[CVE Program](https://www.cve.org/CVERecord?id=CVE-2026-82515); [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-82515)

### Nu.Validator — CVE-2026-161211

Falha no serviço de validação web pode comprometer dados e execução do servidor.

Serviço web, não o CLI isolado; consulte aviso do mantenedor.

Correção: 26.12.22

Ações: Atualize para 26.12.22 ou posterior; se não puder, não exponha o serviço a clientes não confiáveis. Se exposto, investigue registros e rotacione credenciais acessíveis ao serviço.

[Validator](https://github.com/validator/validator/releases/tag/26.12.22); [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-161211); [CISA](https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-161211)

### boss Supervisors — CVE-2026-149358

Falha de credenciais pode comprometer administração e supervisão de refrigeração e climatização.

boss, boss one, boss micro e boss mini. Linha 2.x não afetada.

Correção: SP 1.15.0 (boss/one/micro), SP 1.15.0 hotfix 20260501 (boss mini)

Ações: Coordene atualização com equipe de operação; restrinja acesso administrativo e aplique o guia do fornecedor. Investigue sinais de acesso indevido.

[CAREL](https://cmslr.carel.com/documents/d/global/202673_security_advisory); [CISA](https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-149358)

### GenericObject — CVE-2026-52728

Falha pode comprometer execução e integridade do servidor.

Plugin compatível com GLPI 10; não se confunde com o núcleo.

Correção: 2.14.15

Ações: Atualize o plugin para 2.14.15 ou posterior compatível; revise permissões e registros.

[pluginsGLPI](https://github.com/pluginsGLPI/genericobject/releases/tag/2.14.15); [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-52728); [CISA](https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-52728)

### GLPI — CVE-2020-15175

Falha antiga pode expor arquivos e sessões; exploração agora catalogada pela CISA.

GLPI a partir de 0.70 antes da correção 9.5.2; use ramo suportado.

Correção: 9.5.2

Ações: Verifique versão e migre para ramo suportado; preserve registros e investigue possível exposição de sessões. Revogue sessões e credenciais afetadas conforme investigação.

[GLPI Project / Teclib](https://www.glpi-project.org/en/glpi-9-5-2); [NVD](https://nvd.nist.gov/vuln/detail/CVE-2020-15175); [CISA](https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2020-15175)

## Visão por tecnologia

A coleção completa está disponível no [arquivo JSON](../../dados/2026-12-30-radar-de-vulnerabilidades.json). Priorize primeiro ativos expostos e serviços essenciais; revise dependências e software instalado.

## Checklist

- Inventariar versões, exposição e responsável.

- Confirmar patch com fornecedor, testar e aplicar.

- Investigar sinais de comprometimento quando houver exploração catalogada; correção não prova ausência de incidente.

- Registrar resultado e revisar monitoramento.

## Fontes e metodologia

- NVD API 2.0: consultas publicadas e modificadas distintas, paginação integral, exclusão de REJECTED, registros sem produto verificável e alterações antigas sem mudança defensiva material confirmada. Novo registro não significa patch novo.

- CISA KEV: catálogo 2026.12.29 lançado 2026-12-29T17:48:43.0698Z; quatro inclusões em 29/12. Ausência não prova ausência de exploração. Prazos são federais dos EUA. CAREL não retornou registro NVD na consulta por CVE; ficha baseada no aviso oficial e KEV, nota CVSS-BT do fabricante.

- FIRST EPSS: 31 valores retornados, null quando não disponível.

- GHSA API consultada para published e updated, mas retornou páginas repetidas (100 únicos, todos não revisados na amostra); cobertura parcial, não contada como integral. Avisos do mantenedor GLPI, GenericObject, Validator e CAREL consultados. CVE Program para Pulumi; VulnCheck CNA.

- Busca complementar nos avisos de fornecedores e ecossistemas relevantes, sem alegação de cobertura universal. Datas de publicação/alteração não são evidência de incidentes no Brasil. CVSS NVD preferencial, depois CNA/ADP versão mais recente.

- [NVD API](https://nvd.nist.gov/developers/vulnerabilities)

- [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)

- [FIRST EPSS](https://api.first.org/data/v1/epss)
