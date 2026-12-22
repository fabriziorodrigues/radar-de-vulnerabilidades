# Radar das Vulnerabilidades · 22/12/2026

Janela: **21/12/2026 05h00 (UTC−04:00) inclusive → 22/12/2026 05h00 (UTC−04:00) exclusive**, America/Campo_Grande.

## Resumo executivo

Priorize a atualização de **numcodecs** se houver pipelines Python processando dados recebidos de terceiros. O parecer também destaca limites de upload no **Vaadin Flow** e disponibilidade no **UltraJSON**. A janela de chegada ao catálogo não é a data original do boletim.

## Prioridades e correções

| Produto | CVE | CVSS (emissor/versão) | Decisão defensiva |
|---|---|---|---|
| [numcodecs](https://github.com/zarr-developers/numcodecs/security/advisories/GHSA-jqc8-qjfv-5m6r) | CVE-2026-149205 | 8,8 (zarr-developers / 3.1) | Atualizar para 0.15.2, 0.16.6 ou 0.17.1 no ramo aplicável; limitar entradas a fontes confiáveis e validar o processamento com dados próprios. |
| [Vaadin Flow](https://github.com/vaadin/flow/security/advisories/GHSA-g2p2-75pc-2pm6) | CVE-2026-149638 | 8,2 (vaadin / 4.0) | Conferir as versões de cada artefato no boletim e atualizar o ramo instalado; validar limites de upload. |
| [UltraJSON](https://github.com/ultrajson/ultrajson/security/advisories/GHSA-8g3h-c45c-7pg3) | CVE-2026-145573 | 3,7 (ultrajson / 3.1) | Atualizar para 6.0.0 ou pacote suportado com a correção e validar o uso de memória. |

## Visão por tecnologia

- **Python/dados**: confira a versão efetivamente instalada das dependências diretas e transitivas. Priorize processos que recebem arquivos externos. Teste a correção usando dados sintéticos, sem baixar conteúdo suspeito.
- **Java/web**: limite requisições e uploads também na borda conforme a política do serviço. Não trate a mitigação como substituta da correção do fornecedor.

## Checklist

1. Identifique o pacote e a faixa afetada no inventário.
2. Compare a edição e o ramo com o boletim ou com a distribuição.
3. Corrija primeiro o que recebe entradas externas ou é operação crítica.
4. Valide a versão em execução e o funcionamento após a mudança.

## Fontes e metodologia

- [528 fichas no JSON da edição](../../dados/2026-12-22-radar-de-vulnerabilidades.json).
- [NVD API 2.0](https://nvd.nist.gov/developers/vulnerabilities) · [CVE Program](https://www.cve.org/) · [CISA KEV](https://github.com/cisagov/kev-data) · [FIRST EPSS](https://www.first.org/epss/api) · [GitHub Advisory Database](https://github.com/advisories).
- [Boletim Vaadin Flow](https://vaadin.com/security/cve-2026-149638).
- NVD API 2.0: 751 publicadas, 2284 modificadas, 1533 somente modificadas; consultas separadas e paginação conferida. Excluídas rejeitadas.
- CVE Program: 751 registros recentes consultados, 525 carregados. Só entradas com escopo rastreável; entradas antigas modificadas não são novidades por si só.
- CISA KEV: snapshot oficial 2026.12.18, 2026-12-18T19:46:51.5617Z; nenhuma inclusão em 21 ou 22/12 nele. Sem cobertura posterior; ausência no catálogo não nega exploração.
- FIRST EPSS: 0 escores identificados para 21/12; ausência de retorno fica null.
- GitHub Global Security Advisories: consultadas publicações e primeira página de modificadas; aviso recente na base GitHub não implica correção nova do fabricante. Nesta edição o Docker Engine foi excluído dos destaques por falta de novidade defensiva confirmada.
- As demais fontes de fornecedores e pesquisa não foram cobertas de forma exaustiva. Esta seleção editorial não substitui os avisos do fornecedor ou o inventário local.
