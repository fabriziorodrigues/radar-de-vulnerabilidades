# Radar das Vulnerabilidades | 09/12/2026

O Cara da Barba • Triagem defensiva • Campo Grande (UTC−04)

**Janela da edição:** 08/12 às 05h até 09/12 às 05h (fim exclusivo). [Dados completos da edição](../../dados/2026-12-09-radar-de-vulnerabilidades.json).

## 1. Resumo executivo

- **Primeiro, identifique FortiAnalyzer e FortiManager expostos.** O registro de Fortinet confirma **CVE-2026-126260**, CVSS 3.1 **9,0 (crítica)** após revisão. As correções para as linhas afetadas são **8.0.1, 7.6.8 e 7.4.12**. Se a administração estiver acessível por rede não confiável, restrinja agora e programe atualização.
- **Chrome 159 estável para desktop:** o boletim de 08/12 nomeia **273 correções de segurança**, **seis críticas** pela classificação do Google. No canal estável, confirme se a versão corrigida chegou e reabra o navegador. O canal Extended Stable tem boletim separado.
- **Patch Tuesday:** a Microsoft publicou o pacote de dezembro em 08/12. Aqui estão destacados o Narrador do Windows e o Entra Connect por caminhos de correção distintos. A Microsoft os marcou como publicamente divulgados e não marcou exploração detectada no CVRF consultado. Os casos anteriores de Exchange e Azure API Management não contam como divulgação inédita de 08/12.
- **294 registros verificados no JSON.** O NVD registrou 2.287 publicações e 3.656 modificações, das quais 1.369 são apenas modificações. O relatório é uma seleção defensiva, não a soma dessas bases.

## 2. Prioridades práticas

| Prioridade | Tecnologia | Registro de referência | Severidade | Próxima ação |
|---|---|---|---|---|
| Imediata se exposto | FortiAnalyzer / FortiManager | CVE-2026-126260 | Crítica · 9 (v3.1, Fortinet (CNA; revisão de 09/12 às 04h55 UTC)) | Restringir administração e instalar o patch da linha |
| Alta se desatualizado | Chrome Stable desktop | CVE-2026-147933 | Crítica · sem CVSS numérico confirmado | Verificar, atualizar e reabrir; 273 CVEs no lote |
| Alta se aplicável | Entra Connect | CVE-2026-20961 | Alta · 7,2 (v3.1, Microsoft CNA) | Revisar no portal de gestão e validar sincronização |
| Planejada após triagem | Narrador do Windows | CVE-2026-135312 | Média · 6,8 (v3.1, Microsoft CNA) | Aplicar o KB correspondente e confirmar a compilação |

## 3. Detalhes defensivos e versão de referência

### Fortinet: a exposição pesa mais que a diferença entre 9,8 e 9,0

O Fortinet CNA revisou seu CVSS v3.1 para **9,0** às 04h55 UTC de 09/12. A consulta NVD devolveu **9,8 atribuído à versão anterior do mesmo CNA**; não é uma segunda nota independente do NIST. A janela cobre a divulgação e a revisão. O escopo oficial inclui os dois produtos nas versões **8.0.0**, **7.6.0 a 7.6.7** e **7.4.0 a 7.4.11**. Cada ramo tem correção própria, indicada acima. Controle acesso às interfaces administrativas fora de redes confiáveis e valide versão e funcionamento depois da manutenção. O catálogo KEV consultado não lista esta CVE. EPSS: não disponível. [Registro do CNA via CVE Program](https://cveawg.mitre.org/api/cve/CVE-2026-126260).

### Chrome: um patch, 273 CVEs verificadas pelo boletim

O anúncio do **Chrome 159** informa **159.0.8154.58** no Linux e **159.0.8154.58/.59** no Windows e macOS, com distribuição progressiva. **Ajuda > Sobre o Google Chrome** permite verificar o status e solicitar reinício quando necessário. A CVE-2026-147933 é um exemplo do conjunto que o Google classificou como crítico; não há número CVSS para ela no boletim. Não extrapole o anúncio para ChromeOS, Android ou outros navegadores derivados. EPSS da CVE citada: não disponível. [Boletim Chrome Releases](https://chromereleases.googleblog.com/2026/12/stable-channel-update-for-desktop_01009249016.html).

### Microsoft: estação de trabalho não é servidor de identidade

**Narrador (CVE-2026-135312):** elevação de privilégio, **6,8** (CVSS v3.1, Microsoft). **KB5135566** é a referência para as linhas 24H2/25H2/26H2 do Windows 11 listadas; em **26H1** a atualização é a **KB5135564**. Outras edições têm pacotes próprios. EPSS: não disponível.  
**Entra Connect (CVE-2026-20961):** elevação de privilégio, **7,2** (CVSS v3.1, Microsoft). Revise as instâncias híbridas e a remediação recomendada no portal do produto. Não foi confirmada uma build pública de correção única; não suponha que o mesmo KB de desktop resolva o caso. EPSS: não disponível. [MSRC CVRF](https://api.msrc.microsoft.com/cvrf/v3.0/cvrf/2026-Dec).

## 4. Visão por tecnologia

- **Chrome:** distribuição por canal e plataforma; confirme a versão em uso, não apenas se baixou.
- **Microsoft:** pacote de Windows por edição; gestão da sincronização híbrida como ação separada.
- **Fortinet:** FortiAnalyzer e FortiManager, uma ação de atualização por linha.
- **Software e ferramentas de pipeline:** o JSON inclui Gogs, driver Node.js do MongoDB, Portainer, Terragrunt e os demais casos revisados elegíveis. As correções Gogs 0.14.4 e do driver MongoDB 7.8.0 já existiam antes deste dia; divulgação no GHSA não indica que esses patches apareceram agora.

## 5. Checklist

1. Cruze o inventário com produtos, versões e exposição, antes de comparar notas.
2. Se localizar um appliance afetado acessível fora da gestão, restrinja o acesso e trate a atualização como prioritária.
3. Implemente as atualizações por linha. Reabra ou reinicie quando solicitado e registre a versão realmente em execução.
4. Confirme a saúde do serviço e apenas então dê o item como encerrado.

## 6. Fontes e metodologia

- Corte 09/12/2026 05h em Campo Grande, fim exclusivo; consulta consolidada após o corte. NVD: publicadas e modificadas em consultas distintas de duas páginas cada, exclusão de rejeitadas e deduplicação por CVE. 2.287 publicadas, 3.656 modificadas, 1.369 só modificadas. Não somar as três contagens.
- CISA direta retornou HTTP 403; espelho oficial fixado no commit 0bfcf5582b321d47569b480c53a27b90f2f35165: catálogo 2026.12.08 de 08/12 17:37:16,9325 UTC, 1.815 CVEs únicas, sem inclusões com dateAdded em 08 ou 09/12 no snapshot. DateAdded é data civil. Ausência não exclui exploração; prazo KEV é orientação federal dos EUA.
- FIRST EPSS: seis lotes na API para a seleção, 16 CVEs com dado. Campo null indica ausência de score retornado, não 0; data segue o próprio retorno.
- GHSA Global Reviewed: 44 publicados e 51 atualizados na janela UTC, per_page=100 em consultas separadas, sem página seguinte. Casos revisados/indexados nessa janela podem ter divulgação e patch anteriores. Avisos sem CVE não entram no JSON v1; em atualizações antigas exige-se mudança defensiva material.
- Chrome Releases: 273 CVEs explicitamente nomeadas no boletim do Chrome 159 estável desktop, 6 classificadas críticas pelo Google. A inscrição no boletim não é nova publicação no NVD. Gravidade sem pontuação no boletim não foi convertida em um CVSS inventado. ChromeOS e Android são canais distintos.
- MSRC: pacote mensal de 08/12 obtido pelo CVRF; dois casos publicamente divulgados sem exploração indicada pelo fornecedor naquele registro. Azure API Management e Exchange com detecção no CVRF foram originalmente comunicados em 03/12 e 06/12; não recontados como novos por aparecer na lista mensal.
- Fortinet: o endpoint FortiGuard retornou HTTP 500 nesse acesso. Registro oficial do Fortinet CNA via CVE Program confirmou escopo, correções e revisão do CVSS v3.1 para 9,0; NVD na série retornou 9,8 atribuído ao próprio CNA em resposta anterior, não avaliação independente do NIST. Priorização não se apoia só na nota.
- Consultas complementares de canal abertas: dotCMS, GitHub Enterprise Server, Undici, AVideo, FFmpeg, Palo Alto, Broadcom, Apple, Android, Cisco Talos, ZDI, Rapid7, CrowdStrike, Check Point e Microsoft Threat Intelligence. Sem evidência suficientemente verificada para incluir novos itens de vídeo desses canais adicionais. Ping Advisory 404 na rota pública, sem acesso ao boletim restrito; Red Hat Security Data, Cisco PSIRT, Ivanti, AWS e Mandiant responderam 403 nesse acesso. Red Hat apareceu em registros NVD sem verificação completa de produto/pacote nesta edição.
- Seleção editorial: Chrome Stable (cobertura integral das CVEs nomeadas pelo fornecedor), mudanças verificadas em appliances de gestão e itens de Windows/Entra com divulgação pública, e avisos de software verificados na base GHSA revisada. NVD/MSRC são universo mais amplo; software não selecionado não foi declarado seguro. Deduplicação contra JSONs públicos anteriores disponíveis (05 a 08/12).

**Fontes:** [NVD API 2.0](https://nvd.nist.gov/developers/vulnerabilities) · [CISA KEV, espelho oficial e revisão fixa](https://github.com/cisagov/kev-data/blob/0bfcf5582b321d47569b480c53a27b90f2f35165/known_exploited_vulnerabilities.json) · [FIRST EPSS](https://www.first.org/epss/api) · [GitHub Reviewed Advisories](https://github.com/advisories) · [Microsoft MSRC](https://api.msrc.microsoft.com/cvrf/v3.0/cvrf/2026-Dec) · [Chrome Releases](https://chromereleases.googleblog.com/2026/12/stable-channel-update-for-desktop_01009249016.html) · [Fortinet CNA via CVE Program](https://cveawg.mitre.org/api/cve/CVE-2026-126260).

Este relatório não comprova incidentes em ambientes específicos. Use os avisos oficiais vigentes e seu inventário para decidir.
