# Radar das Vulnerabilidades · 21/12/2026

Janela: **20/12/2026, 05h00 (UTC−04:00), inclusive → 21/12/2026, 05h00 (UTC−04:00), exclusive** · America/Campo_Grande.

## Resumo executivo

A prioridade desta edição é confirmar o uso do **Cluster API Provider Azure (CAPZ)**, controlador de provisionamento e gerenciamento de clusters. A falha de maior nota no destaque tem CVSS 9,9 v3.1 do Kubernetes. O projeto publicou as correções em 18/12; os registros chegaram ao NVD em 20/12. Não é alerta para todo Azure, AKS ou Kubernetes.

Nos outros destaques, confira a versão do **Gitea** e reveja as validações de revisão de código; para **curl**, o escopo é limitado a um tipo de compilação e ao uso de transferência de arquivos por SFTP ou SCP. Consulte o fornecedor ou a distribuição antes de trocar um pacote.

## Prioridades e correções

| Tecnologia | CVE | Severidade técnica | Correção ou decisão |
|---|---|---|---|
| cluster-api-provider-azure | CVE-2026-153060 | Crítica · 9,9 (v3.1, kubernetes) | [1.26.3; 1.27.2; 1.28.2](https://github.com/kubernetes-sigs/cluster-api-provider-azure/releases/tag/v1.28.2) |
| cluster-api-provider-azure | CVE-2026-150035 | Crítica · 9,9 (v3.1, kubernetes) | [1.26.3; 1.27.2; 1.28.2](https://github.com/kubernetes-sigs/cluster-api-provider-azure/releases/tag/v1.28.2) |
| cluster-api-provider-azure | CVE-2026-153059 | Crítica · 9,6 (v3.1, kubernetes) | [1.26.3; 1.27.2; 1.28.2](https://github.com/kubernetes-sigs/cluster-api-provider-azure/releases/tag/v1.28.2) |
| cluster-api-provider-azure | CVE-2026-153061 | Alta · 8,5 (v3.1, kubernetes) | [1.26.3; 1.27.2; 1.28.2](https://github.com/kubernetes-sigs/cluster-api-provider-azure/releases/tag/v1.28.2) |
| Gitea | CVE-2026-154332 | Sem CVSS confirmado | [28.5.0](https://blog.gitea.com/release-of-28.5.0/) |
| curl | CVE-2026-111482 | Baixa pelo fornecedor; sem CVSS confirmado | [8.24.0](https://curl.se/docs/CVE-2026-111482.html) |

## Visão por tecnologia

- **Infraestrutura:** no CAPZ, confirme a versão do controlador e leia as notas de upgrade antes do rollout. Elas descrevem mudanças de configuração de identidade que podem interromper a reconciliação se não forem preparadas. Atualize as instâncias afetadas no ramo correto, valide a reconciliação e reveja o acesso a credenciais.
- **Desenvolvimento:** no Gitea, o aviso está ligado ao indicador de confiança em determinados modelos de revisão. Atualize ao menos para a versão corrigida e confira as aprovações de mudanças sensíveis independentemente do indicador.
- **Pacotes e estações:** o alerta de curl é de baixa severidade pelo fornecedor e tem restrição de escopo. A correção upstream está no curl 8.24.0; valide o pacote suportado pelo sistema e o funcionamento das transferências após aplicar.

## Checklist

1. Confirme produtos, edição, versões e condições de exposição no inventário.
2. No CAPZ, leia as instruções do ramo antes da mudança e priorize os controladores afetados.
3. Use os canais oficiais para atualizar e valide a função em produção antes de encerrar a mudança.
4. Consulte os registros completos para outras tecnologias; a seleção para vídeo não limita o JSON.

## Fontes e metodologia

- [NVD API 2.0](https://nvd.nist.gov/developers/vulnerabilities) · [CVE Program](https://www.cve.org/) · [CISA KEV oficial](https://github.com/cisagov/kev-data) · [FIRST EPSS](https://www.first.org/epss/api).
- [GitHub Advisory Database](https://github.com/advisories) · CAPZ: releases [1.26.3](https://github.com/kubernetes-sigs/cluster-api-provider-azure/releases/tag/v1.26.3), [1.27.2](https://github.com/kubernetes-sigs/cluster-api-provider-azure/releases/tag/v1.27.2) e [1.28.2](https://github.com/kubernetes-sigs/cluster-api-provider-azure/releases/tag/v1.28.2).
- [107 registros defensivos no JSON](../../dados/2026-12-21-radar-de-vulnerabilidades.json).


- NVD API 2.0: 514 publicadas, 791 modificadas incluindo novas e 278 somente modificadas; consultas completas, sem somar conjuntos. Registros REJECTED excluídos; data do CNA é separada.
- CVE Program (cvelistV5): 183 registros da janela tentados, 140 carregados, 43 indisponíveis. Seleção editorial de entradas com produto e faixa confirmados, deduplicada contra acervo recente. Registros antigos apenas modificados sem ação nova verificável ficam fora.
- CISA KEV no espelho oficial cisagov/kev-data: versão 2026.12.18 lançada em 2026-12-18T19:46:51.5617Z; zero inclusões datadas de 20/12 ou 21/12 no snapshot. Sem cobertura de atualizações posteriores a esse snapshot. Ausência no catálogo não prova ausência de exploração.
- FIRST EPSS: 99 escores retornados para 20/12; 0 lotes indisponíveis. Quando não retornado, probabilidade e data ficam null, nunca zero.
- GitHub Global Advisory Database: consulta de modificadas devolveu uma primeira página de 100 registros; não há garantia de cobertura das páginas restantes nem da consulta de publicadas. Para os destaques foram verificados os avisos oficiais de curl e Gitea, as releases do projeto CAPZ e os avisos oficiais do CVE Program.
- Versões reportadas pelo CNA não substituem a matriz do fornecedor ou da distribuição. O feed é editorial, não uma API com SLA, e a ausência de um registro nesta edição não encerra alertas anteriores.
