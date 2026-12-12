# Radar das Vulnerabilidades — 12/12/2026

## Resumo executivo

**Vite entrou no CISA KEV.** A CVE-2026-140097 não é uma falha recém-publicada: o sinal novo é a entrada no catálogo de exploração conhecida em 11/12. Confira dependências e exposição de servidores de desenvolvimento e SSR. Se você só entrega arquivos estáticos, sem esse runtime, o escopo não é o mesmo.

HestiaCP e o datalogger solar Sungrow Logger1000A são os outros destaques: há correções já disponíveis, e a prioridade aumenta se o produto estiver em uma versão afetada e com administração exposta ou compartilhada.

**Janela de Campo Grande:** 11/12 às 05h até 12/12 às 05h, fim excluído. O NVD retornou **368** CVEs publicadas e **1.388** modificadas, das quais **1.020** modificadas sem terem sido publicadas nesta janela. Há **270** CVEs verificadas na seleção editorial expandida e **1** nova entrada KEV.

[Abra o JSON diário, validado pelo esquema v1](https://github.com/fabriziorodrigues/radar-de-vulnerabilidades/blob/main/dados/2026-12-12-radar-de-vulnerabilidades.json).

## Prioridades e ação

| Prioridade prática por condição | Produto | CVE | CVSS base | EPSS | KEV | Ação inicial |
| --- | --- | --- | --- | --- | --- | --- |
| Imediata se exposto no escopo | Vite e Vite+ | CVE-2026-140097 | 9,1 (crítico, v4.0, GitHub CNA) | 2,33% em 2026-12-11 | Nova entrada 11/12 | Identifique uso no servidor e exposição; remova acesso indevido e atualize o ramo. |
| Alta se afetado | Hestia Control Panel | CVE-2026-137009 | 9,9 (crítico, v3.1, GitHub CNA) | Não disponível | Não consta no catálogo consultado | Confirme a versão do painel e aplique a correção; isole a administração quando possível. |
| Alta se afetado | Logger1000A | CVE-2026-125938 | 9,9 (crítico, v4.0, CISA ICS CNA) | Não disponível | Não consta no catálogo consultado | Confirme modelo e firmware com o integrador e atualize em janela coordenada. |

## Detalhes dos destaques

### CVE-2026-140097 — Vite e Vite+

Risco de execução indevida de código em determinados ambientes que executam Vite no lado do servidor, como fluxos de desenvolvimento e SSR. Entrada no catálogo de exploração conhecida em 11/12; a CVE foi publicada em 30/11.

- **Escopo:** Identifique onde a ferramenta realmente executa. Um site estático já publicado, sem servidor de desenvolvimento nem execução SSR afetada, não tem o mesmo escopo. Verifique também Vite+ se estiver no inventário.
- **Versões afetadas:** Vite >= 4.0.0 e < 6.4.6; Vite >= 7.0.0 e < 7.3.8; Vite >= 8.0.0 e < 8.1.7; Vite >= 8.2.0 e < 8.2.5; Vite >= 8.3.0 e < 8.3.7; Vite+ < 1.5.1.
- **Correções:** Vite 6.4.6, 7.3.8, 8.1.7, 8.2.5 ou 8.3.7, conforme a linha; Vite+ 1.5.1; Confira Rolldown 1.2.17 ou posterior compatível para Vite 8.2.5 e 8.3.7; Vite 8.1.7 usa a correção do Rolldown 1.1.7.
- **Confiança e prioridade:** A novidade é inclusão no KEV; o patch já existia. A exposição depende do ambiente, não só da presença no código.
- Inventarie o pacote resolvido e onde ele é executado. Se o servidor de desenvolvimento estiver acessível desnecessariamente, retire essa exposição.
- Atualize para o ramo corrigido, regenere e revise o lockfile, reconstrua a imagem ou ambiente afetado e valide a dependência instalada.
- Se houver indícios de incidente no ambiente exposto, preserve evidências e acione o procedimento de resposta.
- **Fontes:** [Projeto Vite](https://github.com/vitejs/vite/releases/tag/v8.3.7), [Projeto Vite – versões](https://github.com/vitejs/vite/releases), [CVE Program](https://www.cve.org/CVERecord?id=CVE-2026-140097), [NIST NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140097), [CISA KEV](https://github.com/cisagov/kev-data/blob/develop/known_exploited_vulnerabilities.json).

### CVE-2026-137009 — Hestia Control Panel

Falha crítica de escalonamento de privilégios no painel de hospedagem. A condição reportada envolve um usuário já autenticado com poucos privilégios.

- **Escopo:** Instâncias HestiaCP 1.9.0 a 1.9.7. Atenção adicional para hospedagem compartilhada e painel de administração exposto.
- **Versões afetadas:** 1.9.0 a versões anteriores à 1.9.8.
- **Correções:** 1.9.8 ou versão suportada posterior.
- **Confiança e prioridade:** O registro entrou no NVD na janela; a versão corrigida já existia. Não consta no KEV consultado.
- Confira a versão do painel, garanta backup recuperável e atualize para versão suportada com a correção.
- Restrinja o painel a origens administrativas confiáveis quando isso for compatível com a operação. Verifique as demais correções da sua versão antes de aprovar a mudança.
- **Fontes:** [Projeto HestiaCP](https://github.com/hestiacp/hestiacp/releases/tag/1.9.8), [CVE Program](https://www.cve.org/CVERecord?id=CVE-2026-137009), [NIST NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-137009).

### CVE-2026-125938 — Logger1000A

Falha crítica no fluxo de autenticação de equipamento de monitoramento solar. O fabricante e o CNA identificam firmware corrigido.

- **Escopo:** O registro CISA desta CVE identifica Logger1000A. Confirme o modelo e o firmware exatos antes de usar a correção; não generalize para todos os equipamentos da marca.
- **Versões afetadas:** Anterior a LOGGER-SV300.001.00.P065B002.
- **Correções:** LOGGER-SV300.001.00.P065B002 ou posterior aprovado para o modelo.
- **Confiança e prioridade:** Aviso Sungrow revisado em 07/12; NVD publicou o registro no recorte. O firmware corrigido já existia.
- Inventarie firmware e superfície administrativa. Oriente o responsável pelo equipamento a verificar a atualização compatível com o fornecedor ou integrador; execute em janela coordenada.
- Mantenha interfaces de gestão isoladas, acessíveis apenas de origens autorizadas.
- **Fontes:** [Sungrow PSIRT](https://www.sungrowpower.com/en/password-reset-defect-in-logger1000), [CISA ICS](https://www.cisa.gov/news-events/ics-advisories/icsa-26-344-04), [CVE Program](https://www.cve.org/CVERecord?id=CVE-2026-125938), [NIST NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-125938).

## Visão por tecnologia

| Fornecedor/projeto | Produto | CVEs verificadas |
| --- | --- | ---: |
| lxc | incus | 32 |
| FOSSBilling | FOSSBilling | 14 |
| Red Hat | Red Hat Enterprise Linux 10 | 14 |
| OpenIdentityPlatform | OpenAM | 11 |
| hestiacp | hestiacp | 10 |
| e107inc | e107 | 7 |
| DALIBO | PostgreSQL Anonymizer | 6 |
| Iocharger | Iocharger firmware | 5 |
| Tenda India | Tenda A9 N300 Wireless Universal Range Extender | 5 |
| Sungrow | Logger1000A | 4 |
| Receipt-Wrangler | receipt-wrangler | 4 |
| Dynon | SkyView HDX SV-HDX1100 | 4 |
| Imou | LC-TA4D | 4 |
| fastify | fastify | 4 |
| OpenIdentityPlatform | OpenDJ | 3 |
| open5gs | open5gs | 3 |
| Samba | Samba | 3 |
| honojs | hono | 3 |

O número de registros por produto não mede frequência de ataque. Para todas as fichas elegíveis e fontes por CVE, use o JSON da edição.

## Checklist

1. Cruze primeiro as versões e as condições dos boletins com o inventário.
2. Priorize o Vite afetado que realmente executa em ambiente compartilhado ou exposto. Restrinja interfaces de administração do HestiaCP e do equipamento solar.
3. Atualize conforme o ramo ou firmware aplicável; verifique a versão resolvida e a atualização no sistema em execução.
4. Se houver suspeita de incidente, preserve registros e coordene a investigação antes de voltar a expor o ativo.

## Fontes e metodologia

- Recorte: 11/12/2026 às 05h a 12/12/2026 às 05h (America/Campo_Grande), equivalente a 09:00 UTC em ambos os dias. Início incluído, fim excluído. API NVD 2.0: uma página completa de publicadas e uma de modificadas, com rejeitadas excluídas. As consultas se sobrepõem e os números não devem ser somados.
- KEV: versão 2026.12.11, liberada em 11/12 às 20:18:40 UTC, 1.826 registros. Endpoint oficial CISA bloqueou a consulta direta; o espelho oficial cisagov/kev-data respondeu. Uma entrada com data civil 11/12: Vite. Prazo de 14/12 refere-se às agências federais civis dos Estados Unidos; não é obrigação local.
- FIRST EPSS, data preferida 11/12 (último dado disponível quando aplicável): 14 registros da edição com escore, 13/13 lotes respondidos. Ausência de escore é nulo, não zero. EPSS não substitui evidência do KEV.
- CVE Program/CNA: 288/369 registros estruturados obtidos, além de validação de Vite pelo NVD/CISA e pelo mantenedor. O arquivo expande a pauta para 270 CVEs com escopo verificável; elimina duplicatas e registros sem evidência suficiente. Registros só modificados ficam fora se não houver mudança defensiva demonstrada.
- GitHub Global Security Advisories: consultas separadas de publicação e atualização não responderam ou retornaram 504, sem paginação utilizável. Releases e registros CNA atribuídos ao GitHub foram usados quando confirmáveis; os repositórios de advisories de undici e AVideo foram consultados diretamente. Isso não equivale à cobertura do feed global.
- Camada de fornecedores: consultados registros/avisos HestiaCP, Sungrow, Red Hat, Chrome, Apple, Broadcom, dotCMS, GHES, Palo Alto, FFmpeg e listagens Cisco e MSRC (parciais). Ping Identity SECADV202607, Fortinet PSIRT, Ivanti, boletim Android e AWS não tiveram consulta utilizável nesta coleta; não se assume ausência de novidades.
- Camada de pesquisa: consultados Talos, Google Threat Intelligence, TrendAI ZDI, CrowdStrike, Check Point e Microsoft Threat Intelligence, sem outro destaque confirmado sob os critérios desta edição; Rapid7 indisponível nesta coleta. Prioridade editorial não equivale a prevalência no Brasil.
- CVSS: base publicada pelo NVD quando atribuída a NIST; na ausência, CNA, privilegiando a versão mais nova da métrica dessa fonte. Nota técnica, exposição, impacto, exploração conhecida e existência de correção têm funções diferentes.

- [NVD API 2.0](https://nvd.nist.gov/developers/vulnerabilities)
- [CISA KEV: espelho oficial](https://github.com/cisagov/kev-data)
- [FIRST EPSS API](https://www.first.org/epss/api)
- [CVE Program](https://www.cve.org/)
- [Repositório do Radar](https://github.com/fabriziorodrigues/radar-de-vulnerabilidades)
