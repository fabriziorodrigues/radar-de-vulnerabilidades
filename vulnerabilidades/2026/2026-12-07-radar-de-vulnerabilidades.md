# Radar das Vulnerabilidades — 07/12/2026

**Janela:** 6 de dezembro às 05h a 7 de dezembro às 05h, fim exclusivo, em Campo Grande (UTC−04).

## Resumo executivo

- **Assinador Serpro:** inventarie as estações e atualize versões anteriores à **4.6.0** pelo canal oficial. As três CVEs entraram no NVD em 6/12; a atualização de base é de **29/10**, não um patch lançado hoje. Não há evidência aqui de fraude em assinaturas nem de comprometimento geral da ICP-Brasil.
- **Octopus Server:** se autogerenciado e usa Active Directory, aplique o build corrigido do ramo. O fabricante exclui Octopus Cloud deste aviso.
- **OpenSAML, MediaTek e WordPress:** corrija por versão e por fornecedor. No celular, identifique o modelo e aplique o patch oficial quando disponibilizado pelo fabricante ou operadora.
- **Cobertura:** 539 publicadas, 615 modificadas no NVD e 76 modificadas sem publicação na janela. A seleção defensiva contém **111 CVEs**. [Dados completos em JSON](https://github.com/fabriziorodrigues/radar-de-vulnerabilidades/blob/main/dados/2026-12-07-radar-de-vulnerabilidades.json).

## Prioridades por exposição

| Produto | CVE | Severidade técnica | Atualização / decisão |
|---|---|---|---|
| Assinador Serpro | CVE-2026-145826 | 9,1 crítico, CVSS 4.0 (VulnCheck) | 4.6.0 ou posterior suportada. Verificar a versão instalada antes do uso. |
| Assinador Serpro | CVE-2026-145827 / CVE-2026-145828 | 5,3 / 6,0 médios, CVSS 4.0 (VulnCheck) | Mesma atualização; validar sites integrados em teste. |
| Octopus Server | CVE-2026-144700 | 8,3 alto, CVSS 4.0 (Octopus Deploy) | 2026.2.13759 ou 2026.3.16213, conforme ramo. Para autogerenciado com AD. |
| OpenSAML C++ | CVE-2026-145755 | 9,1 crítico, CVSS 4.0 (MITRE) | Biblioteca 3.3.2; no Shibboleth SP Windows, 3.6.1. Em Linux, verificar pacote da distribuição. |
| Transformers | CVE-2026-145808 | 8,7 alto, CVSS 4.0 (VulnCheck) | 5.25.0 ou posterior suportada. Conferir a política de modelos no servidor. |
| Mycodo | CVE-2026-145811 | 8,8 alto, CVSS 4.0 (VulnCheck) | 8.18.0 ou posterior suportada. Restringir acesso à rede de gestão. |
| MediaTek | CVE-2026-68592 e demais do boletim | Severidade por CVE; classificação crítica no boletim para CVE-2026-68592 | Verificar chipset, fabricante, firmware e atualização de segurança do modelo. |
| All-in-One WP Migration | CVE-2026-136104 | 8,8 alto, CVSS 3.1 (Patchstack) | Atualizar para 7.114 ou posterior, com backup e teste de restauração. |

## Checklist
1. Confirme software, versão, arquitetura, exposição e função no inventário. Não teste exploração.
2. Baixe apenas pelo fabricante/projeto ou repositório oficial da distribuição; aplique em janela com plano de retorno.
3. Valide o serviço funcional: assinatura de teste, autenticação, restrição de modelo, ou restauração de um backup, conforme o ativo.
4. Se houver sinais de incidente, preserve evidências e siga a resposta de incidentes da organização.

## Fontes e metodologia
- [NVD API 2.0](https://nvd.nist.gov/developers/vulnerabilities)
- [CISA KEV (espelho oficial)](https://github.com/cisagov/kev-data)
- [FIRST EPSS](https://www.first.org/epss/api)
- [GitHub Global Security Advisories](https://github.com/advisories)
- [Notas Assinador 4.6.0](https://artefatos-assinador.serpro.gov.br/downloads/4.6.0/RELEASE_NOTES_4.6.0.md)
- [Boletim Octopus](https://advisories.octopus.com/post/2026/sa2026-31/)
- [Boletim MediaTek](https://www.mediatek.com/product-security-bulletin/December-2026)
- [Aviso OpenSAML](https://shibboleth.net/community/advisories/secadv_20261130.txt)
- [Transformers 5.25.0](https://github.com/huggingface/transformers/releases/tag/v5.25.0)
- [Mycodo 8.18.0](https://github.com/kizniche/Mycodo/releases/tag/v8.18.0)
- [Patchstack (CNA)](https://patchstack.com/database/)

- Janela 06/12 05:00 a 07/12 05:00 America/Campo_Grande (09:00 UTC). NVD API 2.0, publicadas e modificadas separadas; contagens de entradas não rejeitadas, sem somá-las como novas.
- CISA KEV: espelho oficial cisagov/kev-data, catálogo 2026.12.04 (2026-12-04T18:49:17.5459Z), 1814 registros únicos; endpoint direto indisponível. Zero adições visíveis nas datas 06/12 e 07/12 no catálogo observado; ausência não prova falta de exploração.
- FIRST EPSS: consulta por CVE; 2 com score identificado. Campos faltantes permanecem null, não probabilidade zero.
- GHSA: consultas de publicação e atualização independentes. Atualizações de revisão sem nova versão, escopo, ação ou exploração documentada não foram promovidas.
- Fontes abertas para os itens: Serpro, MediaTek, Octopus Deploy, Hugging Face, Shibboleth, Mycodo e Patchstack/CNA. Triagem adicional por busca de avisos indexados: MSRC, GitHub Enterprise Server, dotCMS, Ping Identity, FFmpeg, Red Hat, Cisco, Fortinet, Palo Alto, Android, Talos, ZDI, Rapid7, Google/Mandiant, CrowdStrike e Check Point. Sem justificativa para incluir novos itens dessas buscas no fechamento; isso não equivale a validação completa por fornecedor. SECADV202607 não usado; ausência de novidade confirmada.
- Lote do kernel aparece no NVD; não foram incorporados registros sem vinculação de pacote/ramo distribuído a uma ação específica verificada nesta edição. Não extrapole versões de kernel upstream para pacotes de distribuição.
- MediaTek: severidade textual do fabricante pode existir sem CVSS numérico. Chipsets constam em escopo; versões de firmware e liberação dependem do fabricante do aparelho.
- Um registro por CVE; itens que compartilham atualização foram agrupados só no texto/vídeo. Destaques não esgotam o JSON.
- GitHub Global Security Advisories (published, API padrão): 530 registros em 6 páginas; paginação completa. Consulta reviewed em separado: 0.
- GitHub Global Security Advisories (updated, API padrão): 568 registros em 6 páginas; paginação completa. Consulta reviewed em separado: 4.

Lotes no JSON: MediaTek: 79, Ecossistema WordPress: 25, Serpro: 3, Shibboleth Consortium: 1, Mycodo: 1, Hugging Face: 1, Octopus Deploy: 1.
