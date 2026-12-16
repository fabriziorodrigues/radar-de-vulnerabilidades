# Radar das Vulnerabilidades — 16/12/2026

Janela: 15/12/2026, 05h, até 16/12/2026, 05h, Campo Grande/MS (início incluído; fim excluído).

## Resumo executivo

O Firefox 162.0.1 corrige a CVE-2026-151049. Para equipes de infraestrutura, vCenter e ONLYOFFICE Workspace entram na fila imediata se a instalação for afetada: são CVEs anteriores com inclusão no KEV em 15/12. A Apache também divulgou falhas do Tomcat já corrigidas nos ramos mantidos.

## Prioridades

| Produto | CVE | CVSS | Decisão inicial |
|---|---|---|---|
| VMware vCenter | CVE-2026-123903 | 9,8 / 3.1 Broadcom | KEV: cruzar build com VMSA e aplicar patch |
| ONLYOFFICE Workspace | CVE-2026-142119 | 9,8 / 3.1 Airbus CNA | KEV: verificar Linux/Mono e atualizar |
| Firefox | CVE-2026-151049 | 8,8 / 3.1 CISA ADP | Atualizar para 162.0.1 ou correção posterior |
| Apache Tomcat (AJP) | CVE-2026-135329 | Sem nota numérica confirmada | No ramo 10.1, corrigido em 10.1.63 |

## Ações e referências

### VMware vCenter Server — CVE-2026-123903

Falha de autenticação no componente de diretório do vCenter. Instâncias de vCenter nos ramos listados no VMSA; não confundir com a versão do ESXi.

**Ação:** Compare o ramo e o build à matriz VMSA-2026-0011, aplique o pacote correspondente e restrinja o acesso à gerência. Preserve os registros e acione resposta a incidentes se houver sinais.

[Broadcom](https://support.broadcom.com/web/ecx/support-content-notification/-/external/content/SecurityAdvisories/0/39626) · [CVE Program](https://www.cve.org/CVERecord?id=CVE-2026-123903) · [CISA](https://github.com/cisagov/kev-data/blob/develop/known_exploited_vulnerabilities.json)

### ONLYOFFICE Workspace — CVE-2026-142119

Falha de verificação de autenticidade com risco de execução indevida de código. Implantações Workspace em Linux que usam Mono, conforme CISA.

**Ação:** Confirme a plataforma e atualize o Workspace para 12.9.0 ou versão corrigida aplicável. Restrinja acessos desnecessários até corrigir e revise registros diante de indícios.

[ONLYOFFICE](https://www.onlyoffice.com/blog/2026/11/onlyoffice-workspace-12-9) · [CVE Program](https://www.cve.org/CVERecord?id=CVE-2026-142119) · [CISA](https://github.com/cisagov/kev-data/blob/develop/known_exploited_vulnerabilities.json)

### Firefox — CVE-2026-151049

Falha de tratamento de memória no componente de layout. Firefox para desktop, conforme MFSA 2026-142; outros canais requerem seus boletins próprios.

**Ação:** Abra Ajuda > Sobre o Firefox, conclua a atualização disponível e reinicie. Em ambientes gerenciados, verifique a versão efetivamente implantada.

[Mozilla](https://www.mozilla.org/en-US/security/advisories/mfsa2026-142/) · [CVE Program](https://www.cve.org/CVERecord?id=CVE-2026-151049)

### Apache Tomcat (AJP) — CVE-2026-135329

Interpretação inconsistente de requisições no conector AJP. Para o ramo 10.1, o boletim lista 10.1.0-M1 a 10.1.62; consulte os boletins dos outros ramos.

**Ação:** Verifique se usa AJP, isole o conector na rede interna ou desabilite-o se não for necessário e aplique a correção do ramo.

[Apache Software Foundation](https://tomcat.apache.org/security-10.html) · [CVE Program](https://www.cve.org/CVERecord?id=CVE-2026-135329)

## Checklist

1. Confirme produto, ramo, versão real e exposição.
2. Comece pelos ativos afetados no KEV.
3. Teste a atualização, registre a versão final e revise os acessos.
4. Havendo indícios, preserve registros e acione resposta a incidentes.

## Metodologia e cobertura

- NVD API 2.0: 1054 publicações e 2384 registros modificados, dos quais 1330 não foram publicados na janela. Contagens brutas não somáveis; seleção editorial de 4 fichas sem REJECTED.
- Espelho oficial CISA KEV: 2026-12-15T17:48:53.3599Z, dois registros com data de adição 15/12; o catálogo fornece data, não hora de adição por ficha. O instantâneo não cobre todo o fim da janela. Ausência não comprova ausência de exploração.
- FIRST EPSS sem pontuação confirmada para os quatro destaques; nulo não é zero. Fora desses destaques, não se infira inexistência de correção ou de alertas nas demais fontes.
- [NVD API 2.0](https://nvd.nist.gov/developers/vulnerabilities) · [FIRST EPSS](https://www.first.org/epss/) · [JSON da edição](https://github.com/fabriziorodrigues/radar-de-vulnerabilidades/blob/main/dados/2026-12-16-radar-de-vulnerabilidades.json)

O prazo de 18/12 no KEV é da diretriz para agências federais civis dos EUA, não obrigação brasileira. Uma ficha KEV não demonstra incidente na sua organização.
