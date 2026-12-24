# Radar de Vulnerabilidades — 24/12/2026

**Janela:** 23/12 às 05h até 24/12 às 05h (America/Campo_Grande, UTC−4; início inclusivo e fim exclusivo).

## Resumo executivo

- NVD: 596 CVEs publicadas e 1.253 modificadas (657 apenas modificadas), após excluir registros rejeitados. As categorias se sobrepõem e não são somadas.
- CISA KEV: quatro inclusões de 23/12, duas do Quantum CatDV Server e duas do Movable Type. Prazo 26/12 para órgãos federais dos EUA, não prazo legal brasileiro.
- Feed desta edição: 934 fichas defensivas distintas (75 críticas, 368 altas, 378 médias, 36 baixas e 77 sem nota no momento da coleta inicial; a nota revisada do LIFF foi complementada no JSON). Consulte o [JSON completo](../../dados/2026-12-24-radar-de-vulnerabilidades.json). Nem toda CVE do recorte tem escopo estruturado ou mudança relevante.
- EPSS: 686 probabilidades na amostra de candidatos NVD; ausentes são indisponíveis, não zero.

## Prioridades defensivas

| Produto | CVE | CVSS (versão, emissor) | KEV | Ação |
|---|---|---|---|---|
| Movable Type | CVE-2026-125615 | 9,3 (4.0, JPCERT/CC) | Sim, 23/12 | Atualizar para a linha suportada mais recente; também confira PowerCMS com seu fornecedor |
| Quantum CatDV Server | CVE-2026-156441 | 9,1 (3.1, MITRE CNA) | Sim, 23/12 | Atualizar a 10.8.1 ou posterior e revisar contas |
| Movable Type | CVE-2026-144980 | 8,7 (4.0, JPCERT/CC) | Sim, 23/12 | Atualizar e revisar eventos de acesso |
| Quantum CatDV Server | CVE-2026-156442 | 8,1 (3.1, NVD) | Sim, 23/12 | Mesma ação do CatDV |
| Amazon Deep Java Library | CVE-2026-158040 | 9,3 (4.0, Amazon CNA) | Não, catálogo consultado | Atualizar a 0.39.0 ou superior |
| Apache APISIX Ingress Controller | CVE-2026-156462 | 8,6 (4.0, Apache CNA) | Não, catálogo consultado | Atualizar a 2.3.0 ou superior se configuração afetada |

## Detalhes e ações

### Movable Type
CVE-2026-125615 e CVE-2026-144980: nova inclusão no KEV de 23/12, com exploração já observada segundo o fabricante. As correções de 22/12 incluem Movable Type 9.3.3, 9.0.13 e 8.8.9; Premium tem matriz própria (9.3.3, 9.0.13, 2.21). Versões descontinuadas também requerem avaliação de migração. PowerCMS, associado à CVE-2026-125615, tem instruções específicas e arquivos de correção para determinadas linhas. Não confunda o pacote de correção do PowerCMS com os números de versão do Movable Type.

Fontes: [Six Apart, 1/12](https://www.sixapart.jp/movabletype/news/2026/12/01-1100.html), [Six Apart, 22/12](https://www.sixapart.jp/movabletype/news/2026/12/22-1100.html), [PowerCMS, atualização 9/12](https://www.powercms.jp/news/cve-2026-125615.html). A atualização da página do fabricante de 24/12 às 15h no Japão está fora do corte de 05h Campo Grande; não é usada como confirmação de novidade nesta edição.

### Quantum CatDV Server
CVE-2026-156441 e CVE-2026-156442: inclusões no catálogo de exploração conhecida de 23/12. Risco para confidencialidade e integridade nas versões anteriores a 10.8.1. Atualize, restrinja a exposição, revise contas e trilha de autenticação; investigue sinais suspeitos sem presumir comprometimento universal. [Quantum boletins](https://www.quantum.com/en/service-support/security-bulletins/) e [downloads](https://www.quantum.com/en/service-support/downloads-and-firmware/catdv/).

### Amazon DJL
CVE-2026-158040: publicação original 22/12, modificada no NVD dentro da janela. Biblioteca de carregamento de modelos de IA, versões >=0.7.0 e <0.39.0. Impacto potencial no processo de carregamento. Atualize ai.djl:api para 0.39.0 ou superior e considere somente modelos confiáveis; confirme derivados. [Aviso AWS 2026-238](https://aws.amazon.com/security/security-bulletins/2026-238-aws/).

### Apache APISIX Ingress Controller
CVE-2026-156462: publicada no NVD dentro da janela. Apenas versões 2.1.0–2.2.0 com admission webhook habilitado. Risco grave ao gateway e aos segredos do cluster. Atualize para 2.3.0 ou posterior; revise políticas de rede. [Aviso Apache](https://lists.apache.org/thread/pf8zvjdsr9g66t6qyk59jgkhhy6pfsg1).

## Checklist
1. Cruce o inventário com produto, versão e condição afetada.
2. Priorize instalações expostas e vulnerabilidades com exploração conhecida. Preserve evidências se suspeitar de comprometimento.
3. Aplique a atualização do fornecedor e valide serviço, permissões e versão efetiva.
4. Registre exceções, prazo interno e responsável; reavalie após atualização de orientação oficial.

## Fontes e metodologia
- [NVD API 2.0](https://nvd.nist.gov/developers/vulnerabilities): dois recortes independentes, paginação; registros rejeitados excluídos, deduplicação por CVE. Seleção de fichas com produto estruturado e verificável; relações CPE complexas ou sem identificação foram excluídas; sem instruções de exploração.
- [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog): acesso direto retornou 403; fallback [repositório oficial](https://github.com/cisagov/kev-data), versão 2026.12.23, lançada 23/12 às 17:48 UTC. Data de inclusão é civil, não hora de exploração. Ausência não exclui exploração.
- [FIRST EPSS](https://www.first.org/epss/api): probabilidade e data conforme API, valores ausentes não são zero.
- [GitHub Global Security Advisories](https://github.com/advisories): consulta API de publicados e atualizados na janela, 555 publicados; filtro de revisados com CVE e alcance defensivo. Avisos LIFF/WsgiDAV foram publicados no catálogo nesta janela, mas corrigidos anteriormente.
- Boletins AWS, Apache, Quantum, Six Apart e PowerCMS verificados nos destaques; Samba verificado, boletim recente de 17/12 não promovido a novidade. A cobertura não é universal. CVSS prefere NVD, senão versão mais recente do CNA/ADP. Endereços de contato não são exportados. Sem comprovação de impacto em organizações brasileiras específicas.
- Feed complementar editorial, não API com SLA. Leia o aviso oficial de cada produto antes de agir.

Gerado em 24/12/2026, America/Campo_Grande.
