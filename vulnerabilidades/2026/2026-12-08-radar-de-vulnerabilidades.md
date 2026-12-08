# Radar das Vulnerabilidades · 08/12/2026

**Prioridade do dia: Exchange Server local.** Se sua organização mantém Exchange Server Subscription Edition com OWA, confirme se a mitigação da **CVE-2026-145693** foi aplicada, mesmo se o serviço automático estiver ligado. A Microsoft confirmou exploração, e a CISA incluiu a falha no KEV em 07/12. **Exchange Online não é afetado por este aviso.** Mitigação não é correção definitiva.

Janela: **07/12 05h a 08/12 05h, Campo Grande**, fim exclusivo. **515** CVEs publicadas no NVD: 68 críticas, 184 altas, 213 médias, 28 baixas e 22 sem nota 3.x/4.0 verificável no NVD. **1.681** registros modificados, dos quais **1.166** não são novas publicações nesta janela. Esses totais não se somam. [JSON com 17 CVEs verificadas](../../dados/2026-12-08-radar-de-vulnerabilidades.json) · [Esquema v1](../../dados/schema/v1.json).

## Triagem

| Produto | CVE / nota base | Ação defensiva |
|---|---|---|
| Microsoft Exchange Server SE / OWA | CVE-2026-145693 · 9,3 CVSS 3.1 · Microsoft CNA · KEV | Verifique a mitigação por servidor. A orientação Microsoft para aplicação automática pressupõe EM Service ativo e build de junho/2026 ou posterior. Siga o roteiro oficial para outros cenários e acompanhe o patch definitivo. |
| Clientes TeamViewer | CVE-2026-125690 · 10,0 CVSS 3.1 · TeamViewer CNA | Confira cliente e plataforma. 15.84.7 é a referência para clientes desktop listados; mobile e legados têm números próprios. O fabricante diz que a proteção provisória não substitui o update. |
| ONLYOFFICE Workspace | CVE-2026-142118 e CVE-2026-142119 · 9,8 CVSS 3.1 cada · Airbus CNA | Verifique Workspace 12.8.0 ou anterior; a segunda falha é específica ao uso de Mono. A atualização 12.9.0 já estava disponível em novembro. |
| SAP Kyma API Gateway | CVE-2026-120164 · 10,0 CVSS 3.1 · SAP CNA | Compare com o aviso do componente: até 3.12.1; correção 3.12.2. Valide políticas de autorização após atualizar. |
| Solace PubSub+ e Progress WhatsUp Gold | CVE-2026-145737 · 9,9 CVSS 4.0 MITRE; CVE-2026-124048 · 9,8 CVSS 3.1 Progress | Siga o build por ramo no boletim Solace; no WhatsUp Gold, confira 26.1.0 ou posterior suportada. |

A presença no KEV tem valor operacional; o prazo de 10/12 é federal dos EUA, não universal. Não há evidência aqui de comprometimento do seu ambiente. No TeamViewer, a pontuação de 10,0 não significa exploração confirmada; priorize conforme inventário e exposição.

O AVideo publicou sete avisos de mantenedor sem CVE na janela; acompanhe a [página oficial de segurança](https://github.com/WWBN/AVideo/security) se o produto estiver em uso. Eles não entram no esquema JSON v1.

## Fontes e metodologia

- NVD API 2.0: 515 novas publicações; 1.681 modificações, das quais 1.166 são somente modificação. Recorte de 07/12 05h a 08/12 05h America/Campo_Grande, com fim exclusivo e rejeitadas excluídas. Pontuação NVD quando disponível, senão CNA.
- CISA direto 403; espelho oficial cisagov/kev-data, catálogo 2026.12.07, liberado 07/12 às 17:52:49,0146 UTC, 1.815 entradas, uma inclusão em 07/12: CVE-2026-145693. Não confunda ausência no snapshot com ausência de exploração.
- FIRST EPSS consultado para a seleção. Scores presentes em 07/12 somente para os dois CVEs ONLYOFFICE (0,706% e 0,911%). Ausentes ficam nulos, não zero.
- GitHub Global Security Advisories reviewed: 18 publicados e 23 atualizados, um lote paginado para cada consulta; os números se sobrepõem. AVideo publicou sete advisories sem CVE na janela, que não entram no JSON v1; Undici sem aviso publicado/atualizado na janela nessa consulta de mantenedor.
- Consultas complementares: MSRC, Ping Identity (sem confirmação do boletim restrito), dotCMS, GHES, Undici, AVideo, FFmpeg, Fortinet, Palo Alto, Apple, Broadcom, ZDI, Rapid7, CrowdStrike e Check Point; canais diretos Red Hat, Cisco/Talos, Mandiant, Microsoft Threat Intelligence e AWS responderam 403; Ivanti 404 nessa rota. Isso limita a cobertura. A seleção editorial não replica todos os itens NVD ou GHSA.
- Estar novo no NVD não equivale a correção inédita. ONLYOFFICE 12.9.0 já estava disponível em novembro. Exchange foi divulgado em 06/12 e entrou no NVD e KEV nesta janela; o boletim recomenda mitigação, sem correção definitiva verificada no recorte.

- [Microsoft MSRC](https://msrc.microsoft.com/update-guide/en-US/advisory/CVE-2026-145693) · [Equipe Exchange: aplicação e verificação da mitigação](https://techcommunity.microsoft.com/blog/exchange/addressing-the-exchange-server-december-2026-vulnerability-cve-2026-145693/4579588) · [CISA KEV](https://github.com/cisagov/kev-data/blob/main/known_exploited_vulnerabilities.json)
- [TeamViewer TV-2026-1017](https://www.teamviewer.com/en/resources/trust-center/security-bulletins/tv-2026-1017/) · [ONLYOFFICE Workspace 12.9](https://www.onlyoffice.com/blog/2026/11/onlyoffice-workspace-12-9) · [Kyma: aviso do projeto](https://github.com/kyma-project/api-gateway/security/advisories/GHSA-5gqh-vj87-4rjh) · [CNA/CVE Program](https://www.cve.org/)
- [NVD API 2.0](https://nvd.nist.gov/developers/vulnerabilities) · [FIRST EPSS](https://www.first.org/epss/data.html) · [GitHub Advisories API](https://docs.github.com/en/rest/security-advisories/global-advisories)

Confira a aplicabilidade no produto, edição, ambiente e versão reais. O Radar se limita à triagem e à mitigação defensivas.
