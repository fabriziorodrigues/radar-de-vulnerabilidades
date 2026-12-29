# Radar das Vulnerabilidades — 29/12/2026

O Cara da Barba | Fabrizio Rodrigues | janela 28/12 05h–29/12 05h (Campo Grande).

## Resumo executivo

438 fichas elegíveis: {'critical': 40, 'medium': 188, 'high': 113, 'low': 62, 'unknown': 35}. NVD: 507 publicadas / 2156 modificadas (1649 exclusivamente modificadas). 3 inclusões no CISA KEV. EPSS preenchido em 33 fichas. O conjunto não é soma dos indicadores.

Prioridade: SonicWall SMA 1000 (9,8) adicionada ao KEV de 28/12; Rocket TE Web (6,9) também tem exploração catalogada. Wireshark (7,8) e ArangoDB (9,9) têm correções anteriores agora registradas. Movable Type volta apenas pelo novo fato KEV específico CVE-2026-139968.

## Prioridades e ações

| Produto | CVE | CVSS (versão; emissor) | KEV | Ação |

|---|---|---|---|---|

| SMA 1000 | CVE-2026-152654 | 9.8 (3.1; CISA ADP) | Sim | Atualize para o hotfix indicado pelo fornecedor; restrinja gerenciamento e SSH a redes administrativas confiáveis no controle de rede externo. |

| Wireshark | CVE-2026-152831 | 7.8 (3.1; GitLab CNA) | Não listado | Atualize pela página oficial antes de analisar capturas de origem desconhecida. |

| Rocket TE Web | CVE-2026-155261 | 6.9 (4.0; CNA/ADP do registro NVD) | Sim | Atualize RTE Web; para ambientes com WDM, atualize também o WDM conforme orientação oficial. |

| Movable Type | CVE-2026-139968 | 9.3 (4.0; JPCERT/CC CNA) | Sim | Atualize no ramo com suporte conforme aviso de 22/12; como medida temporária restrinja o painel e a API a redes confiáveis. |

| ArangoDB | CVE-2026-161268 | 9.9 (3.1; GitHub CNA) | Não listado | Atualize para 3.12.12 ou versão suportada posterior; revise permissões de usuários e isole interfaces administrativas. |

## Detalhes

### SMA 1000 — CVE-2026-152654

Falha de autenticação no gerenciamento pode comprometer configurações do equipamento.

Modelos 6210, 7210 e 8200v na linha 12.4.3; 12.5.0 não afetada conforme fornecedor.

Correção: 12.4.3-04052

Ações: Atualize para o hotfix indicado pelo fornecedor; restrinja gerenciamento e SSH a redes administrativas confiáveis no controle de rede externo. Investigue alterações de configuração, contas e acessos não reconhecidos.

[SonicWall](https://www.sonicwall.com/support/notices/product-notice-sma-1000-series-12-4-3-firmware-affected-by-vulnerability/kA1VN000002vTyb0AE); [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-152654); [CISA](https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-152654)

### Wireshark — CVE-2026-152831

Falha no recurso de visualização pode permitir execução de código não confiável.

Versões indicadas pelo aviso oficial de 16/12, novo registro NVD em 28/12.

Correção: 5.0.1, 4.6.11

Ações: Atualize pela página oficial antes de analisar capturas de origem desconhecida.

[Wireshark Foundation](https://www.wireshark.org/security/wnpa-sec-2026-165.html); [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-152831)

### Rocket TE Web — CVE-2026-155261

Falha de controle de acesso pode comprometer a proteção da rede interna.

Linha 10.x de RTE Web conforme CVE; WDM também recebeu atualização, RTE Desktop não necessita atualização segundo fornecedor.

Correção: 10.3.1.5

Ações: Atualize RTE Web; para ambientes com WDM, atualize também o WDM conforme orientação oficial. Revise registros de acesso e rede, altere credenciais mainframe armazenadas nas sessões, independentemente de já ter atualizado.

[Rocket Software](https://community.rocketsoftware.com/rocket-host-access-24/cve-2026-155261-rocket-te-web-rte-web-and-rocket-web-deployment-manager-wdm-security-vulnerabilities-update-36712); [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155261); [CISA](https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-155261)

### Movable Type — CVE-2026-139968

Falha crítica no CMS pode permitir execução de código não autorizado.

Movable Type 5.1 e posteriores sujeitos à matriz do fornecedor; ramo Premium separado. Nova inclusão específica no KEV em 28/12.

Correção: 9.3.3, 9.0.13, 8.8.9

Ações: Atualize no ramo com suporte conforme aviso de 22/12; como medida temporária restrinja o painel e a API a redes confiáveis. Revise logs e incidentes possíveis.

[Six Apart](https://movabletype.org/news/2026/12/mt-933-released.html); [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-139968); [CISA](https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-139968)

### ArangoDB — CVE-2026-161268

Falha de autorização pode comprometer o isolamento de permissões e dados.

Implantações com versões até 3.12.11.1 no aviso oficial de 18/12.

Correção: 3.12.12

Ações: Atualize para 3.12.12 ou versão suportada posterior; revise permissões de usuários e isole interfaces administrativas.

[ArangoDB](https://github.com/arangodb/arangodb/releases/tag/v3.12.12); [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-161268)

## Visão por tecnologia

A coleção completa está disponível no [arquivo JSON](../../dados/2026-12-29-radar-de-vulnerabilidades.json). Priorize primeiro ativos expostos e serviços essenciais; revise dependências e software instalado.

## Checklist

- Inventariar versões, exposição e responsável.

- Confirmar patch com fornecedor, testar e aplicar.

- Investigar sinais de comprometimento quando houver exploração catalogada; correção não prova ausência de incidente.

- Registrar resultado e revisar monitoramento.

## Fontes e metodologia

- NVD API 2.0: consultas publicadas e modificadas distintas com paginação integral; excluídos REJECTED, registros sem produto identificável e alterações antigas sem mudança defensiva comprovada. Novos registros no NVD não são necessariamente novos patches.

- CISA KEV: catálogo 2026.12.28 lançado 2026-12-28T18:50:03.3861Z; três dateAdded em 28/12. Ausência no catálogo não prova ausência de exploração. Prazos são federais dos EUA.

- FIRST EPSS: 33 valores retornados; não disponível = null.

- GitHub Global Security Advisories: API retornou 403 em consultas de publicação e atualização; avisos individuais ArangoDB acessíveis (correção 3.12.12), cobertura não exaustiva.

- Busca complementar MSRC/Red Hat/Cisco/Apple/Fortinet/Talos/ZDI/Rapid7/Ping Identity/dotCMS/GHES/FFmpeg; nenhum novo boletim da janela confirmado por esta busca. Boletins Wireshark, Rocket, SonicWall e Movable Type abertos; datas anteriores à janela, novo sinal NVD/KEV. Não há confirmação de casos brasileiros. CVSS NVD preferencial, depois CNA/ADP versão mais recente.

- [NVD API](https://nvd.nist.gov/developers/vulnerabilities)

- [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)

- [FIRST EPSS](https://api.first.org/data/v1/epss)
