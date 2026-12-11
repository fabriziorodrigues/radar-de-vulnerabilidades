# Radar das Vulnerabilidades — 11 de dezembro de 2026

Janela de referência: **10/12/2026 às 05h até 11/12/2026 às 05h**, horário de Campo Grande (UTC−04), início incluído e fim excluído.

## Resumo executivo

**IIS: procure a atualização que saiu fora do calendário.** O MSRC confirmou exploração ativa da CVE-2026-105519 e lançou correção emergencial em 10/12. Priorize servidores IIS expostos e aplicações críticas; confira o KB da versão e o reinício exigido. É um CVE distinto do anúncio anterior de .NET Framework/IIS. Se o seu inventário usa FortiManager, TeamCity On-Premises ou PAN-OS com SAML, valide as demais ações da seção abaixo.

- **NVD:** 760 publicados, 2425 modificados e 1665 apenas modificados, após exclusão de rejeitados. Não some as duas primeiras contagens para estimar quantos são novos.
- **CISA KEV:** 4 inclusões com data civil de 10/12, em catálogo de 1.825 registros.
- **Seleção defensiva:** 129 CVEs distintas, incluindo as que não entraram no vídeo: [JSON — esquema v1](https://github.com/fabriziorodrigues/radar-de-vulnerabilidades/blob/main/dados/2026-12-11-radar-de-vulnerabilidades.json).
- **EPSS:** 3 escores datados em 10/12; ausência não equivale a zero.

## Prioridades práticas e novas inclusões KEV

| Prioridade | CVE | Produto | CVSS | KEV civil | Prazo federal EUA | EPSS |
| --- | --- | --- | --- | --- | --- | --- |
| Imediata | [CVE-2026-105519](https://www.microsoft.com/en-us/msrc/blog/2026/12/customer-guidance-for-the-out-of-band-iis-security-update-cve-2026-105519) | Windows com IIS | 8,1 (v3.1, alta; Microsoft CNA) | 10/12 | 2026-12-13 | Não disponível |
| Imediata | [CVE-2026-147577](https://www.fortiguard.com/psirt/FG-IR-26-290) | FortiManager e FortiAnalyzer | 9,8 (v3.1, crítica; Fortinet CNA) | 10/12 | 2026-12-13 | 0,99% em 2026-12-10 |
| Imediata | [CVE-2026-136858](https://blog.jetbrains.com/teamcity/2026/12/cve-2026-136858/) | TeamCity On-Premises | 9,1 (v3.1, crítica; JetBrains CNA) | 10/12 | 2026-12-13 | 1,66% em 2026-12-10 |
| Alta, conforme exposição | [CVE-2026-0342](https://security.paloaltonetworks.com/CVE-2026-0342) | PAN-OS e Panorama com SAML ativo | 7,5 (v3.1, alta; NIST NVD) | 10/12 | 2026-12-24 | 0,43% em 2026-12-10 |

Prioridade é condicionada ao inventário e à exposição. O prazo do KEV se aplica ao contexto federal dos EUA, não é obrigação brasileira.

## Detalhes e ações

### Windows com IIS — CVE-2026-105519

Falha de segurança no IIS permite contornar restrições de acesso de aplicações afetadas. O MSRC confirma exploração ativa e publicou atualização emergencial em 10/12.

- **Escopo:** IIS em versões suportadas e listadas de Windows e Windows Server. A urgência aumenta em IIS com acesso pela internet e em aplicações sensíveis; é diferente da falha CVE-2026-142748 no .NET Framework.
- **Versões afetadas:** Versões de Windows e Windows Server com IIS atingidas na matriz oficial do MSRC.
- **Correção:** Atualização de segurança fora de ciclo de 10/12/2026 por versão do Windows; Windows Server 2022: KB5143584; Windows Server 2025: KB5143580 (canal cumulativo padrão).
- **Prioridade prática:** Imediata. Se administra IIS atingido, em especial um servidor público ou aplicação crítica. Exploração ativa confirmada pelo MSRC; consta no KEV desde 10/12. CVSS base alto, classificação crítica do boletim Microsoft.
- Inventarie IIS, edição e build do Windows. Instale o pacote emergencial aplicável e atualizações do .NET Framework indicadas para o seu ambiente; conclua reinicializações exigidas e confirme a instalação.
- Se houver suspeita de comprometimento, preserve evidências e acione resposta a incidentes. Investigue exposição de segredos em ASP.NET clássico e siga a orientação Microsoft para rotação quando aplicável.
- **Fontes:** [Microsoft MSRC](https://www.microsoft.com/en-us/msrc/blog/2026/12/customer-guidance-for-the-out-of-band-iis-security-update-cve-2026-105519) · [Microsoft Security Update Guide](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-105519) · [Microsoft Support — Windows Server 2022](https://support.microsoft.com/en-us/servicing/os/windows-server/2026/12/kb5143584-windows-server-2022-security-update) · [Microsoft Support — Windows Server 2025](https://support.microsoft.com/en-us/servicing/os/windows-server/2026/12/kb5143580-windows-server-2025-security-update) · [NIST NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-105519) · [CISA KEV](https://github.com/cisagov/kev-data/blob/develop/known_exploited_vulnerabilities.json).

### FortiManager e FortiAnalyzer — CVE-2026-147577

Falha crítica de autenticação em interfaces administrativas. A exploração confirmada pelo fabricante refere-se a FortiManager; FortiAnalyzer também consta no escopo, sem a mesma confirmação no alerta consultado.

- **Escopo:** FortiManager e FortiAnalyzer, inclusive variantes Cloud quando coincidirem com as versões listadas. Confirme com o fornecedor se a sua implantação Cloud já foi corrigida.
- **Versões afetadas:** 8.0.1 a 8.0.2; 7.6.8.
- **Correção:** 8.0.3 ou posterior corrigida na linha 8.0; 7.6.9 ou posterior corrigida na linha 7.6.
- **Prioridade prática:** Imediata. Se usa uma das versões afetadas, sobretudo com administração acessível a partir de rede não confiável. Nova entrada no KEV em 10/12; já há exploração atribuída ao fabricante em FortiManager. CVSS-base 9,8 conforme dado CNA no NVD.
- Aplique a atualização recomendada no FG-IR-26-290, confira outros avisos do mesmo ramo antes de aprovar a mudança e restrinja acesso de administração a origens confiáveis.
- Se identificar sinais suspeitos, preserve logs e evidências, isole segundo plano de resposta e consulte suporte. Para Cloud, confirme o status com a Fortinet.
- **Fontes:** [Fortinet PSIRT (referenciado por CERT-FR e NHS)](https://www.fortiguard.com/psirt/FG-IR-26-290) · [CERT-FR](https://www.cert.cyber.gouv.fr/alerte/CERTFR-2026-ALE-021/) · [NHS England](https://digital.nhs.uk/cyber-alerts/2026/cc-4913) · [NIST NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-147577) · [CISA KEV](https://github.com/cisagov/kev-data/blob/develop/known_exploited_vulnerabilities.json).

### TeamCity On-Premises — CVE-2026-136858

Falha crítica de autenticação ligada à integridade de agentes de build. O caso foi divulgado anteriormente; o sinal novo é a inclusão no KEV em 10/12.

- **Escopo:** TeamCity instalado em infraestrutura própria sem uma versão corrigida ou patch de segurança aplicável. O TeamCity Cloud não exige ação do cliente segundo a JetBrains.
- **Versões afetadas:** Versões On-Premises anteriores à correção do ramo ou sem patch oficial.
- **Correção:** 2026.1.7; 2026.2.3; 2026.3; Plugin de segurança para versões desde 2021.2, quando aplicável segundo a JetBrains.
- **Prioridade prática:** Imediata. Se o TeamCity ainda não tem correção verificada; priorize acesso externo e builds com segredos de produção. Nova entrada KEV; a plataforma de CI tem impacto potencial em artefatos e credenciais.
- Atualize o servidor para uma versão corrigida. Se não puder, instale o plugin de segurança oficial aplicável e confirme a instalação.
- Se houver suspeita, preserve logs e resultados de builds, verifique artefatos e trate credenciais potencialmente expostas com o time de resposta a incidentes.
- **Fontes:** [JetBrains TeamCity](https://blog.jetbrains.com/teamcity/2026/12/cve-2026-136858/) · [NIST NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-136858) · [CISA KEV](https://github.com/cisagov/kev-data/blob/develop/known_exploited_vulnerabilities.json).

### PAN-OS e Panorama com SAML ativo — CVE-2026-0342

Falha de validação na autenticação SAML, com risco de interrupção e solicitações indevidas. A Palo Alto Networks relata tentativas em dispositivos não corrigidos e sem mitigação.

- **Escopo:** PA-Series, VM-Series e Panorama quando um perfil SAML está configurado e em uso. Veja a matriz e as condições de Prisma Access; Cloud NGFW não está afetado.
- **Versões afetadas:** Linhas PAN-OS 10.2, 11.1, 11.2, 12.1 e 12.2 abaixo da atualização aplicável; Prisma Access conforme boletim.
- **Correção:** 12.2.4-h5; 12.1.11-h1; 11.2.16-h4; 11.1.16-h8; 10.2.18-h16; Outras correções e datas por sublinha no PSIRT; consulte a matriz antes de aplicar.
- **Prioridade prática:** Alta, conforme exposição. Se existe SAML em uso em equipamento afetado, principalmente em serviço de autenticação exposto. Inclusão KEV em 10/12 e tentativas relatadas; CVSS 7,5 v3.1 do NVD, 8,3 v4.0 no boletim do fabricante. Exposição depende da configuração.
- Valide se um perfil SAML está realmente em uso. Atualize para a versão fixa da sua sublinha e aplique apenas as mitigações oficiais compatíveis se não puder atualizar imediatamente.
- Para Prisma Access, confira proteção e atualização com o fornecedor. Não presuma que uma medida se aplica a todos os serviços ou interfaces.
- **Fontes:** [Palo Alto Networks PSIRT](https://security.paloaltonetworks.com/CVE-2026-0342) · [NIST NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-0342) · [CISA KEV](https://github.com/cisagov/kev-data/blob/develop/known_exploited_vulnerabilities.json).


## Seleção ampliada por tecnologia

- **Google: Googlebook OS** — 15 CVE(s) na seleção ampliada.
- **Apache Software Foundation: Apache HTTP Server** — 14 CVE(s) na seleção ampliada.
- **joomboost.com: JoomGrabber extension for Joomla** — 12 CVE(s) na seleção ampliada.
- **joomunited.com: Dropfiles extension for Joomla** — 6 CVE(s) na seleção ampliada.
- **SolarWinds: Web Help Desk** — 4 CVE(s) na seleção ampliada.
- **The OpenNMS Group: Meridian** — 4 CVE(s) na seleção ampliada.
- **Hikvision: HikCentral Professional** — 4 CVE(s) na seleção ampliada.
- **Lenovo: Smartedu PC Application** — 4 CVE(s) na seleção ampliada.
- **Apache Software Foundation: Apache Airflow FAB provider** — 4 CVE(s) na seleção ampliada.
- **Devolutions: PowerShell Universal** — 4 CVE(s) na seleção ampliada.
- **extensionsforjoomla.com: VikAppointments extension for Joomla** — 3 CVE(s) na seleção ampliada.
- **Microsoft: Microsoft.AspNetCore.App.Runtime.win-arm64** — 3 CVE(s) na seleção ampliada.
- **Microsoft: Microsoft.NETCore.App.Runtime.linux-arm** — 3 CVE(s) na seleção ampliada.
- **Progress Software: Kendo UI for jQuery** — 3 CVE(s) na seleção ampliada.
- **holocron-sync: holocron-sync** — 3 CVE(s) na seleção ampliada.
- **Devolutions: CLI** — 3 CVE(s) na seleção ampliada.
- **Go standard library: net/http** — 3 CVE(s) na seleção ampliada.
- **Western Digital: My Cloud OS 3** — 2 CVE(s) na seleção ampliada.

Os registros individuais, referências, níveis e limitações estão no [JSON completo](https://github.com/fabriziorodrigues/radar-de-vulnerabilidades/blob/main/dados/2026-12-11-radar-de-vulnerabilidades.json). Um boletim pode cobrir mais de uma CVE. O pacote Apache HTTP Server 2.4.72 upstream saiu em 09/12; entradas novas no NVD durante esta janela não são um segundo release. Confirme o pacote equivalente com a sua distribuição. [Boletim oficial Apache](https://httpd.apache.org/security/vulnerabilities_24.html).

## Checklist

1. Cruze a lista com seu inventário e marque serviços expostos. No IIS, confira a atualização fora de ciclo por edição do Windows.
2. Use os boletins para confirmar versões e restrições. Em TeamCity e Fortinet, preserve evidências se houver suspeita; não trate a atualização como encerramento de incidente.
3. Confirme efetivação de patch e reinícios exigidos. Documente exceções e use apenas as mitigações adequadas recomendadas pelo fabricante.

## Fontes e metodologia

- Janela de 10/12 às 05h a 11/12 às 05h em Campo Grande (09:00 UTC); início incluído e fim excluído. API NVD 2.0 paginada (1 página de publicação, 2 de modificação), com exclusão de rejeitadas; contagens de publicação e modificação se sobrepõem.
- CISA KEV v2026.12.10, liberado 10/12/2026 às 20:48:33 UTC, com 1.825 registros, conferido no espelho oficial cisagov/kev-data; o endpoint principal recusou a consulta. Quatro inclusões com data civil 10/12.
- FIRST EPSS por CVE em 10/12: 3 escores associados; 0/2 lotes de consulta por seleção responderam, mais uma consulta dos quatro destaques. Campo ausente é nulo, não zero. Probabilidade não substitui o fato de haver inclusão no KEV.
- GitHub Global Security Advisories: 49 avisos revisados retornaram no feed de atualizações no intervalo; 30 também têm publicação no intervalo. O filtro separado de publicação retornou acesso negado nesta coleta; a cobertura de avisos publicados não é completa. Repositórios oficiais undici e AVideo consultados separadamente. Avisos AVideo de 10/12 sem CVE confirmado no recorte ficam fora do JSON.
- Consulta de registros CVE Program/CNA para 149 candidatos selecionados: 109 retornaram estrutura verificada. Foram priorizados escopo e produtos defensivamente úteis, condições e correções confirmadas. Não é exportação integral do NVD; alterações sem novidade defensiva comprovada e registros sem contexto foram omitidos.
- Fornecedores e comunidades: Microsoft MSRC, Fortinet via registro NVD e alertas CERT-FR/NHS, JetBrains, Palo Alto, Apache, notas do GitHub Enterprise Server, dotCMS, FFmpeg, Red Hat, Docker e Google consultados no recorte ou como contexto. O aviso fechado do PingIDM não pôde ser confirmado como novidade. Relato CrowdStrike sobre CVE-2026-142748 é do episódio anterior; consultados os canais Talos, Mandiant, ZDI, Rapid7 e Check Point por novidade pertinente, sem destaque adicional confirmado nesta janela.
- Notas de CVSS: quando há escore-base NVD, ele prevalece; caso contrário usa-se o CNA ou escore do aviso revisado identificado. Risco prático pondera exposição, criticidade do ativo, exploração conhecida e correção aplicável, não só o escore.

Fontes agregadoras: [NVD API 2.0](https://nvd.nist.gov/developers/vulnerabilities) · [CISA KEV — espelho oficial](https://github.com/cisagov/kev-data/blob/develop/known_exploited_vulnerabilities.json) · [FIRST EPSS](https://www.first.org/epss/api) · [GitHub Advisory Database](https://github.com/advisories) · [CVE Program](https://www.cve.org/).
