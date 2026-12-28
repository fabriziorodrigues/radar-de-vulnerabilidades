# Radar das Vulnerabilidades — 28/12/2026

Janela: 27/12 às 05h até 28/12 às 05h, America/Campo_Grande (início inclusivo, fim exclusivo).

## Resumo executivo

- NVD: 363 CVEs publicadas e 382 modificadas, 19 modificadas sem publicação na janela (excluídos REJECTED).
- 342 fichas defensivas deduplicadas, 21 críticas, 105 altas, 155 médias, 32 baixas, 29 sem nota.
- FIRST EPSS: 29 valores retornados para a consulta; ausência não é zero.
- CISA KEV: catálogo oficial de 23/12 é anterior à janela; não permite concluir se houve novas inclusões após essa data.
- Destaques abaixo: registros NVD novos de falhas já corrigidas anteriormente. Prioridade depende do inventário, exposição e uso. Nenhuma exposição no Brasil confirmada.

## Prioridades para triagem

| Produto | CVE | CVSS (emissor) | Ação |
|---|---|---|---|
| ITfoxtec.Identity.Saml2 e MvcCore/Mvc | CVE-2026-160694 | 9,1 (MITRE CNA 3.1) | Atualizar para 4.23.1 ou superior suportada |
| Vibe Kanban | CVE-2026-160695 | 8,8 (MITRE CNA 3.1) | Atualizar para versão estável suportada, pelo menos 0.1.47 |
| Tera Term | CVE-2026-137693 | 8,7 (JPCERT/CC 4.0) | Atualizar para 5.7.2 ou superior suportada |

## Detalhes

### ITfoxtec.Identity.Saml2 — CVE-2026-160694

Biblioteca .NET para autenticação SAML2 e variantes MvcCore e Mvc anteriores a 4.23.1. Correção publicada 08/12. Falha de validação de mensagens de autenticação pode comprometer confidencialidade e integridade. EPSS não disponível; não consta do snapshot KEV de 23/12 (não exclui exploração).

- Atualize os pacotes afetados para 4.23.1 ou versão suportada posterior.
- Valide o fluxo normal de autenticação em homologação e revise registros de acesso.

- [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160694)
- [ITfoxtec](https://github.com/ITfoxtec/ITfoxtec.Identity.Saml2/releases/tag/4.23.1)

### Vibe Kanban — CVE-2026-160695

Aplicação local anterior a 0.1.47; correção anterior à janela. Falha de proteção do serviço local pode comprometer a segurança da estação. EPSS não disponível; não consta do snapshot KEV de 23/12 (não exclui exploração).

- Atualize para a versão estável suportada, pelo menos 0.1.47.
- Revise permissões do ambiente de desenvolvimento.

- [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160695)
- [BloopAI](https://github.com/BloopAI/vibe-kanban/releases/tag/v0.1.47.1795936102)

### Tera Term — CVE-2026-137693

Tera Term 5.7.1 e anteriores; aviso de 07/12, publicação NVD 28/12. Falhas de memória podem resultar em encerramento inesperado ou execução de código. EPSS não disponível; não consta do snapshot KEV de 23/12 (não exclui exploração).

- Atualize para Tera Term 5.7.2 ou superior suportada.
- Confira versão do aplicativo e plugins; evite conexão a servidores não confiáveis.

- [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-137693)
- [TeraTerm Project](https://teratermproject.github.io/SA/SA_2026-12-07_en.html)

## Visão por tecnologia

- Identidade e aplicações .NET: conferir dependências diretas e transitivas dos fluxos SAML.
- Ferramentas de desenvolvimento: inventariar versões locais, aplicar versão estável e revisar permissões.
- Estações Windows: revisar versões e plugins instalados do cliente de terminal.
- Demais produtos e versões registrados: consultar as fichas no [JSON diário](https://github.com/fabriziorodrigues/radar-de-vulnerabilidades/blob/main/dados/2026-12-28-radar-de-vulnerabilidades.json). O catálogo registra o escopo conhecido, não a sua exposição.

## Checklist de remediação

1. Identificar produto, versão e configuração no inventário autorizado.
2. Conferir orientação do fornecedor, priorizar ativos expostos e funções críticas; informação de exploração ativa muda prioridade.
3. Aplicar atualização ou mitigação suportada, testar e documentar.
4. Em suspeita de comprometimento, iniciar resposta a incidente, não presumir que atualização basta.
5. Acompanhar os boletins oficiais e reavaliar os registros sem nota ou sem versão corrigida confirmada.

## Metodologia e limitações

- NVD API 2.0: janela 27/12 05h a 28/12 05h Campo Grande, publicadas e modificadas separadamente; excluídos REJECTED. Fichas com produto/escopo estruturado e referência oficial; repetições removidas salvo mudança material comprovada.
- CISA KEV: fallback oficial cisagov/kev-data, catálogo 2026.12.23, lançado 2026-12-23T17:48:01.4745Z; nenhum dateAdded 27/12 neste snapshot, que antecede a janela. Ausência não prova ausência de exploração.
- FIRST EPSS: 29 valores retornados, cobertura parcial; ausência = null.
- GitHub Advisories: 100 resultados de publicação e 100 de atualização (primeiras páginas; cobertura parcial); inclusão de avisos revisados com CVE e escopo.
- Busca complementar (MSRC, Cisco, Apple, Red Hat, Fortinet, Talos, ZDI, Mandiant, Rapid7, Check Point, Ping Identity, dotCMS, GHES e FFmpeg): nenhum novo aviso da janela foi confirmado na busca, sem pretensão de cobertura exaustiva. Boletins TeraTerm, BloopAI e ITfoxtec confirmam correções anteriores à janela. Sem confirmação de exposição no Brasil. CVSS NVD preferencial, senão CNA/ADP de versão mais recente.

- Fichas com informações estruturadas de produto e escopo, sem instruções de exploração. Repetições identificadas no acervo local foram eliminadas salvo mudança material. Datas de registro NVD não são datas de lançamento de correção. Quando houver escopo composto, conferir o registro completo. A pontuação não comprova incidente.

## Fontes de coleta

- [NVD API 2.0](https://nvd.nist.gov/developers/vulnerabilities)
- [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)
- [FIRST EPSS](https://www.first.org/epss/api)
- [GitHub Advisory Database](https://github.com/advisories)
