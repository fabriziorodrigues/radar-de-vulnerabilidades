# Radar das Vulnerabilidades — 25/12/2026

Janela: 24/12, 05h até 25/12, 05h (America/Campo_Grande, UTC−4; fim exclusivo). Triagem defensiva; não é inventário de ativos nem indicação de comprometimento no Brasil.

## Resumo executivo

A NVD retornou 330 publicações e 801 modificações; após excluir REJECTED, 328 publicadas e 794 modificadas, 466 somente modificadas. A seleção ampliada contém 447 CVEs distintas, incluindo 32 críticas, 142 altas, 233 médias, 37 baixas e 3 sem escore. O catálogo CISA KEV disponível, de 23/12, não trouxe novas inclusões em 24/12. A ausência de inclusão não demonstra ausência de exploração. Priorize ativos efetivamente instalados, expostos e relevantes ao negócio.

[Dados JSON desta edição](../../dados/2026-12-25-radar-de-vulnerabilidades.json).

## Prioridades

| Produto | CVE | CVSS / emissor | Ação |
|---|---|---|---|
| facileManager | CVE-2026-159443 | 10,0 / 4.0 VulnCheck CNA, crítica | Atualizar para 6.0.11 ou superior; restringir administração e revisar integridade |
| JoomCCK (extensão Joomla) | CVE-2026-155576 | 9,2 / 4.0 Joomla CNA, crítica | Atualizar extensão para 6.4.9 ou superior, e Extended conforme mantenedor |
| MongoDB Ops Manager | CVE-2026-159597 | 5,3 / 4.0 MongoDB CNA, média | Conferir versão e atualizar para linha corrigida |

EPSS indisponível para esses três destaques na consulta parcial; não significa zero. Nenhum deles consta do KEV consultado.

## Detalhes e decisões defensivas

- **MongoDB Ops Manager:** novo registro em 24/12. A proteção de integridade dos dados de monitoramento entre projetos pode falhar. O registro CNA indica 7.0.0 até antes de 7.0.23 e 8.0.0 até antes de 8.0.25; confirme a matriz da versão suportada, atualize e revise alterações de projetos. Não confundir com todo MongoDB Server. [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-159597) · [MongoDB release notes](https://www.mongodb.com/docs/ops-manager/v8.0/release-notes/application/).
- **JoomCCK:** registro publicado em 24/12, correção 6.4.9 divulgada em 23/12. A extensão de Joomla nas versões 1.0–6.4.8 pode ter falhas de confidencialidade, integridade e disponibilidade; CVE-2026-155576 é crítica e as CVEs 155577, 155578 e 155579 são distintas, com a mesma decisão de atualização. A recomendação vale para instalações que usam a extensão, não para todo site Joomla. [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155576) · [release 6.4.9](https://github.com/JoomCoder-com/JoomCCK/releases/tag/6.4.9).
- **facileManager:** novo registro 24/12, correção 6.0.11 publicada em 20/12. Gerenciamento de serviços de rede tem impacto potencial crítico na confidencialidade e integridade; a nota 10,0 é do CNA VulnCheck. Atualize, limite administração a redes confiáveis, examine registros e configurações; se houver suspeita, preserve evidências e rotacione credenciais comprometidas. [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-159443) · [release 6.0.11](https://github.com/facileManager/facileManager/releases/tag/v6.0.11-complete).

## Visão por tecnologia

- CMS: confirme extensões e versões, aplique correções específicas e atualize extensões complementares.
- Gerenciamento de banco e infraestrutura: limite acesso de administração; valide integridade do monitoramento e configurações.
- Demais tecnologias: consulte registros estruturados e priorizados no JSON. Não presuma que uma atualização de distribuição corresponde diretamente à versão upstream.

## Checklist

1. Confronte produto, configuração e versão com o inventário.
2. Priorize exposição, criticidade e sinais de exploração.
3. Aplique atualizações oficiais em janela de mudança controlada.
4. Valide versões, serviço e registros; preserve evidências em caso de suspeita.
5. Documente decisão e reavalie quando boletins forem atualizados.

## Fontes e metodologia

- [NVD API 2.0](https://nvd.nist.gov/developers/vulnerabilities): consultas de publicação/modificação separadas, paginação (330 e 801 resultados). Selecionadas fichas com escopo estruturado defensivamente identificável; casos repetidos sem mudança comprovada, REJECTED e relações ambíguas não foram automaticamente incluídos.
- [CISA KEV, fallback oficial](https://github.com/cisagov/kev-data): versão 2026.12.23 publicada 23/12 17:48 UTC. dateAdded é data civil; nenhum registro de 24/12 no snapshot disponível.
- [FIRST EPSS](https://www.first.org/epss/api): 398 resultados entre candidatas, parcial por falhas HTTP. Dados ausentes são null.
- [GitHub Advisories](https://github.com/advisories): 100 IDs distintos em cada consulta; páginas posteriores repetiram IDs, cobertura parcial. Filtro de revisados, CVE e produto.
- CNA/NVD, MongoDB, JoomCoder e facileManager: notas de lançamento verificadas para os destaques. Busca MSRC, Cisco, Fortinet, Apple, Chrome, Red Hat e Ubuntu; [USN-9924-1](https://ubuntu.com/security/notices/USN-9924-1) localizado, sem enriquecimento nesta seleção. Não foi possível confirmar novo aviso primário PaperCut. Cobertura não universal dos demais canais solicitados (Ping Identity, dotCMS, GHES, undici, AVideo, FFmpeg, Talos, Mandiant, ZDI, Rapid7, CrowdStrike, Check Point e MS Threat Intelligence).
- CVSS prefere NVD vigente, na ausência CNA/ADP mais recente. EPSS é probabilidade modelada, KEV evidencia exploração catalogada. Vulnerabilidades incluídas não provam exposição do seu ambiente. Nenhuma instrução de exploração ou teste ofensivo.

O feed é complementar e editorial, sem SLA.
