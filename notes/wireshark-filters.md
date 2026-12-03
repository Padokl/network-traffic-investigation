# Wireshark Filters — Network Traffic Investigation

## 1. Comunicação com o IP do alerta

`ip.addr == 45.131.214.85`

## 2. Requisições HTTP do endpoint

`http.request && ip.src == 10.2.28.88 && ip.dst == 45.131.214.85`

## 3. Correlação DNS e TCP/HTTP

`dns.qry.name == "vadusa.xyz" || ip.addr == 45.131.214.85`

## 4. Resolução DNS

`dns.qry.name == "vadusa.xyz"`

## 5. Fluxo TCP investigado

`tcp.stream eq 40`

## 6. Análise de requisições periódicas

`http.request.method == "POST" && ip.src == 10.2.28.88 && ip.dst == 45.131.214.85`

## 7. Identificação da conta pelo Kerberos

`kerberos && ip.addr == 10.2.28.88`

## 8. Identificação do nome completo via SAMR

`samr.samr_UserInfo21.full_name`

## 9. Tráfego HTTP adicional

`http.request && ip.src == 10.2.28.88 && ip.dst != 45.131.214.85`

## 10. Eventos anteriores à conexão suspeita

`frame.number < 2569 && ip.src == 10.2.28.88 && (dns || http.request || tls.handshake.type == 1)`

## Observações

Os filtros foram utilizados no Wireshark durante a investigação do arquivo `2026-02-28-traffic-analysis-exercise.pcap`.

Os números de pacotes e identificadores de fluxos TCP referem-se à captura original do exercício. Podem mudar caso o arquivo seja modificado ou os pacotes sejam exportados parcialmente.