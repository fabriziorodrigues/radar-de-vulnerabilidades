# Radar de Vulnerabilidades | Relatório diário de 04/12/2026
O Cara da Barba · Triagem defensiva · Horário de Campo Grande (UTC−04)
**Janela de publicação no NVD:** 03/12, 08h27 a 04/12, 08h27. **Consulta:** 04/12, após 11h45. O total inclui apenas registros publicados na janela; não inclui registros apenas modificados nesse intervalo.

## 1. Resumo executivo
- **544 registros publicados no NVD:** 7 rejeitados, excluídos da distribuição. Dos **537 válidos**: 34 críticos, 177 altos, 224 médios, 64 baixos e 38 sem pontuação. Recontagem direta da API, usando um único escore por CVE com a regra abaixo.
- **Alerta mais urgente:** Acronis Backup para hospedagem, **CVE-2026-87887**, 7,5. No KEV da CISA desde 03/12; prazo de 17/12 no catálogo, no contexto da diretiva federal dos EUA, não um prazo regulatório brasileiro. Se o produto estiver no seu ambiente, não espere até essa data para agir.
- **Outras ações que valem hoje:** verificar os servidores Veeam que atendem às condições do KB4948 e confirmar a versão efetivamente implantada das dependências DOMPurify e certifi.
- CVSS indica severidade técnica. EPSS é uma estimativa de probabilidade de exploração nos próximos 30 dias, não prevalência observada. Evidência de exploração conhecida (KEV), exposição, dependências e criticidade dos ativos ficam acima de um ranking cego por nota.

## 2. Vulnerabilidades prioritárias
Todos os EPSS da tabela são do dia 04/12/2026, em percentual, arredondados. “—” em KEV significa que não foi localizada entrada no catálogo consultado; não prova ausência de exploração. N/D não significa zero.

| CVE | Produto / escopo de triagem | CVSS | KEV | EPSS | Ação defensiva |
| --- | --- | --- | --- | --- | --- |
| [2026-87887](https://nvd.nist.gov/vuln/detail/CVE-2026-87887) | Acronis Backup para cPanel/WHM ou Plesk em Linux | 7,5 · 3.0 | **Sim** | 1,84% | Seguir SEC-12645 para o build instalado e verificar indícios de incidente. |
| [2026-108144](https://nvd.nist.gov/vuln/detail/CVE-2026-108144) | Veeam B&R 13 em Windows com registro pendente no Enterprise Manager | 9,5 · 4.0 | — | 0,53% | Atualizar para 13.1.2, build 13.1.2.57, ou posterior conforme KB4948. |
| [2026-108145](https://nvd.nist.gov/vuln/detail/CVE-2026-108145) | Veeam B&R 13; permissões operacionais de backup | 9,4 · 4.0 | — | 0,64% | Aplicar KB4948 e revisar concessões de privilégio. |
| [2026-133300](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-133300) | Azure Center for SAP Solutions; serviço gerenciado | 10,0 · 3.1 | — | 1,39% | Consultar orientação da Microsoft e confirmar se há ação do cliente. |
| [2026-139934](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-139934) | Azure API Management; serviço gerenciado | 9,8 · 3.1 | — | 1,50% | Conferir a aplicabilidade no MSRC. Não presumir patch local. |
| [2026-118743](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-118743) | Microsoft Copilot; serviço gerenciado | 9,6 · 3.1 | — | 1,15% | Conferir no MSRC se a edição ou o serviço usado exige ação. |
| [2026-121827](https://nvd.nist.gov/vuln/detail/CVE-2026-121827) | ManageEngine Applications Manager | 9,8 · 3.1 | — | N/D | Confirmar build e atualização no aviso do fornecedor; restringir acesso de administração enquanto corrige. |
| [2026-108183](https://nvd.nist.gov/vuln/detail/CVE-2026-108183) | IBM i, componente Advanced Job Scheduler | 9,8 · 3.1 | — | 1,20% | Conferir a correção e os pré-requisitos por versão no boletim IBM. |
| [2026-143966](https://nvd.nist.gov/vuln/detail/CVE-2026-143966) | WordPress, Nik Voice Ticketing AI | 9,3 · 4.0; 9,8 · 3.1 | — | 0,86% | Confirmar a versão corrigida e atualizar; se indisponível, desativar ou remover conforme a necessidade operacional. |
| [2026-144304](https://nvd.nist.gov/vuln/detail/CVE-2026-144304) | Python certifi anterior à remoção das raízes emSign | 9,1 · 4.0 | — | 0,35% | Usar 2026.10.18 ou versão posterior; reconstruir e implantar imagens. |
| [2026-133005](https://camel.apache.org/security/CVE-2026-133005.html) | Integrações Apache Camel com camel-redis | 8,8 · 3.1 | — | 1,37% | Aplicar a versão corrigida da sua linha: 4.18.6, 4.22.3 ou 4.24.0, conforme manifesto Apache. |
| [2026-137848](https://nvd.nist.gov/vuln/detail/CVE-2026-137848) | Zimbra; componente de arquivamento | 8,8 · 3.1 | — | 0,57% | Verificar a atualização aplicável e revisar o escopo das contas delegadas. |
| [2026-144665](https://nvd.nist.gov/vuln/detail/CVE-2026-144665) | Supabase Studio | 8,6 · 4.0; 8,8 · 3.1 | — | 0,55% | Conferir a imagem corrigida da distribuição e atualizar a instância gerenciada por você. |
| [2026-136988](https://nvd.nist.gov/vuln/detail/CVE-2026-136988) | WooCommerce; Extra Product Options & Add-Ons | 8,1 · 3.1 | — | 0,64% | Confirmar o release corrigido e atualizar ou remover o plugin afetado. |
| [2026-144292](https://nvd.nist.gov/vuln/detail/CVE-2026-144292) | DOMPurify em cenário de limpeza de templates | 7,6 · 4.0 | — | 1,17% | Atualizar para 3.5.0 ou posterior e republicar o bundle. |

## 3. Detalhes dos destaques do vídeo
1. **DOMPurify:** o problema compromete a limpeza de conteúdo em um cenário de templates. Confirme a biblioteca no lockfile e no bundle publicado, atualize e rode testes de regressão. O pacote oficial corrigido é o [3.5.0](https://github.com/cure53/DOMPurify/releases/tag/3.5.0).
2. **certifi:** o registro chegou ao NVD na janela, mas a [release corretiva 2026.10.18](https://github.com/certifi/python-certifi/releases/tag/2026.10.18) já existia. Não desative a validação de TLS como atalho. Atualize as dependências e reimplante os artefatos, inclusive contêineres.
3. **Veeam:** no cenário descrito, o problema pode conceder privilégios de administração de backup. O [KB4948](https://www.veeam.com/kb4948) delimita esta CVE a Windows com registro do Enterprise Manager pendente e dá o caminho de atualização. Confirme o build, controle a mudança e teste uma restauração.
4. **Acronis:** o problema pode expor informações do ambiente de backup. O [alerta oficial canadense](https://www.cyber.gc.ca/en/alerts-advisories/acronis-security-advisory-av26-1230) lista no cPanel/WHM Linux builds anteriores a 1.9.3.1031 e a versão 1.9.4, e no Plesk Linux builds anteriores a 1.8.12.659. Consulte [SEC-12645](https://security-advisory.acronis.com/advisories/SEC-12645) antes de alterar a versão, sobretudo no ramo 1.9.4: não presuma que a numeração mais alta contém a correção. Verifique registros e alterações imprevistas antes de descartar evidências. Exploração conhecida não significa que seu ambiente tenha sido atingido.

## 4. Visão por tecnologia
- **Hospedagem e backup:** Acronis e Veeam; inventário, patch por ramo e teste de restauração.
- **Código e integrações:** DOMPurify, certifi e Apache Camel; atualizar lockfiles e imagens, reconstruir e publicar.
- **SaaS e nuvem:** os três registros Microsoft na tabela; confirmar a ação do cliente no MSRC, em vez de extrapolar o CVSS.
- **CMS, gestão e colaboração:** plugins WordPress/WooCommerce, ManageEngine, Supabase Studio, IBM i e Zimbra; confirmar primeiro produto, edição, componente e versões de fato implantadas.

## 5. Checklist de correção
- [ ] Localizar instâncias Acronis afetadas e aplicar o roteiro do fornecedor; priorizar serviços expostos.
- [ ] Conferir versão e condição do Veeam Windows; atualizar e testar restauração.
- [ ] Atualizar dependências e verificar que o build novo foi efetivamente implantado.
- [ ] Conferir escopo dos avisos de nuvem e componentes de terceiros nos canais oficiais.
- [ ] Registrar janela, responsável e evidências da correção; se houver sinal concreto de incidente, preservar registros e seguir o processo formal de resposta.

**LGPD:** uma CVE não é por si só um incidente nem aciona automaticamente comunicação à ANPD. Se houver incidente com dados pessoais que possa causar risco ou dano relevante, o controlador deve avaliar a comunicação conforme [orientação da ANPD](https://www.gov.br/anpd/pt-br/canais_atendimento/agente-de-tratamento/comunicado-de-incidente-de-seguranca-cis).

## 6. Fontes e método
- [API NVD 2.0](https://nvd.nist.gov/developers/vulnerabilities): publicação de 03/12 às 12h27Z a 04/12 às 12h27Z. Retornou 544 e todos os registros vieram na página. Excluídos 7 com status Rejected. Para distribuição, escolheu-se primeiro a avaliação do NVD quando disponível, senão a avaliação publicada pelo CNA, priorizando v4.0, v3.1, v3.0 e depois v2 dentro dessa escolha; apenas uma nota por registro. CVSS 9–10 crítico; 7–8,9 alto; 4–6,9 médio; 0,1–3,9 baixo. A tabela explicita versões diferentes quando os dois escores aparecem.
- [CISA KEV, JSON oficial](https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json), versão 2026.12.03: CVE-2026-87887 adicionado em 03/12. A data KEV é separada da data NVD. Lista consultada não é lista de vítimas.
- [FIRST EPSS](https://www.first.org/epss/): consulta do dia 04/12 retornou 14 das 15 CVEs da seleção. As notas do CVSS têm as versões indicadas; o EPSS não é usado para rebaixar um KEV confirmado.
- Correções e ressalvas: avisos oficiais vinculados acima. Este boletim não testa exploração ou exposição de sistemas de terceiros.
