# Incident Investigation Report

**Caso:** Investigação de comunicação NetSupport em endpoint Windows  
**Tipo:** Network Traffic Analysis — PCAP  
**Data dos eventos:** 28/02/2026  
**Ambiente:** Laboratório de treinamento  
**Ferramenta principal:** Wireshark  
**Status:** Análise concluída, com limitações documentadas

---

## 1. Executive Summary

Foi realizada uma investigação de tráfego de rede a partir de alertas relacionados ao NetSupport Manager RAT, envolvendo comunicação com o endereço externo `45.131.214.85` pela porta TCP 443.

A análise identificou o endpoint `10.2.28.88`, anunciado na rede como `DESKTOP-TEYQ2NR`, e a conta Active Directory `brolf`, associada ao nome completo Becka Rolf.

Foram identificadas consultas DNS para `vadusa.xyz`, seguidas de conexão TCP com o endereço retornado. A comunicação apresentou requisições HTTP POST, identificadores NetSupport, troca de dados não legíveis e intervalos regulares de aproximadamente 60 segundos.

O conjunto é fortemente compatível com atividade de controle remoto e possível comando e controle (C2).

Não foi possível determinar, exclusivamente pelo PCAP, como o software chegou ao endpoint, qual processo iniciou a comunicação ou quais ações foram executadas no sistema.

## 2. Objetivo

Investigar o tráfego relacionado ao alerta, identificar o equipamento envolvido, levantar os indicadores relevantes, caracterizar a comunicação e fornecer recomendações para triagem e resposta a incidentes.

## 3. Identificação do endpoint

| Campo | Informação | Evidência |
|---|---|---|
| IP interno | `10.2.28.88` | Pacote 2638 |
| MAC Address | `00:19:d1:b2:4d:ad` | Cabeçalho Ethernet |
| Hostname | `DESKTOP-TEYQ2NR` | Pacote 225 |
| Conta | `brolf` | Pacotes 251 e 339 |
| Nome completo | Becka Rolf | Pacote 339 |
| Domínio | `EASYAS123` | Kerberos / SAMR |
| Controlador de domínio | `10.2.28.2` | Tráfego de autenticação |

O hostname foi identificado por uma mensagem Host Announcement do protocolo Microsoft Windows Browser.

O nome da conta foi observado em uma solicitação Kerberos AS-REQ. A associação entre `brolf` e Becka Rolf foi confirmada por uma resposta SAMR QueryUserInfo.

Essa correlação identifica informações de conta relacionadas ao endpoint, mas não atribui a esse usuário a execução da atividade suspeita.

## 4. Linha do tempo dos eventos

Os eventos abaixo ocorreram em 28/02/2026. A interface do Wireshark apresentou os horários locais aproximadamente às 16h55min51s, equivalentes a 19h55min51s UTC quando considerada a configuração UTC−3.

| Pacote | Evento | Descrição |
|---|---|---|
| 1559 | DNS Query | Consulta ao domínio `vadusa.xyz` |
| 1747 | DNS Query | Nova consulta ao mesmo domínio |
| 2566 | DNS Response | Resolução para `45.131.214.85` |
| 2569 | TCP SYN | Início da conexão com a porta 443 |
| 2636 | TCP SYN, ACK | Resposta do servidor |
| 2637 | TCP ACK | Conclusão do handshake |
| 2638 | HTTP POST | Primeira requisição observada para `/fakeurl.htm` |
| 2639 | HTTP 200 OK | Resposta identificada como NetSupport Gateway |

A sequência demonstra uma associação temporal entre a consulta DNS, a resolução do endereço externo e o estabelecimento da comunicação HTTP.

## 5. Achados técnicos

### 5.1. Resolução DNS

O endpoint consultou o domínio `vadusa.xyz`, e o servidor DNS interno respondeu com o registro:

- Tipo: A
- Endereço: `45.131.214.85`
- TTL: 300 segundos
- Resultado: No error

A associação foi confirmada no pacote 2566.

### 5.2. Comunicação HTTP NetSupport

Na conexão TCP, identificada no Wireshark como `tcp.stream eq 40`, foram observados os seguintes elementos:

- `POST /fakeurl.htm`
- `User-Agent: NetSupport Manager/1.3`
- `Server: NetSupport Gateway/1.92`
- `CMD=POLL`
- `CMD=ENCD`
- `DATA` com conteúdo não legível diretamente

A comunicação utiliza HTTP em texto claro sobre a porta TCP 443.

Os campos `CMD` fazem parte das mensagens da aplicação. Sua presença não comprova, isoladamente, execução de comandos no sistema operacional.

### 5.3. Duração e volume da comunicação

A análise em Statistics → Conversations apresentou:

| Métrica | Resultado |
|---|---|
| Duração observada | 15.637,36 segundos |
| Duração aproximada | 4h20min37s |
| Total de pacotes | 550 |
| Endpoint → servidor | 276 pacotes, aproximadamente 79 kB |
| Servidor → endpoint | 274 pacotes, aproximadamente 17 kB |

O volume representa o tráfego contabilizado pelo Wireshark e não deve ser interpretado como quantidade comprovada de dados exfiltrados.

### 5.4. Análise de beaconing

Foi observada uma sequência de 19 requisições HTTP POST consecutivas, entre os pacotes 3807 e 4812.

As 18 diferenças de tempo apresentaram:

| Indicador | Resultado |
|---|---|
| Intervalo médio | 60,13 segundos |
| Menor intervalo | Aproximadamente 60,07 segundos |
| Maior intervalo | Aproximadamente 60,28 segundos |

A periodicidade é compatível com comunicação automatizada, reforçando a hipótese de beaconing.

O padrão medido corresponde à sequência selecionada e não deve ser generalizado automaticamente para todas as requisições da captura.

### 5.5. Tráfego adicional

Também foram examinadas comunicações com serviços externos distintos do servidor investigado.

Foram identificadas requisições associadas à infraestrutura de distribuição Microsoft, incluindo Microsoft BITS, HTTP Range e resposta `206 Partial Content`.

Esse comportamento é compatível com download de atualizações e não foi considerado evidência de exfiltração no material examinado.

## 6. Indicadores relacionados ao incidente

| Tipo | Indicador |
|---|---|
| Domínio | `vadusa.xyz` |
| IP externo | `45.131.214.85` |
| Porta | TCP 443 |
| URI | `/fakeurl.htm` |
| HTTP User-Agent | `NetSupport Manager/1.3` |
| HTTP Server | `NetSupport Gateway/1.92` |
| Host interno | `10.2.28.88` |

Esses indicadores são relacionados ao cenário investigado e devem ser contextualizados antes de qualquer bloqueio ou classificação operacional.

## 7. Avaliação SOC

**Classificação:** Comunicação suspeita compatível com atividade C2.

**Prioridade sugerida para triagem:** Alta, considerando o contexto do alerta e as características do tráfego.

**Justificativas:**

- Comunicação com o endereço informado pelo alerta.
- Resolução DNS correspondente.
- Identificadores NetSupport na comunicação HTTP.
- Tráfego bidirecional com conteúdo não legível.
- Comunicação de longa duração.
- Periodicidade compatível com beaconing automatizado.

A análise não comprova um comprometimento por telemetria de host. A confirmação operacional dependeria de evidências adicionais.

## 8. Mapeamento MITRE ATT&CK

**T1071.001 — Application Layer Protocol: Web Protocols**

Compatível com a utilização de HTTP para comunicação com infraestrutura externa.

**T1219.002 — Remote Access Tools: Remote Desktop Software**

Compatível com a hipótese de utilização indevida de uma ferramenta de administração remota.

O mapeamento é analítico e condicionado à hipótese de atividade adversária. Não foi possível comprovar a execução local do aplicativo apenas pelo PCAP.

## 9. Recomendações de resposta

Em um ambiente corporativo real, as ações recomendadas seriam:

1. Abrir ou atualizar o incidente no sistema de gestão de casos do SOC.
2. Correlacionar os indicadores com logs de firewall, proxy, DNS e SIEM.
3. Consultar EDR e logs Windows para identificar o processo responsável pelas conexões.
4. Verificar a existência e a autorização de ferramentas NetSupport no equipamento.
5. Avaliar o isolamento do endpoint conforme a criticidade e os procedimentos internos.
6. Investigar mecanismos de persistência, serviços instalados e processos executados.
7. Realizar busca retrospectiva por outros ativos com comunicação semelhante.
8. Avaliar o bloqueio dos indicadores de rede, considerando os possíveis impactos.
9. Revisar a segurança das credenciais associadas ao endpoint, caso a investigação indique comprometimento.

## 10. Limitações da investigação

- A análise foi realizada exclusivamente com uma captura de rede.
- Não foram disponibilizados logs EDR ou de execução de processos Windows.
- Não foi identificado o vetor inicial de comprometimento.
- Não foi comprovada a execução de comandos específicos.
- O conteúdo original dos campos `DATA` não foi determinado.
- Não foi comprovada exfiltração de dados.
- A conta identificada não pode ser responsabilizada pela atividade apenas com as evidências de rede.

## 11. Conclusão

A investigação identificou um endpoint Windows associado a comunicações externas compatíveis com NetSupport Manager, incluindo resolução DNS, estabelecimento de conexão TCP, mensagens HTTP e padrão periódico de transmissão.

Os achados sustentam uma hipótese forte de comunicação de controle remoto e possível atividade C2.

Em um SOC operacional, a prioridade seria validar a legitimidade da ferramenta, identificar o processo responsável, investigar o endpoint e definir medidas de contenção conforme as evidências adicionais e os procedimentos de resposta a incidentes.

O exercício demonstrou a aplicação prática de análise de pacotes, correlação de protocolos, identificação de ativos e documentação de achados de segurança.

## 12. Referências

- [Malware Traffic Analysis — Easy as 123](https://malware-traffic-analysis.net/2026/02/28/index.html)
- [MITRE ATT&CK T1071.001](https://attack.mitre.org/techniques/T1071/001/)
- [MITRE ATT&CK T1219.002](https://attack.mitre.org/techniques/T1219/002/)
- [Wireshark](https://www.wireshark.org/)