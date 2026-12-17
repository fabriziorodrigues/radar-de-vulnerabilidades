# Radar das Vulnerabilidades — 17/12/2026

Janela: **16/12 às 05h a 17/12 às 05h** (Campo Grande/MS, UTC−4; fim exclusivo).

## Resumo executivo

- **Cisco Secure Firewall ASA/FTD:** CVSS 10,0 da Cisco e exploração ativa confirmada pelo fornecedor. Se a sua VPN de acesso remoto estiver nas configurações e versões afetadas, confira a correção por ramo e priorize a atualização. O FMC não está no escopo desta CVE.
- **NVD:** 972 publicações e 1926 registros modificados, dos quais 954 fora do conjunto de publicações da janela (totais brutos, não somar).
- **CISA KEV:** 22 inclusões com data civil de 16/12, várias de falhas antigas. O relatório resume as decisões de maior impacto; o [JSON v1](https://github.com/fabriziorodrigues/radar-de-vulnerabilidades/blob/main/dados/2026-12-17-radar-de-vulnerabilidades.json) contém 127 fichas defensivas deduplicadas, inclusive as que não entram no vídeo.

## Prioridades

| Produto | CVE | CVSS base (versão, emissor) | Decisão defensiva |
|---|---|---|---|
| Secure Firewall ASA / FTD | CVE-2026-131524 | 10 (3.1, Cisco (CNA)) | Priorize ativos expostos; confira a versão e a correção por ramo. |
| FortiWeb | CVE-2026-142383 | 9,8 (3.1, Fortinet (CNA)) | Priorize ativos expostos; confira a versão e a correção por ramo. |
| NetWeaver AS ABAP e ABAP Platform | CVE-2026-120017 | 10 (3.1, SAP (CNA)) | Priorize ativos expostos; confira a versão e a correção por ramo. |
| Service Provider Console | CVE-2026-58073 | 9,8 (3.1, NVD (NIST)) | Priorize ativos expostos; confira a versão e a correção por ramo. |
| Service Provider Console | CVE-2026-58072 | 9,9 (3.1, NVD (NIST)) | Priorize ativos expostos; confira a versão e a correção por ramo. |
| Windows HTTP.sys | CVE-2026-145705 | 7,5 (3.1, Microsoft (CNA)) | Priorize ativos expostos; confira a versão e a correção por ramo. |
| BIG-IP | CVE-2026-41225 | 8,6 (4.0, F5 (CNA)) | Priorize ativos expostos; confira a versão e a correção por ramo. |
| FileMaker Server | CVE-2026-86934 | 9,1 (3.1, CISA ADP) | Priorize ativos expostos; confira a versão e a correção por ramo. |
| Next.js | CVE-2025-29927 | 9,1 (3.1, Vercel (CNA)) | Priorize ativos expostos; confira a versão e a correção por ramo. |
| Grafana | CVE-2025-4123 | 6,1 (3.1, NVD (NIST)) | Priorize ativos expostos; confira a versão e a correção por ramo. |

## Destaques e próximas ações

### Windows HTTP.sys · CVE-2026-145705

Falha de divulgação de informações; consta no KEV. Edições e builds Windows indicadas pelo MSRC. Avalie primeiro servidores que usam HTTP.sys e estão expostos. **CVSS:** 7,5 (3.1, Microsoft (CNA)).

**KEV:** inclusão 2026-12-16; prazo federal civil dos EUA 2026-12-19.

**Correções verificadas:** Windows 11 24H2: 10.0.26100.10248; Windows 11 25H2: 10.0.26200.10248; Demais edições: tabela MSRC por KB e build.

Confirme o ramo e aplique a atualização recomendada pelo fabricante ou versão suportada mais recente. Nos ativos expostos, avalie evidências com sua equipe de resposta; atualizar não comprova que o ativo esteja limpo.

[CVE Program / CNA](https://www.cve.org/CVERecord?id=CVE-2026-145705) · [Microsoft](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145705) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-145705) · [CISA KEV](https://raw.githubusercontent.com/cisagov/kev-data/develop/known_exploited_vulnerabilities.json)

### Service Provider Console · CVE-2026-58073

Falha que pode expor credenciais de agentes gerenciados; consta no KEV. Veeam Service Provider Console 9 até 9.2.1.33875. Não se refere ao Backup & Replication. **CVSS:** 9,8 (3.1, NVD (NIST)).

**KEV:** inclusão 2026-12-16; prazo federal civil dos EUA 2026-12-19.

**Correções verificadas:** 9.3.0.35057.

Confirme o ramo e aplique a atualização recomendada pelo fabricante ou versão suportada mais recente. Nos ativos expostos, avalie evidências com sua equipe de resposta; atualizar não comprova que o ativo esteja limpo.

[CVE Program / CNA](https://www.cve.org/CVERecord?id=CVE-2026-58073) · [Veeam](https://www.veeam.com/kb4893) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-58073) · [CISA KEV](https://raw.githubusercontent.com/cisagov/kev-data/develop/known_exploited_vulnerabilities.json)

### Service Provider Console · CVE-2026-58072

Falha que pode comprometer o servidor de gerenciamento; consta no KEV. Veeam Service Provider Console 9 até 9.2.1.33875. Não se refere ao Backup & Replication. **CVSS:** 9,9 (3.1, NVD (NIST)).

**KEV:** inclusão 2026-12-16; prazo federal civil dos EUA 2026-12-19.

**Correções verificadas:** 9.3.0.35057.

Confirme o ramo e aplique a atualização recomendada pelo fabricante ou versão suportada mais recente. Nos ativos expostos, avalie evidências com sua equipe de resposta; atualizar não comprova que o ativo esteja limpo.

[CVE Program / CNA](https://www.cve.org/CVERecord?id=CVE-2026-58072) · [Veeam](https://www.veeam.com/kb4893) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-58072) · [CISA KEV](https://raw.githubusercontent.com/cisagov/kev-data/develop/known_exploited_vulnerabilities.json)

### FortiWeb · CVE-2026-142383

Falha de controle de acesso à interface administrativa; consta no KEV. Instalações nas versões indicadas no boletim. Priorize interfaces de gestão acessíveis. **CVSS:** 9,8 (3.1, Fortinet (CNA)).

**KEV:** inclusão 2026-12-16; prazo federal civil dos EUA 2026-12-19.

**Correções verificadas:** 8.0.6; 7.6.10; 7.4.14; 7.2.13.

Confirme o ramo e aplique a atualização recomendada pelo fabricante ou versão suportada mais recente. Nos ativos expostos, avalie evidências com sua equipe de resposta; atualizar não comprova que o ativo esteja limpo.

[CVE Program / CNA](https://www.cve.org/CVERecord?id=CVE-2026-142383) · [Fortinet](https://fortiguard.fortinet.com/psirt/FG-IR-26-280) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-142383) · [CISA KEV](https://raw.githubusercontent.com/cisagov/kev-data/develop/known_exploited_vulnerabilities.json)

### Secure Firewall ASA / FTD · CVE-2026-131524

Uma falha grave na VPN de acesso remoto pode comprometer o equipamento. Cisco confirmou exploração ativa. Versão vulnerável com SSL VPN ou IKEv2 de acesso remoto com client services nas configurações listadas. FMC fora do escopo desta CVE. **CVSS:** 10 (3.1, Cisco (CNA)).

**KEV:** inclusão 2026-12-16; prazo federal civil dos EUA 2026-12-19.

**Correções verificadas:** ASA 9.16.4.103, 9.18.4.94, 9.20.4.49, 9.22.3.26, 9.23.1.47 ou 9.24.1.26, por ramo e ressalvas de hotfix; FTD 7.0.10, 7.2.12, 7.4.8, 7.6.6, 7.7.13, 10.0.2 ou 10.1.0, por ramo.

Use Cisco Software Checker para confirmar o primeiro release corrigido da sua combinação de versão, ramo e hotfix. Cisco não informa workaround. Confirme o ramo e aplique a atualização recomendada pelo fabricante ou versão suportada mais recente. Nos ativos expostos, avalie evidências com sua equipe de resposta; atualizar não comprova que o ativo esteja limpo.

[CVE Program / CNA](https://www.cve.org/CVERecord?id=CVE-2026-131524) · [Cisco](https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-asaftd-vpn-rce-r4rHZ4QV) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-131524) · [CISA KEV](https://raw.githubusercontent.com/cisagov/kev-data/develop/known_exploited_vulnerabilities.json)

### NetWeaver AS ABAP e ABAP Platform · CVE-2026-120017

Falha na verificação de autenticação; consta no KEV. Instalações que utilizam o provedor de serviço SAML2 nas configurações descritas pela SAP. **CVSS:** 10 (3.1, SAP (CNA)).

**KEV:** inclusão 2026-12-16; prazo federal civil dos EUA 2026-12-19.

Consulte a SAP Note 3849308 no portal autenticado; a matriz de correção não ficou legível publicamente nesta coleta. Confirme o ramo e aplique a atualização recomendada pelo fabricante ou versão suportada mais recente. Nos ativos expostos, avalie evidências com sua equipe de resposta; atualizar não comprova que o ativo esteja limpo.

[CVE Program / CNA](https://www.cve.org/CVERecord?id=CVE-2026-120017) · [SAP](https://me.sap.com/notes/3849308) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-120017) · [CISA KEV](https://raw.githubusercontent.com/cisagov/kev-data/develop/known_exploited_vulnerabilities.json)

### Cloud Build · CVE-2026-126056

Falha de autorização na integração com GitHub, corrigida no serviço. Integrações Cloud Build indicadas no boletim. Publicação do registro dentro da janela, não uma correção nova. **CVSS:** 7,2 (4.0, Google Cloud (CNA)).

**Correções verificadas:** Correção gerenciada em 20/10/2026.

O fornecedor já corrigiu o serviço e não exige atualização do cliente. Use o boletim para confirmar a cobertura da integração.

[CVE Program / CNA](https://www.cve.org/CVERecord?id=CVE-2026-126056) · [Google Cloud](https://docs.cloud.google.com/build/docs/security-bulletins#gcp-2026-096) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-126056)

## Visão por tecnologia

- **Borda e acesso remoto:** Cisco, Fortinet, F5 e Zyxel. Cruze firmware, função e exposição; atualize a linha correta.
- **Windows e gestão:** HTTP.sys e Veeam Service Provider Console. Use MSRC e Veeam KB para conferir build e correção.
- **Aplicações, bibliotecas e projetos:** compare o pacote instalado e as versões no JSON; alterações de cadastro não significam falha nova.

## Checklist

1. Cruze as fichas com inventário e exposição real.
2. Separe produto/ramo e confira o boletim oficial antes da mudança.
3. Atualize, confirme o build em uso e coordene triagem de incidentes quando houver exposição a item no KEV.
4. Registre as exceções e o próximo responsável; não confunda EPSS, CVSS ou prazo federal do KEV.

## Fontes e metodologia

- Janela de corte: 16/12 05h a 17/12 05h em Campo Grande. Consultas NVD API 2.0 separadas e completas (página de até 2.000 resultados); os totais brutos incluem registros rejeitados, excluídos das fichas.
- Dos retornos brutos, 964 entradas de publicação e 1918 de modificação não estão marcadas como Rejected. Totais não devem ser somados; a interseção foi deduplicada.
- CISA: origem web retornou 403; espelho oficial cisagov/kev-data com catalogVersion 2026.12.16, dateReleased 2026-12-16T20:17:57.528Z. As 22 inclusões têm dateAdded civil de 16/12; prazo KEV refere-se a órgãos federais civis dos EUA.
- FIRST EPSS: consulta para 16/12 por lote, priorizando entradas KEV, advisories e candidatos. Campo nulo significa ausência de probabilidade confirmada nesta coleta, não risco zero. CVSS é base técnico, não probabilidade.
- GitHub Global Security Advisories reviewed: 5 novos no índice e 18 atualizados, incluindo sobreposição. Consulta de novos por dias com filtro local de horas após 403 no primeiro formato; sem paginação adicional indicada. Revisões sem mudança defensiva confirmada não foram promovidas.
- Fornecedores e projetos consultados: Cisco PSIRT; Fortinet PSIRT; Veeam KB; Microsoft MSRC; Adobe; Apache; Google Chrome Releases e Cloud Build; GHES, dotCMS, undici, AVideo e FFmpeg (sem destaque adicional confirmado). Acesso à base pública Red Hat Security Data retornou 403; registros CNA Red Hat disponíveis no CVE Program foram avaliados. Rota de boletins Ping consultada retornou 404; não se presumiu conteúdo do SECADV202607.
- Pesquisa: índices Talos, ZDI, Rapid7, CrowdStrike, Check Point e Microsoft Threat Intelligence alcançados; página Mandiant consultada retornou 403. SAP Note 3849308 não renderizou corpo público legível; escopo básico pelo CNA/KEV.
- Incluídas 127 fichas defensivas: entradas KEV e candidatas novas com produto e escopo verificáveis no CVE Program, mais advisories oficiais selecionados. O lote CNA ampliado cobriu Cisco, Joomla, Red Hat, Xen, Apache, Eclipse, HCL, Progress e fornecedores identificados na seleção. Demais registros NVD não foram revisados individualmente; o JSON não é inventário exaustivo ou SLA.
- Sem dados de ambientes privados ou instruções de reprodução. Ausência no KEV significa ausência no snapshot consultado, não ausência de exploração.

[API NVD](https://nvd.nist.gov/developers/vulnerabilities) · [CISA KEV (espelho oficial)](https://raw.githubusercontent.com/cisagov/kev-data/develop/known_exploited_vulnerabilities.json) · [FIRST EPSS](https://www.first.org/epss/api) · [GitHub Advisories](https://github.com/advisories) · [CVE Program](https://www.cve.org/)
