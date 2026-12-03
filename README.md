# Network Traffic Investigation — NetSupport RAT

**SOC | Blue Team | Network Forensics | Wireshark | PCAP Analysis**

## Sobre o projeto

Este projeto documenta uma investigação de tráfego de rede realizada com Wireshark, utilizando um arquivo PCAP de treinamento disponibilizado pelo Malware Traffic Analysis.

O objetivo foi identificar um endpoint Windows associado a alertas de possível atividade NetSupport RAT, analisar suas comunicações externas, correlacionar eventos de rede e documentar os resultados em um relatório técnico de incidente.

A investigação foi conduzida exclusivamente sobre uma captura de tráfego, sem execução de malware.

## Cenário

O exercício apresenta alertas de um SIEM indicando comunicação suspeita com o endereço `45.131.214.85` pela porta TCP 443, associada ao NetSupport Manager.

O ambiente simulado possui:

- Rede interna: `10.2.28.0/24`
- Domínio Active Directory: `easyas123.tech`
- Controlador de domínio: `10.2.28.2`
- Gateway: `10.2.28.1`

**Fonte do exercício:** [Malware Traffic Analysis — Easy as 123](https://malware-traffic-analysis.net/2026/02/28/index.html)

## Ferramentas utilizadas

- Wireshark
- Análise de arquivos PCAP
- DNS, TCP e HTTP
- Kerberos e SAMR
- Windows Browser Protocol
- MITRE ATT&CK

## Metodologia

A investigação foi dividida em sete etapas:

1. Identificação das comunicações com o IP informado no alerta.
2. Análise das requisições HTTP e das respostas do servidor.
3. Identificação do endpoint por meio de protocolos Windows.
4. Correlação da conta de usuário utilizando Kerberos e SAMR.
5. Investigação da resolução DNS e do estabelecimento da conexão TCP.
6. Análise da duração, volume e periodicidade da comunicação.
7. Consolidação das evidências e elaboração do relatório SOC.

## Principais resultados

| Indicador | Resultado |
|---|---|
| IP do endpoint | `10.2.28.88` |
| MAC Address | `00:19:d1:b2:4d:ad` |
| Hostname | `DESKTOP-TEYQ2NR` |
| Conta identificada | `brolf` |
| Nome completo associado | Becka Rolf |
| Domínio investigado | `vadusa.xyz` |
| IP externo | `45.131.214.85` |
| Porta de destino | TCP 443 |
| Requisição HTTP | `POST /fakeurl.htm` |
| Comunicação identificada | NetSupport Manager / Gateway |

### Principais achados

**1. Resolução DNS e comunicação externa**

O endpoint consultou `vadusa.xyz`, recebendo o endereço `45.131.214.85` como resposta. Em seguida, iniciou uma conexão TCP com esse endereço.

![Correlação DNS e TCP](evidences/05-c2-timeline.png)

**2. Comunicação NetSupport**

Foram observadas requisições HTTP POST contendo `User-Agent: NetSupport Manager/1.3`, bem como respostas identificadas como `NetSupport Gateway/1.92`.

A comunicação utiliza HTTP legível sobre TCP 443, sem TLS na conexão examinada.

![Comunicação NetSupport](evidences/01-netsupport-communication.png)

**3. Identificação do endpoint e da conta**

O Windows Browser Protocol revelou o hostname `DESKTOP-TEYQ2NR`. O Kerberos identificou a conta `brolf`, posteriormente associada ao nome Becka Rolf por meio de uma resposta SAMR.

![Identificação do usuário](evidences/08-samr-user-identification.png)

**4. Comunicação periódica**

Uma sequência de 19 requisições HTTP POST apresentou 18 intervalos com média aproximada de 60,13 segundos.

O comportamento é compatível com comunicação periódica automatizada (*beaconing*).

![Padrão de beaconing](evidences/07-beaconing-pattern.png)

## Conclusão

O tráfego observado é compatível com a utilização do NetSupport Manager para comunicação remota e sustenta a hipótese de atividade de comando e controle (C2).

Entretanto, a captura de rede não permite determinar o vetor inicial do possível comprometimento, o processo responsável no endpoint, a execução de comandos específicos ou a ocorrência de exfiltração de dados.

Os resultados foram documentados com base nas evidências disponíveis, preservando a distinção entre observações e hipóteses.

## Documentação

- [Relatório completo da investigação](report/investigation-report.md)
- [Filtros utilizados no Wireshark](notes/wireshark-filters.md)
- [Fonte do PCAP](https://malware-traffic-analysis.net/2026/02/28/index.html)

## MITRE ATT&CK

Mapeamentos compatíveis com os comportamentos investigados:

- [T1071.001 — Application Layer Protocol: Web Protocols](https://attack.mitre.org/techniques/T1071/001/)
- [T1219.002 — Remote Access Tools: Remote Desktop Software](https://attack.mitre.org/techniques/T1219/002/)

O mapeamento representa técnicas relacionadas ao comportamento observado e não comprova, isoladamente, o uso malicioso da ferramenta.

## Escopo e segurança

Este é um projeto educacional de análise de tráfego. Nenhum malware foi executado durante a investigação.

O arquivo PCAP original não é redistribuído neste repositório. Para reproduzir a análise, consulte o exercício disponibilizado pelo autor.