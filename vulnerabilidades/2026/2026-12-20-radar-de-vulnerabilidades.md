# Radar das Vulnerabilidades | 20 de dezembro de 2026

## Resumo executivo

Se você administra um portal público em AVideo, confira a versão em execução. O CVE Program publicou novos registros do produto neste sábado, incluindo a CVE-2026-156043, com nota **9,3** atribuída pela VulnCheck. A correção deste caso está a partir de **29.11.0**; use uma versão suportada que já incorpore o ajuste. Uma nota crítica não comprova exploração ou incidente na sua instalação.

O arquivo de dados reúne **331 fichas defensivas** do recorte. O NVD retornou **0 publicadas** e **0 modificadas** na consulta de corte. Os registros do CVE Program são uma fonte separada, não uma contagem de publicações no NVD.

[Dados públicos no esquema v1](https://github.com/fabriziorodrigues/radar-de-vulnerabilidades/blob/main/dados/2026-12-20-radar-de-vulnerabilidades.json)

## Prioridades práticas

| Produto | Registro de referência | Severidade técnica | O que fazer |
|---|---|---|---|
| WWBN AVideo | [CVE-2026-156043](https://www.cve.org/CVERecord?id=CVE-2026-156043) | 9,3 · CVSS 4.0 · VulnCheck | Priorize portais expostos. Confira versão e faça backup antes de atualizar. |
| FreeRDP | [CVE-2026-156038](https://www.cve.org/CVERecord?id=CVE-2026-156038) | 8,8 · CVSS 4.0 · VulnCheck | Confira clientes, bibliotecas incorporadas e o pacote corrigido do fornecedor. |
| rConfig Core e Pro | [CVE-2026-156021](https://www.cve.org/CVERecord?id=CVE-2026-156021) | 5,3 · CVSS 4.0 · VulnCheck | Identifique a edição, aplique a correção correspondente e valide backup de configuração. |
| Starlette em Windows, com StaticFiles | [CVE-2026-152758](https://www.cve.org/CVERecord?id=CVE-2026-152758) | 3,7 · CVSS 3.1 · Kludex | Atualize a dependência quando estiver no escopo e teste a entrega de arquivos. |

## Decisão por tecnologia

### AVideo
A seleção inclui 18 registros dessa plataforma. A CVE-2026-156043, a CVE-2026-156044 e a CVE-2026-156054 têm escore 9,3 em CVSS 4.0 pela VulnCheck e compartilham a correção a partir de 29.11.0. Confirme a versão efetivamente implantada, faça backup, siga o canal de atualização oficial e teste o acesso e a publicação de vídeos após a mudança. A versão mínima serve para os casos citados, não para todos os problemas futuros. [Versões oficiais de AVideo](https://github.com/WWBN/AVideo/releases).

### FreeRDP
A CVE-2026-156038 é um dos 20 registros do FreeRDP no JSON. Para este caso, a correção começa em 3.34.0 no projeto. Em pacotes mantidos por uma distribuição ou em aplicativos que incorporam a biblioteca, use a orientação do fornecedor do pacote, que pode aplicar a correção sem adotar o mesmo número de versão. [Releases oficiais do FreeRDP](https://github.com/FreeRDP/FreeRDP/releases).

### rConfig
A CVE-2026-156021 tem correção no Core 8.3.6 e no Pro 8.5.1 segundo o registro. Confira se a sua instalação está na série 8 a partir de 8.0.0 antes de comparar a edição. Planeje a mudança com o responsável pelo inventário e faça uma verificação de backup após a atualização. [Release oficial Core 8.3.6](https://github.com/rconfig/rconfig/releases/tag/core-8.3.6).

### Starlette
O caso citado tem escopo específico: uso de StaticFiles no Windows. Confira a dependência efetivamente resolvida na aplicação; a correção está na 1.11.2. Faça um teste funcional após implantar. [Release oficial 1.11.2](https://github.com/Kludex/starlette/releases/tag/1.11.2).

## Checklist

1. Compare o inventário com o produto, edição, componente e versão listados.
2. Dê prioridade a ativos expostos, críticos para o serviço ou com confirmação de exploração. Não use o CVSS sozinho como ordem de implantação.
3. Atualize pelo fornecedor, registre a versão que entrou em produção e teste a função principal. Se houver evidência de acesso indevido, abra triagem de incidente em paralelo.
4. Use o JSON para consultar outros casos e preserve a distinção entre ausência de dado e ausência de risco.

## Fontes e metodologia

Janela: **19/12/2026 às 05h até, sem incluir, 20/12/2026 às 05h (America/Campo_Grande, UTC−04)**.

- [NVD API 2.0](https://nvd.nist.gov/developers/vulnerabilities), [CVE Program cvelistV5](https://github.com/CVEProject/cvelistV5), [CISA KEV, espelho oficial](https://github.com/cisagov/kev-data), [FIRST EPSS](https://www.first.org/epss/api), [GitHub Advisory Database](https://github.com/advisories) e releases oficiais por produto acima.

- NVD API 2.0: 0 publicadas, 0 modificadas incluindo novas, 0 somente modificadas na consulta de corte; REJECTED excluídas. A publicação no CVE Program tem calendário separado.
- CVE Program cvelistV5: 394 registros novos publicados no recorte identificados na trilha de commits consultada; 0 leituras com falha. Seleção por produto e versão verificáveis, sem transcrição de descrições ou material de reprodução. Não é espelho completo; o marcador new_nvd não é atribuído aos registros somente do CVE Program.
- CISA KEV: endpoint governamental devolveu HTTP 403 neste ambiente; espelho oficial cisagov/kev-data consultado, versão 2026.12.18, publicado em 2026-12-18T19:46:51.5617Z; nenhuma entrada nova datada de 19/12 ou 20/12 no snapshot. Ausência nesse catálogo não prova que uma falha não foi explorada.
- FIRST EPSS: 6 escores retornados para 19/12; 0 lotes indisponíveis. Sem retorno, probabilidade e data ficam null, nunca zero.
- GitHub Advisory Database e releases de Starlette, rConfig, FreeRDP, AVideo e Snipe-IT consultados. HPE, SonicWall, IBM, CTIR Gov e CISC conferidos como pistas; republicação de registro ou referência nova sem mudança defensiva não virou manchete. Não houve confirmação independente de todas as correções de fornecedores.
- Versões reportadas pelo CNA não substituem a matriz do fornecedor ou da distribuição. O feed é editorial, não uma API com SLA, e a ausência de um registro nesta edição não encerra alertas anteriores.
