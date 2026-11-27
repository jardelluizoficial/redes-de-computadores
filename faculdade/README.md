# Redes de Computadores na faculdade

[← Voltar para Redes de Computadores](../README.md)

Práticas da graduação em Computação em Nuvem na Anhanguera.

Os laboratórios abaixo foram realizados no **Cisco Packet Tracer**. A sequência reúne comunicação em rede local, roteamento entre sub-redes com IPv4 e IPv6 e análise de desempenho com ICMP e HTTP.

| Laboratório | O que foi praticado | Resultado documentado |
| --- | --- | --- |
| **[01 · Rede local com dois PCs e um switch](01-lan-packet-tracer/README.md)** | Cabeamento, IPv4, máscara de sub-rede e teste com ping. | Quatro respostas, sem perda de pacotes. |
| **[02 · Duas sub-redes com TCP/IP](02-tcpip-sub-redes/README.md)** | Interfaces do roteador, gateway, rotas conectadas, ARP e ICMP. | 16 testes finais sem perdas e um incidente de gateway corrigido. |
| **[03 · Duas sub-redes com IPv6](03-ipv6-duas-sub-redes/README.md)** | Endereçamento /64, gateway, ativação de interfaces e roteamento IPv6. | Oito testes nos quatro PCs, com 32 respostas e 0% de perda. |
| **[04 · Gerência de desempenho em uma rede IPv4](04-gerencia-desempenho/README.md)** | Tráfego ICMP e HTTP, tempos de resposta, taxa útil e contadores do switch. | 12 respostas sem perdas, acesso HTTP e estimativa da utilização por um fluxo ICMP periódico. |

## Escolha o ponto de partida

- **Primeiro contato com redes:** comece pela [rede local](01-lan-packet-tracer/README.md).
- **Diagnóstico de falhas:** veja o [caso do gateway incorreto](02-tcpip-sub-redes/docs/incidente-gateway.md), com comparação antes e depois da correção.
- **Reprodução da prática:** consulte o [roteiro das duas sub-redes](02-tcpip-sub-redes/docs/roteiro-pratico.md) e abra a [base funcional `.pkt`](02-tcpip-sub-redes/topologia/u2-a2-tcpip-02-base-validada.pkt) no Packet Tracer.
- **Conferência dos resultados:** acesse a [matriz de testes](02-tcpip-sub-redes/resultados/testes-conectividade.csv) e o [índice de evidências](02-tcpip-sub-redes/docs/evidencias.md).

- **Prática com IPv6:** veja o [laboratório de duas sub-redes /64](03-ipv6-duas-sub-redes/README.md), com [simulação `.pkt`](03-ipv6-duas-sub-redes/topologia/rede-ipv6.pkt) e testes locais e entre redes.

- **Desempenho da rede:** veja o [laboratório de ICMP e HTTP](04-gerencia-desempenho/README.md), com [cálculos e limites da medição](04-gerencia-desempenho/docs/analise-desempenho.md).

## Como os registros estão organizados

Cada laboratório tem seu próprio README com a explicação principal e uma pasta `imagens/` com as capturas. As práticas mais detalhadas também contêm `docs/` para os detalhes, `topologia/` para os arquivos do simulador e `resultados/` para os testes.
