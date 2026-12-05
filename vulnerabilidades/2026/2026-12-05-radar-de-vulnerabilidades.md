# Radar de Vulnerabilidades | 05/12/2026

O Cara da Barba · Triagem defensiva · Campo Grande (UTC−04)

## Resumo executivo

**Prioridade: Azure API Management Classic.** A CVE-2026-139934 apareceu na edição anterior. O fato novo é sua inclusão em **04/12** no catálogo CISA KEV, que registra exploração conhecida. A Microsoft informa que corrigiu a plataforma em **19/11**, mas a correção não invalida credenciais já expostas. Quem usa os planos Classic citados no aviso deve verificar a notificação no Azure Service Health e, se a instância estiver no escopo de exposição, seguir a orientação de rotação e investigação.

**PingIDM:** outras duas entradas no KEV são falhas de permissões. Confirme a versão implantada, aplique o procedimento do fornecedor e revise os registros de auditoria. Não encerre a triagem apenas porque a atualização foi instalada.

## Janela e volume

Janela NVD: **04/12/2026 às 05h00 inclusive até 05/12/2026 às 05h00 exclusive**, Campo Grande. Em UTC: 04/12 09h00 até 05/12 09h00. Consulta na manhã de 05/12.

- **619 publicados no NVD**, excluídos os rejeitados: 33 críticos, 171 altos, 247 médios, 45 baixos e 123 sem nota aplicável.
- **1.761 modificados**, excluídos os rejeitados: 619 também foram publicados na janela e 1.142 são de publicação anterior. Uma modificação não significa uma nova vulnerabilidade.
- **3 entradas com data de inclusão 04/12 no KEV**, em dois produtos. O KEV expõe a data civil da inclusão, não o horário; esse recorte não equivale à janela de 24 horas do NVD. As três já tinham registro NVD antes da abertura da janela.

## Prioridades para equipes com produtos no inventário

| Prioridade prática | Produto e CVE | Severidade técnica | KEV | EPSS (04/12) | Próxima ação |
| --- | --- | --- | --- | --- | --- |
| Imediata se exposto | Azure API Management Classic · [CVE-2026-139934](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-139934) | Crítica · 9,8 · CVSS 3.1 · Microsoft | Sim | 1,50% | Verificar exposição no Azure Service Health. Para instância exposta, trocar credenciais pertinentes e investigar. |
| Imediata se afetado | PingIDM · [CVE-2026-80325](https://www.cve.org/CVERecord?id=CVE-2026-80325) | Crítica · 9,9 · CVSS 3.1 · NVD | Sim | 0,70% | Atualizar e validar os ajustes de configuração exigidos pelo boletim. |
| Imediata se afetado | PingIDM · [CVE-2026-80326](https://www.cve.org/CVERecord?id=CVE-2026-80326) | Alta · 8,8 · CVSS 3.1 · NVD | Sim | 0,61% | Conferir a faixa afetada, corrigir e revisar permissões e auditoria. |

**Não deixe a nota decidir sozinha.** As três entradas do KEV indicam exploração conhecida, não comprometimento no seu ambiente. O EPSS estima probabilidade de exploração nos próximos 30 dias, não mede prevalência nem cancela uma evidência já registrada. O prazo de **07/12** nas três entradas se refere à orientação federal dos EUA; não é um prazo regulatório brasileiro.

## Detalhes e ações por tecnologia

### Ping Identity · PingIDM

As duas falhas afetam controles de permissão. A CVE-2026-80326 inclui linhas antigas que não constam no registro da CVE-2026-80325. Faça a correspondência de **cada CVE** com o inventário: os registros da CNA discriminam as versões e o [boletim SECADV202607](https://support.pingidentity.com/s/article/PingIDM-SECADV202607) contém o procedimento por linha (pode exigir login).

As notas públicas listam **8.1.2, 8.0.3 e 7.5.4** como versões de manutenção nas respectivas linhas, não como autorização para pular o procedimento do boletim. Em instalações atualizadas, confirme e aplique os ajustes de configuração pertinentes; em linhas antigas, valide com o fornecedor a migração ou mitigação suportada. Enquanto corrige, reduza a exposição administrativa conforme a política da organização. Preserve a auditoria e verifique alterações inesperadas de privilégios e contas.

### Microsoft Azure · API Management Classic

É uma falha de autorização com potencial de conceder privilégios administrativos. A Microsoft orienta clientes com **Classic Developer, Basic, Standard ou Premium** a consultar a notificação de **24/11** para confirmar se a instância atende aos critérios de exposição. A Microsoft informa que os planos **v2 e Consumption não foram afetados** por essa CVE. Não há pacote local para instalar.

Para instâncias expostas: siga o aviso e o [guia oficial de rotação](https://techcommunity.microsoft.com/blog/integrationsonazureblog/rotating-credentials-in-azure-api-management/4575478) para trocar os segredos pertinentes armazenados no APIM e os do Key Vault referenciados por ele. Revogue os antigos na origem e investigue atividade inesperada nos sistemas a que davam acesso. A Microsoft informa que credenciais já trocadas após uma das notificações do Service Health não precisam ser trocadas novamente por causa deste aviso.

## Checklist

- [ ] Conferir inventário, versão ou plano e exposição antes de atribuir a urgência.
- [ ] PingIDM: executar atualização e configuração sob controle de mudança; preservar e consultar a auditoria.
- [ ] Azure APIM: abrir o Service Health. Se houver exposição aplicável, seguir o aviso de rotação e investigação; validar os serviços dependentes.
- [ ] Se houver sinais de comprometimento, acionar resposta a incidentes e preservar evidências. A presença de uma CVE não comprova um incidente.

## Fontes e metodologia

- [NVD API 2.0](https://nvd.nist.gov/developers/vulnerabilities): consultas separadas por `pubDate` e `lastModDate`, ambas com opção de excluir rejeitados. Uma página de até 2.000 por consulta cobriu os respectivos totais (619 e 1.761), com deduplicação por CVE. Um CVSS 3.x ou 4.0 por registro: nota NVD se disponível; na falta, CNA; entre métricas do mesmo emissor, priorizei a versão mais recente. A ausência de nota nesses padrões não equivale a risco baixo. Aqui o NVD atribui 8,8 para uma das falhas PingIDM, embora a CNA atribua 9,3 (4.0); a tabela exibe só a nota NVD.
- [CISA KEV, JSON oficial espelhado pela CISA](https://github.com/cisagov/kev-data/blob/main/known_exploited_vulnerabilities.json), versão **2026.12.04**. O endpoint direto recusou a consulta; usei o espelho mantido pela própria CISA. [Diretiva federal dos EUA](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk).
- [FIRST EPSS](https://www.first.org/epss/): valores de **04/12/2026** para as três CVEs. A API ainda não retornava a data 05/12 na consulta; usei a última data disponível.
- [Microsoft MSRC](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-139934), [API do boletim Microsoft](https://api.msrc.microsoft.com/sug/v2.0/en-US/vulnerability/CVE-2026-139934), [notas PingIDM 8.1](https://docs.pingidentity.com/pingidm/8.1/release-notes/whats-new.html), [notas PingIDM 8.0 e 7.5](https://docs.pingidentity.com/pingidm/8/release-notes/whats-new.html). Nenhuma instalação privada ou ocorrência específica no Brasil foi verificada.
