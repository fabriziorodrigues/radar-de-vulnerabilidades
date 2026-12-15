# Radar das Vulnerabilidades | 15/12/2026

**Janela:** 14/12/2026 05h00 (inclusive) a 15/12/2026 05h00 (exclusive), America/Campo_Grande (UTC−04:00).

## Resumo executivo

- **880** publicadas no NVD, **2176** modificadas e **1296** somente modificadas. **849** fichas no [JSON versionado](../../dados/2026-12-15-radar-de-vulnerabilidades.json), das quais **40** críticas, **185** altas, **246** médias, **65** baixas, **0** sem severidade pela escala CVSS e **313** sem nota utilizável.
- **Apple:** confira a atualização de segurança oferecida ao seu aparelho. Os boletins confirmam iOS/iPadOS **27.3** e **26.7.4** para suas linhas e modelos aplicáveis. Use Ajustes > Geral > Atualização de Software. São dois ramos, não duas instalações obrigatórias.
- **Empresas:** se você opera Trellix HX Console, comece pela versão e exposição da console. Em times de aplicações, identifique também Apache CXF/JMS e Google MCP Toolbox no inventário antes de iniciar o rollout.
- **KEV:** nenhuma inclusão observada no espelho disponível; o catálogo é de 11/12, anterior à janela. **EPSS:** 0 fichas têm valor confirmado na data indicada por ficha. Nem CVSS nem EPSS comprovam exploração.

## Prioridades condicionais

| Produto | CVE | CVSS | O que decidir |
|---|---|---|---|
| Trellix HX Console | [CVE-2026-13403](https://www.cve.org/CVERecord?id=CVE-2026-13403) | 10,0 · 4.0 · Trellix | Identifique a versão da console e seus caminhos de acesso legítimos. |
| Apache CXF · transporte JMS | [CVE-2026-135912](https://www.cve.org/CVERecord?id=CVE-2026-135912) | 9,8 · 3.1 · CISA ADP | Verifique a versão resolvida das dependências da aplicação e se CXF/JMS faz parte da arquitetura. |
| MCP Toolbox | [CVE-2026-115487](https://www.cve.org/CVERecord?id=CVE-2026-115487) | 9,5 · 4.0 · Google | Identifique a versão implantada, não apenas a da estação local. |
| iOS / iPadOS · Model I/O (também macOS e visionOS) | [CVE-2026-132323](https://www.cve.org/CVERecord?id=CVE-2026-132323) | 8,8 · 3.1 · CISA ADP | No iPhone ou iPad, faça backup e consulte Ajustes → Geral → Atualização de Software. |

Use a ordem como ponto de partida apenas se o componente se aplicar ao seu ambiente; adiante primeiro o que você realmente opera e o que está mais exposto.

## Escopo, correções e próximas ações

### Trellix HX Console · CVE-2026-13403

Falha crítica pode comprometer a execução de ações na console de gerenciamento. HX Console 10.0.5 ou anterior segundo o CNA Trellix. Escopo da console, não de todos os agentes Trellix. Versão corrigida não confirmada nesta coleta.

- **Correção:** versão corrigida não confirmada na coleta; revise exposição e consulte o boletim. **EPSS:** indisponível. **KEV:** fora do catálogo consultado.
- **Ação:** Identifique a versão da console e seus caminhos de acesso legítimos. Até confirmar correção com o boletim, restrinja o acesso à rede administrativa autorizada conforme a arquitetura; valide que o monitoramento legítimo continua funcionando. Procure indícios de acesso atípico nos registros da console e, se encontrados, preserve evidências e acione resposta a incidentes.
- **Fontes:** [Trellix · artigo 000015975](https://support.trellix.com/s/article/000015975) · [CVE Program](https://www.cve.org/CVERecord?id=CVE-2026-13403)

### Apache CXF · transporte JMS · CVE-2026-135912

Falha de segurança na camada que processa mensagens em integrações JMS. A aplicabilidade depende do uso de JMS e do provedor de mensagens; o boletim exclui implementações limitadas aos tipos primitivos aplicáveis. Não se aplica automaticamente a toda API Java.

- **Correção:** 4.2.5; 4.1.10; 3.6.14. **EPSS:** indisponível. **KEV:** fora do catálogo consultado.
- **Ação:** Verifique a versão resolvida das dependências da aplicação e se CXF/JMS faz parte da arquitetura. Atualize pela linha suportada indicada pela Apache e teste o fluxo de mensagens em ambiente de homologação.
- **Fontes:** [Apache CXF · índice de boletins de segurança](https://cxf.apache.org/security-advisories.html) · [CVE Program](https://www.cve.org/CVERecord?id=CVE-2026-135912)

### MCP Toolbox · CVE-2026-115487

Falha de verificação de autorização pode ampliar acesso a ferramentas configuradas. Instâncias do Google MCP Toolbox para bancos de dados com versão incluída no registro. Não é uma falha genérica do protocolo MCP nem de todos os produtos Google.

- **Correção:** 1.15.0. **EPSS:** indisponível. **KEV:** fora do catálogo consultado.
- **Ação:** Identifique a versão implantada, não apenas a da estação local. Atualize para 1.15.0 ou versão posterior suportada; valide permissões e o acesso esperado em homologação com contas autorizadas.
- **Fontes:** [Google · MCP Toolbox v1.15.0](https://github.com/googleapis/mcp-toolbox/releases/tag/v1.15.0) · [CVE Program](https://www.cve.org/CVERecord?id=CVE-2026-115487)

### iOS / iPadOS · Model I/O (também macOS e visionOS) · CVE-2026-132323

Falha de memória no componente Model I/O, corrigida nos pacotes de segurança de 14/12. As linhas corrigidas variam por sistema e modelo. A ficha não indica incidente; a nota 8,8 foi publicada pela CISA ADP no registro CVE, não no boletim da Apple.

- **Correção:** iOS / iPadOS 27.3; iOS / iPadOS 26.7.4; macOS Golden Gate 27.3; macOS Tahoe 26.7.4; macOS Sequoia 15.8.4; visionOS 27.3. **EPSS:** indisponível. **KEV:** fora do catálogo consultado.
- **Ação:** No iPhone ou iPad, faça backup e consulte Ajustes → Geral → Atualização de Software. Instale a atualização oficial oferecida para o dispositivo; confira a versão após reiniciar. Em lote corporativo, valide a versão por linha/modelo e registre os que ficaram sem atualização.
- **Fontes:** [Apple · iOS/iPadOS 27.3](https://support.apple.com/en-us/150141) · [Apple · iOS/iPadOS 26.7.4](https://support.apple.com/en-us/150142) · [Apple · macOS Golden Gate 27.3](https://support.apple.com/en-us/150143) · [Apple · macOS Tahoe 26.7.4](https://support.apple.com/en-us/150144) · [Apple · macOS Sequoia 15.8.4](https://support.apple.com/en-us/150145) · [Apple · visionOS 27.3](https://support.apple.com/en-us/150148) · [Apple · atualizar iPhone/iPad](https://support.apple.com/pt-br/118575) · [CVE Program](https://www.cve.org/CVERecord?id=CVE-2026-132323)

## Visão por tecnologia

- **Apple:** 332 fichas no JSON, agrupadas no relatório pelo mesmo esforço de atualização. Cada CVE conserva versões e referências próprias quando verificadas. Confira também macOS e Safari no boletim correspondente.
- **Aplicações e bibliotecas:** ToolJet 4.0.11-lts e a atualização indicada pela AWS para seu projeto Defect Detection Application constam no feed. O aviso é do projeto, não de toda a AWS.
- **Infraestrutura e IoT:** confirme modelo e firmware antes de agendar ação. O registro da câmera D-Link DCS-6501LH cita o firmware 3.03.02; não há correção confirmada aqui. Revise o suporte do produto e mantenha a gestão fora da internet.
- **CMS, plugins e outros pacotes:** use fornecedor, produto, versão, correção e referências do JSON para mapear só o que existe no ambiente.

## Checklist defensivo

1. Cruze o boletim com produto, versão, configuração e função do ativo em seu inventário.
2. Priorize o que for aplicável, exposto e com maior impacto operacional.
3. Use atualizações e mitigações do fornecedor. Preserve registros antes de investigar suspeitas.
4. Valide os fluxos legítimos após a mudança e documente exceções.

## Fontes e metodologia

- NVD API 2.0 com paginação: 880 publicadas, 2176 modificadas e 1296 somente modificadas. Consultas distintas; não somar como novas.
- Histórico de edições 10–14/12 deduplicado. Excluídas 7 publicações rejeitadas, 5 IDs já entregues e 19 registros sem identificação inequívoca de fornecedor e produto. Alterações somente de metadados não foram tratadas como descobertas ou repetidas sem efeito defensivo novo demonstrado.
- CISA KEV: espelho oficial 2026.12.11 (2026-12-11T20:18:40.5654Z, 1826 entradas). Nenhuma adição 14–15/12 observada nesse catálogo anterior à janela. O espelho pode ter defasagem; ausência não prova falta de exploração.
- FIRST EPSS: 0 fichas com dado confirmado (sem registro no recorte consultado). Procuradas as datas 14 e 13/12; null não é zero.
- GitHub Global Security Advisories: 7 publicados e 20 atualizados com filtro revisado na janela. Advisory não equivale a CVE nova; avisos antigos/revisões sem mudança defensiva não foram duplicados, e entradas sem CVE não integram este schema.
- CVE Program e boletins dos fornecedores confirmaram produto, escopo e versões nos destaques. Em CVSS, prefere-se NVD e depois CNA; CISA ADP identificada no registro é usada como fonte secundária explícita quando essas notas faltam. Um escore por CVE. Ausência de nota ou fix confirmado fica null.
- Camadas complementares: Apple, Apache CXF, Google MCP Toolbox, AWS, Red Hat e índices Chrome Releases, Talos, ZDI, MSRC, FFmpeg, Fortinet, Palo Alto, Broadcom, Undici, GitHub Enterprise Server, Rapid7, CrowdStrike, Check Point e Unit 42 consultados como descoberta; somente fontes com escopo confirmado entraram nas fichas. Sem cobertura integral garantida.
- Lacunas: conteúdo integral de Trellix 000015975, Ping SECADV202607, AVideo, Cisco, Ivanti, GTIG e CERT.br não confirmado nesta varredura. Índices amplos não sustentam afirmar zero eventos; listas, métricas e datas de publicação podem mudar.
- O relatório e o JSON têm o mesmo recorte. As fichas são triagem, não contagem de incidentes. Alguns ramos usam backports; confirme com o distribuidor. Publicação NVD pode ser posterior ao boletim ou à versão corrigida.

- [NVD API 2.0](https://nvd.nist.gov/developers/vulnerabilities) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [Espelho oficial utilizado](https://raw.githubusercontent.com/cisagov/kev-data/develop/known_exploited_vulnerabilities.json) · [FIRST EPSS](https://www.first.org/epss/api) · [GitHub Global Security Advisories](https://docs.github.com/en/rest/security-advisories/global-advisories) · [CVE Program](https://www.cve.org/).
