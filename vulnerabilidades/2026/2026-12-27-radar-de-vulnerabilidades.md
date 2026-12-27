# Radar de Vulnerabilidades — 27/12/2026

Janela: 26/12/2026 às 05h até 27/12/2026 às 05h (America/Campo_Grande, fim exclusivo). Coleta pública para triagem defensiva e gestão de atualização. Não comprova exposição em instalações brasileiras nem incidente.

## Resumo executivo

- NVD API 2.0: 261 CVEs publicadas, 301 modificadas (40 apenas modificadas); não somar publicações e modificações.
- 218 fichas únicas no JSON após tratamento de escopo, duplicidades e exclusão de registros rejeitados: 19 críticas, 85 altas, 101 médias e 13 baixas. O total não representa todos os registros mundiais.
- FIRST EPSS retornou 47 valores na consulta em lote; ausências não equivalem a probabilidade zero.
- CISA KEV: catálogo oficial 2026.12.23, publicado em 23/12 às 17:48 UTC, anterior à janela. Nenhuma entrada com data de 26/12 nesse snapshot; o catálogo não cobre integralmente a janela.
- Prioridade editorial: MySqlConnector 9,1 (biblioteca .NET independente), MinIO AIStor 8,7 e MuseHub Windows 8,5. A nota CVSS é gravidade técnica; a resposta depende da configuração, da exposição e da função do ativo.

## Prioridades para triagem

| Produto | CVE | CVSS (emissor/versão) | Ação defensiva |
|---|---|---|---|
| MySqlConnector | CVE-2026-160212 | 9,1 crítica (VulnCheck CNA 4.0) | Atualizar dependência a 3.1.0 ou posterior corrigida; validar certificados/TLS em homologação |
| MinIO AIStor | CVE-2026-55802 | 8,7 alta (MITRE CNA 4.0) | Conferir múltiplos provedores OIDC; atualizar a release corrigida e revisar isolamento |
| MuseHub Windows | CVE-2026-160204 | 8,5 alta (VulnCheck CNA 4.0) | Conferir versão instalada e atualizar pelo canal oficial |

EPSS não disponível nos três casos; não listados no KEV consultado. Não inferir ausência de exploração posterior.

## Detalhes e aplicação prática

### MySqlConnector — CVE-2026-160212
Falha de validação de certificado TLS em biblioteca .NET para conexão com serviços MySQL e compatíveis. O intervalo apontado no registro é 2.4.0 até antes de 3.1.0. Não se trata de uma falha geral do MySQL Server, nem do Oracle Connector/NET. Versão 3.1.0 divulgada em 25/12 pelo mantenedor e publicada no NVD em 26/12. Confira dependências diretas e transitivas; priorize aplicativos que utilizam a biblioteca afetada em conexões externas. Teste o comportamento TLS e compatibilidade antes da implantação; não desligue a validação de certificados como solução. [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160212) · [Release 3.1.0](https://github.com/mysql-net/MySqlConnector/releases/tag/3.1.0).

### MinIO AIStor — CVE-2026-55802
Aviso público do fabricante datado de 22/10, novo registro NVD em 27/12. Pode afetar o isolamento entre provedores de identidade quando múltiplos provedores OIDC são configurados. Segundo o aviso, instalações com único provedor não são afetadas por esse caminho. Versões AIStor desde RELEASE.2022-04-29T01-27-09Z até antes de RELEASE.2026-05-28T20-50-32Z; esta última é a correção. Não é atualização recém-lançada. A edição comunitária arquivada também é citada no aviso como afetada no intervalo, sem correção futura; avalie migração suportada. Confira configuração e políticas de acesso, priorize a atualização aplicável e revise isolamento. [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-55802) · [MSA-2026-003](https://dl.min.io/security/advisories/MSA-2026-003).

### MuseHub Windows — CVE-2026-160204
Elevação local de privilégio no programa de gestão de software do Muse Group antes de 3.4.0 (2335), conforme registro VulnCheck. Atualize para versão atual suportada pelo canal oficial; o changelog registra 3.7.2 em 17/12. O cenário é local, não significa ataque remoto a todo Windows. [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-160204) · [Changelog do fabricante](https://support.musehub.com/en/articles/17327414-windows-changelog).

## Visão por tecnologia e próximos passos
- Desenvolvedores .NET: revisar inventário de dependências e testes TLS.
- Administração de nuvem: comparar produtos, configurações e correções aplicáveis antes de priorizar.
- Estações Windows: validar versões de aplicativos de terceiros, não apenas atualizações do sistema operacional.
- Outras tecnologias: o JSON diário contém as 218 fichas defensivas com versão/escopo disponíveis, referências e scores. Campos desconhecidos permanecem nulos.

## Checklist
1. Compare produtos e versões com inventário autorizado.
2. Priorize exposição, criticidade e evidências de exploração.
3. Confirme boletins, dependências e janela de manutenção.
4. Teste correções em homologação, preserve cópias e registre o resultado.
5. Revise sinais de comprometimento conforme o ambiente; não confunda CVE com incidente.

## Fontes e metodologia
- [NVD API 2.0](https://nvd.nist.gov/developers/vulnerabilities) — 2 consultas completas (publicação/modificação); registros com escopo estruturado são selecionados para fichas.
- [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) — [snapshot oficial cisagov](https://github.com/cisagov/kev-data); data antiga frente à janela, cobertura limitada.
- [FIRST EPSS](https://www.first.org/epss/api) — consulta em lote; valores nulos quando indisponíveis.
- [GitHub Advisories](https://github.com/advisories) — primeiras páginas de 100 publicações e 100 modificações; apenas registros revisados com CVE e escopo, cobertura parcial.
- Busca complementar MSRC, Cisco, Fortinet, Apple, Chrome, Red Hat, Ubuntu, Ping, dotCMS, GHES, FFmpeg, Talos, ZDI, Mandiant, Rapid7 e Check Point; sem novo aviso primário de janela confirmado na busca, não prova ausência. Outras fontes não cobertas individualmente.
- CVSS: NVD preferencial; senão CNA/ADP na versão mais recente. Não somar escores de emissores. Sem nota não implica baixo risco. Fichas sem produto/escopo defensivamente interpretável são excluídas. Comparação com edições 05–26/12 evita republicação sem mudança comprovada.
- [Dados estruturados JSON](https://github.com/fabriziorodrigues/radar-de-vulnerabilidades/blob/main/dados/2026-12-27-radar-de-vulnerabilidades.json).
