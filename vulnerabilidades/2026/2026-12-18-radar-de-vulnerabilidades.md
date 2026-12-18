# Radar das Vulnerabilidades | 18 de dezembro de 2026

Janela: **17/12 05h00 → 18/12 05h00**, horário de Campo Grande (UTC−4; fim exclusivo). Seleção defensiva, não um inventário de exposição.

## Resumo executivo

- **Barracuda ESG:** fabricante informou exploração ativa e a CISA incluiu CVE-2026-151754 em 17/12. Confirme o hotfix **BNSF-40690** e trate investigação como ação distinta do patch.
- **Drupal com JSON:API:** projeto informou exploração ativa de CVE-2026-154269. Atualize o ramo corrigido. Ausência do módulo separa os sites fora do escopo desta CVE.
- **PingAM autogerenciado:** CVE-2026-133146 entrou no KEV; priorize a revisão de versão e configuração quando houver cadastro autônomo exposto. Confirme correção para o ramo com o fabricante.
- **Chrome Stable desktop:** boletim de 17/12 corrige 16 falhas, incluindo CVE-2026-155242. Em parque gerenciado, confirme o reinício e a versão final, não só a distribuição da atualização.
- O [JSON v1](https://github.com/fabriziorodrigues/radar-de-vulnerabilidades/blob/main/dados/2026-12-18-radar-de-vulnerabilidades.json) traz **841 fichas** deduplicadas. CVSS escolhido: 68 críticas, 356 altas, 295 médias, 63 baixas, 0 sem severidade e 59 sem nota confirmada. Há 182 probabilidades EPSS disponíveis; não é taxa de comprometimento.

## Prioridades práticas

| Ordem | Produto / CVE | Severidade técnica | Evidência | Primeira ação |
|---|---|---|---|---|
| 1 | Barracuda ESG / CVE-2026-151754 | 9,8 CVSS 3.1 (NVD); 9,2 CVSS 4.0 (Mandiant/Barracuda) | exploração informada pelo fornecedor e novo KEV | Confirme BNSF-40690 ou migre firmware conforme ramo; avalie resposta se houver suspeita. |
| 2 | Drupal Core + JSON:API / CVE-2026-154269 | 5,3 CVSS 3.1 (CISA ADP); crítico 17/25 na escala Drupal | exploração informada pelo projeto e novo KEV | Confirme o módulo; atualize a versão do núcleo. |
| 3 | Ping Identity PingAM / CVE-2026-133146 | 9,5 CVSS 4.0 (Ping Identity CNA) | novo KEV; só escopo indicado pelo fabricante | Priorize cadastro autônomo exposto e versão afetada. Consulte suporte oficial. |
| 4 | Google Chrome Stable (desktop) / CVE-2026-155242 | 9,6 CVSS 3.1 (CISA ADP) | patch publicado em 17/12; sem exploração declarada no boletim consultado | Atualize no canal correto e verifique a versão depois do reinício. |

## Detalhes e decisão por tecnologia

### Email Security Gateway (ESG) · CVE-2026-151754

Falha crítica no appliance de segurança de e-mail; a Barracuda confirmou exploração em um conjunto limitado de equipamentos. Appliances ESG nos firmwares listados pelo fornecedor. Prioridade imediata quando a interface web estiver acessível por redes não confiáveis.

**Afetadas:** ESG 9.4.x, 9.3.x e 9.2.x sem BNSF-40690; ESG 9.1.x e anteriores.

**Correção:** Hotfix BNSF-40690 nos ramos 9.2.x–9.4.x; Para 9.1.x e anteriores: migrar para firmware 9.4.0.033 segundo fabricante.

**EPSS:** 1,145% em 2026-12-17. **KEV:** inclusão de 17/12; prazo federal dos EUA de 20/12.

- Confirme o firmware e a presença de BNSF-40690; aplique a correção do ramo. Em 9.1.x e anteriores, siga a migração indicada.
- Restrinja a interface web a redes confiáveis. Se houver suspeita de comprometimento, preserve evidências e acione resposta e suporte; atualizar não comprova que o equipamento está limpo.

Fontes: [Barracuda Networks](https://trust.barracuda.com/security/cve-2026-151754), [CVE Program / CNA](https://www.cve.org/CVERecord?id=CVE-2026-151754), [NIST NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-151754), [CISA](https://www.cisa.gov/known-exploited-vulnerabilities-catalog).

### Drupal Core com JSON:API · CVE-2026-154269

Controle insuficiente de acesso pode expor dados restritos. Drupal informou exploração ativa e classifica a falha como crítica em sua própria escala 17/25, não CVSS. Sites com JSON:API ativado e núcleo em versão afetada; o mantenedor informa que sites sem esse módulo não são afetados por esta CVE.

**Afetadas:** Drupal <10.6.24; Drupal 11.0.0–antes de 11.4.15; Drupal 11.5.0–antes de 11.5.1; Drupal 12.0.0–antes de 12.0.1.

**Correção:** 10.6.24 (excepcional; migrar a ramo suportado); 11.4.15; 11.5.1; 12.0.1.

**EPSS:** indisponível. **KEV:** inclusão de 17/12; prazo federal dos EUA de 20/12.

- Confira se JSON:API está habilitado e atualize o núcleo para uma linha corrigida e suportada.
- Se a atualização não for imediata, avalie desinstalar temporariamente JSON:API conforme o boletim, revisando o impacto funcional. Drupal Steward não substitui a atualização.

Fontes: [Drupal](https://www.drupal.org/sa-core-2026-020), [CVE Program / CNA](https://www.cve.org/CVERecord?id=CVE-2026-154269), [NIST NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-154269), [CISA](https://www.cisa.gov/known-exploited-vulnerabilities-catalog).

### PingAM · CVE-2026-133146

Falha de validação pode conceder acesso elevado indevido; a adição ao KEV é nova. Instalações autogerenciadas sem endurecimento, incluindo cenários com PingIDM ou ForgeOps, quando o cadastro autônomo de nível raiz estiver exposto, conforme o CNA.

**Afetadas:** PingAM: matriz por ramo no CNA.

**EPSS:** indisponível. **KEV:** inclusão de 17/12; prazo federal dos EUA de 20/12.

- Confirme versão, configuração e exposição do cadastro autônomo no inventário. Consulte SECADV202609 pelo canal do fabricante para a correção e mitigação do seu ramo.
- Priorize reduzir a exposição conforme orientação de suporte e examine evidências se houver suspeita. A matriz de correção não foi confirmada sem o acesso ao boletim.

Fontes: [Ping Identity](https://product-downloads.pingidentity.com/browse/am/all/productId:am), [CVE Program / CNA](https://www.cve.org/CVERecord?id=CVE-2026-133146), [NIST NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-133146), [CISA](https://www.cisa.gov/known-exploited-vulnerabilities-catalog).

### Chrome Stable (desktop) · CVE-2026-155242

Falha crítica de segurança de memória no Chrome desktop; o boletim confirma correção, não declara exploração ativa. Use a atualização da linha Stable desktop. Não transponha a versão para Android, Extended Stable, ChromeOS ou outros navegadores Chromium.

**Afetadas:** Chrome Stable desktop anterior a 159.0.8154.112, conforme CNA e escopo do boletim.

**Correção:** Windows e macOS 159.0.8154.112/.113; Linux 159.0.8154.112.

**EPSS:** indisponível. **KEV:** não localizado no catálogo verificado; isso não exclui exploração.

- Abra Sobre o Google Chrome no canal Stable, confirme a versão atual e reinicie após baixar a atualização. Em ambiente gerenciado, verifique a versão no inventário após rollout.

Fontes: [Google](https://chromereleases.googleblog.com/2026/12/stable-channel-update-for-desktop_01147941507.html), [CVE Program / CNA](https://www.cve.org/CVERecord?id=CVE-2026-155242), [NIST NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-155242).

## Checklist

1. Identifique produto, ramo, versão, módulos ativos e exposição no inventário autorizado.
2. Priorize KEV e exploração observada quando o ativo estiver no escopo. Use CVSS e EPSS como sinais distintos.
3. Aplique pelo canal oficial; registre versão, hotfix e estado após reinício ou mudança.
4. Se houver suspeita de incidente, preserve evidências e acione a resposta. Instalar um patch não encerra a investigação.

## Fontes e metodologia

- Corte 05:00 (UTC−04:00), com janela inclusiva em 17/12 às 05:00 e exclusiva em 18/12 às 05:00; UTC 17/12 09:00 a 18/12 09:00. NVD v2: 961 publicadas, 3639 modificadas, 2678 fora do conjunto publicado (não são somadas a novas), 1 rejeitada no conjunto publicado, excluída das fichas.
- Catálogo CISA KEV 2026.12.17 lançado em 2026-12-17T20:04:47.4534Z UTC, via espelho oficial cisagov/kev-data após endpoint CISA responder 403. As 3 inclusões civis em 17/12 estão todas nas fichas. O prazo de 20/12 é federal dos EUA, não prazo legal no Brasil.
- Encontradas 182 probabilidades FIRST EPSS (dados de 17/12) entre 841 fichas. Consulta em lotes para candidatas publicadas no NVD mais os destaques; null indica não disponível ou não consultado, nunca zero. EPSS não é prova de exploração.
- Consultas GitHub Global Advisories publicadas/atualizadas retornaram cobertura parcial e resultados de paginação inconsistentes; 2 CVEs novas da janela com revisão e data identificadas no conjunto consultado. Resultados antigos sem mudança material e avisos sem CVE não viram fichas v1.
- Confirmados 960 registros CNA em estado PUBLISHED no conjunto de 961 publicações do NVD; 839 entraram no JSON, que contém 841 fichas únicas incluindo KEV. Exige produto e escopo/faixa identificáveis; as demais ficam fora por dados insuficientes, rejeição ou conflitos de cobertura. Modificações NVD não foram promovidas só por data.
- Consultados avisos de Barracuda, Chrome e Drupal e o registro CNA de PingAM; SECADV202609 é referenciado pelo CNA, mas o conteúdo completo não ficou acessível. Não extrapolamos números de versões corrigidas por analogia.
- Triagem de referência: MSRC, dotCMS, GHES, undici, AVideo, FFmpeg, FortiGuard, Apple, Broadcom e Palo Alto; acesso parcial a Red Hat Security Data, AWS, Cisco PSIRT e Ivanti. Consulta de pesquisa: Talos, ZDI, Rapid7, CrowdStrike, Check Point e Microsoft Threat Intelligence; Google/Mandiant teve bloqueio na página índice, registro CNA acessível. Resultados sem mudança defensiva verificada não viraram destaque.
- O campo cvss prefere nota NVD/NIST; na falta, nota mais nova do CNA; se ausente, ADP/GitHub quando identificado. CVSS 5,3 CISA ADP no Drupal não substitui o risco 17/25 do fornecedor, nem a evidência de exploração. Barracuda: CVSS 3.1 9,8 NVD, diferente de CVSS 4.0 9,2 de Barracuda/Mandiant.
- Fichas sem correção verificável não assumem primeira versão corrigida a partir do limite vulnerável. Apenas referências de triagem defensiva e orientação de correção. Feed editorial complementar, sem SLA.

Links de coleta: [NVD API 2.0](https://nvd.nist.gov/developers/vulnerabilities), [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog), [espelho oficial KEV](https://raw.githubusercontent.com/cisagov/kev-data/develop/known_exploited_vulnerabilities.json), [FIRST EPSS](https://www.first.org/epss/api), [CVE Program](https://www.cve.org/) e [GitHub Advisory Database](https://github.com/advisories).
