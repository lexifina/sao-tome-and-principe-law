# Assinaturas

Assembleia Nacional, em São Tomé, aos 03 de No-
vembro de 2023.- A Presidente da Assembleia Nacio-
nal, Celmira de Almeida do Sacramento dos Santos
Lourenço.

 Promulgada em 30 de Novembro de 2023. - O Pre-
sidente da República, Carlos Manuel Vila Nova.

 ANEXO

 O QNI de São Tomé e Príncipe está segmentado em
cinco partes, com a finalidade de organizar as defini-
ções das normas.

 Os cinco segmentos - " Interconexão" " Seguran-
ça”, "Meios de Acesso", "Organização e Troca de In-
formação" e "Áreas de Integração para Governo Elec-
trónico" - estão subdivididos em componentes, para as
quais foram estabelecidas as especificações técnicas a
serem adoptadas pelos órgãos governamentais abrangi-
dos pelo QNI.

 As especificações técnicas indicadas são classifica-
das em dois níveis de situações que caracterizam o
grau de obrigatoriedade de adopção:

 Obrigatório (O): item adoptado pelo Governo co-
mo norma no QNI, tendo sido submetido a um proces-
so formal de homologação conforme descrito no capí-
tulo 5 deste documento. Os componentes com nível
Obrigatório devem ser obrigatoriamente adoptados em
novos produtos/projectos de TI;

 Recomendado (R): item que atende às políticas téc-
nicas do QNI, é reconhecido como um item que deve
ser utilizado no âmbito das instituições do Governo,
mas ainda não foi submetido a um processo formal de
N.o 07 – 29 de Janeiro de 2024 SÃO TOMÉ E PRÍNCIPE - DIÁRIO DA REPÚBLICA I SÉRIE 36

 Tabela 1: Aplicação 1
 Componente Especificação Situação
 Transporte de men- Utilizar produtos de mensagem electrónica que suportam interfaces em conformi- O
 sagem eletrócnica dade com SMTP/MIME para transferência de mensagens. RFC correlacionadas:
 RFC 5321, RFC 5322, RFC 2045, RFC 2046, RFC 3676, RFC 2047, RFC 2231
 (atualização das RFC 2045, 2047 e 2183), RFC 2183, RFC 4288, RFC 4289, RFC
 3023 e RFC 2049.
 Acesso à caixa post- Post Office Protocol – POP3 para acesso remoto a caixa postal. RFC correlaciona- R
 al da: RFC 1939 (actualizada pela RFC 1957 e RFC 2449).
 Internet Message Access Protocol – IMAP para acesso remoto à caixa postal. O
 RFCs correlacionadas: RFC 2342 (atualizada pela RFC 4466), RFC 2910 (atuali-
 zada pela RFC 3380, RFC 3381, RFC 3382, RFC 3510 e RFC 3995), RFC 2971,
 RFC 3501, RFC 3502 e RFC 3503.
 Mensagens em O modelo e requisitos para Instant Messaging and Presence Protocol (IMPP) são R
 Tempo Real definidos pela RFC 2778 e RFC 2779.
 O modelo e requisitos para Extensible Messaging and Presence Protocol (XMPP) O
 são definidos pela RFC 6120 e actualizada pela RFC 6122.
 AntiSpam – Geren- Implementar submissão de e-mail via porta 587/TCP com autenticação, reservando R
 ciamento da Porta a porta 25/TCP apenas para transporte entre servidores SMTP.
 25
 Protocolo de trans- Utilizar HTTP/1.1 (RFC 2616, atualizada pelas RFCs 2817, 5785, 6266 e 6585). O
 ferência de hipertex- Utilizar HTTP/2 (RFC 7540). R
 to
 Protocolos de trans- FTP (com reinicialização e recuperação) conforme RFC 959 (actualizada pela O
 ferência de ficheiros RFC 2228, RFC 2640, RFC 2773, RFC 3659 e RFC 5797) e HTTP conforme RFC
 2616 (actualizada pelas RFCs 2817, 5785, 6266 e 6585) para transferência de
 arquivos. SFTP (Secure File Transfer Protocol) conforme RFC 913.
 Diretório LDAP v3 deverá ser utilizado para acesso geral ao diretório OpenLDAP, conforme O
 RFC 4510.
 Sincronismo de RFC 5905 IETF - Network Time Protocol – NTP version 4.02. O
 tempo
 Serviços de Nomea- O DNS deve ser utilizado para resolução de nomes de domínios Internet, conforme O
 ção de Domínio a RFC 1035 (atualizada pela RFC 1183, RFC 1348, RFC 1876, RFC 1982, RFC
 1995, RFC 1996, RFC 2065, RFC 2136, RFC 2181, RFC 2137, RFC 2308, RFC
 2535, RFC 1101, RFC 3425, RFC 3658, RFC 4033, RFC 4034, RFC 4035, RFC
 4343, RFC 5936, RFC 5966 e RFC 6604).
 DNSec (Domain Name System Security Extensions), RFC 4033.
 Protocolos de sina- Uso do Protocolo de Inicialização de Sessão (SIP), definido pela RFC 3261 (atua- O
 lização lizada pela RFC3265, RFC4320, RFC4916, RFC5393, RFC5621, RFC5626,
 RFC5630, RFC5922, RFC5954 e RFC6026), como protocolo de controle na ca-
 mada de aplicação (sinalização) para criar, modificar e terminar sessões com um
 ou mais participantes.
 Uso do protocolo H.323 em sistemas de comunicação multimídia baseado em R
 pacotes, definido pela ITU-T (International Telecommunication Union Tele-
 communication Standardization sector).
 Protocolos de ge- Uso do protocolo SNMP, definido pelas RFC 3411 (atualizada pela RFC 5343 e R
 renciamento de rede RFC 5590) e 3418, como protocolo de gerência de rede. Versão 2
 Uso do protocolo SNMP, definido pelas RFC 3411 (atualizada pela RFC 5343 e R
 RFC 5590) e 3418, como protocolo de gerência de rede. Versão 3

1
 As RFCs (Request for Comments) podem ser acedidas em
http://www.ietf.org/rfc.html.
2
 O Simple Network Time Protocol-SNTP version 4.0 está
definido na secção 14 da RFC 5905.
37 I SÉRIE SÃO TOMÉ E PRÍNCIPE - DIÁRIO DA REPÚBLICA N.o 07 – 29 de Janeiro de 2024

Protocolo de troca Ver Tabela 17 – Especificações para a Área de Integração para Governo Elec-
de informações trónico – Web Services.
estruturadas em
plataforma descen-
tralizada e/ou dis-
tribuída
Protocolo de análi- IPFIX, conforme RFC 5101, sFlown (RFC 3176). R
se de fluxo de rede
Protocolo de Rede Software-Defined Networking (RFC 7426) R
Definida por Soft- ITU-T JCA-SDN-D-001 Rev.6
ware http://www.itu.int/en/ITU-T/jca/sdn/Documents/deliverable/jca-sdn-
 D-001_R6-sdn_standard-roadmap_31082017.docx
Infraestrutura como Serviço em nuvem prestado por provedor compreendendo processamento, ar- R
Serviço – (serviços mazenamento (storage), rede e outros recursos computacionais, nos quais o
em nuvem) órgão contratante pode implementar e executar softwares ou aplicações. O ser-
 viço é realizado mediante responsabilidade compartilhada, entre provedor e
 contratante do serviço. Cabe, por exemplo, ao provedor do serviço gerenciar a
 infraestrutura do serviço em nuvem, e ao contratante gerenciar sistemas opera-
 cionais.
 Referência: NIST Definition of Cloud Computing – Special Publication 800-
 145
Software como Serviço de consumo de aplicação ou software executados por um provedor. As R
Serviço (serviços aplicações são acessíveis por navegador web ou por interfaces web – Software
em nuvem) as a Service (SaaS). O serviço é realizado mediante responsabilidade comparti-
 lhada, entre provedor e contratante do serviço. Cabe, por exemplo, ao provedor
 do serviço gerenciar a infraestrutura do serviço em nuvem, e ao contratante
 gerenciar as configurações do software/aplicação relacionadas aos utilizadores.
 Referência: NIST Definition of Cloud Computing – Special Publication 800-
 145
Serviços em Nuvem Privada – A infraestrutura do serviço em nuvem é provida para uso R
Nuvem exclusivo de uma única organização, a qual pode ter múltiplos usuários. Pode
 ser da própria organização ou operada por terceiros, ou uma combinação.
 Referência: NIST Definition of Cloud Computing – Special
 Publication 800-145
 Nuvem Pública – A infraestrutura do serviço em nuvem é provida para uso do R
 público em geral. Pode ser da própria organização ou operada por terceiros, ou
 uma combinação.
 Referência: NIST Definition of Cloud Computing – Special Publication 800-
 145
 Nuvem Híbrida – A infraestrutura do serviço em nuvem é composta de duas ou R
 mais estruturas de nuvem distintas, mas estão unidas por tecnologia padroniza-
 da ou proprietária que permite portabilidade dos dados e aplicações.
 Referência: NIST Definition of Cloud Computing – Special Publication 800-
 145
Interface de geren- Interface para gerenciamento de dados em nuvem. R
ciamento de dados Referência: utilizar CDMI (RFC 6208)
em nuvem
Interface aberta Interface aberta para computação em nuvem (OCCI). R
para computação Referência: GFD.221, GFD.222, GFD.223, GFD.224, GFD.226, GFD.227,
em nuvem GFD.228 e GFD.229 (occi-wg.org/about/specification/).
 A versão atual das especificações é a 1.2.
N.o 07 – 29 de Janeiro de 2024 SÃO TOMÉ E PRÍNCIPE - DIÁRIO DA REPÚBLICA I SÉRIE 38

 Tabela 1: Rede/Transporte
Componente Especificação Situação
Transporte TCP (RFC 793) O
 UDP (RFC 768) quando necessário, sujeito às limitações de O
 segurança.
Intercomunicação IPv6 conforme RFC 2460 (atualizada pela RFC 5085, RFC 5722 O
LAN/WAN e RFC 5871).
 IPv4 conforme RFC 791 (atualizada pela RFC 1349). R
Comutação por Label Quando necessário, o tráfego de rede pode ser otimizado pelo O
 uso do MPLS (RFC 3031), devendo este possuir, no mínimo,
 quatro classes de serviço.
 No caso de interconexão com a rede pública com comutação por
 Label, não haverá troca de Label entre a rede privada do Gover-
 no e a Rede Pública. Neste caso deve-se adoptar interface NNI
 (Option A) entre a Rede do Governo e a Rede Pública.
Qualidade de serviço Adoção de uma arquitectura para serviços diferenciados pelo O
 uso do Diffserv (RFC 2475, atualizada pela RFC 3260).
 Tabela 2: Enlace/Físico
Componente Especificação Situação
Rede local sem fio IEEE 802.11 b, em conformidade com as determinações do Wi- R
 Fi Alliance
 (http://www.wi-fi.org)
 IEEE 802.11 g, em conformidade com as determinações do Wi- O
 Fi Alliance
 (http://www.wi-fi.org)
 IEEE 802.11 n, em conformidade com as determinações do Wi- R
 Fi Alliance
 (http://www.wi-fi.org)
 IEEE 802.11ac R
 IEEE 802.11ad R
 http://standards.ieee.org/findstds/standard/802.11ad-2012.html
Rede de acesso por cabe- Power Line Communication (PLC) R
amento elétrico
Qualidade de Serviço – https://standards.ieee.org/findstds/standard/802.1Q-2014.html R
802.1p
Virtual LAN VLAN (IEEE 802.1Q) R
Resiliência Layer2 Spanning tree protocol (802.1d, 802.1w, 802.1s) R
 Shortest Path Bridging R
 DCB – Data Center Bridging R

 Segurança – Segmento 2
 b) Os dados e informações devem ser mantidos
 Trata dos aspectos de segurança de TIC que o Go- com o mesmo nível de proteção, independen-
verno deve considerar. temente do meio em que estejam sendo proces-
 sados, armazenados ou trafegando;
 i. Políticas Técnicas
 c) As informações classificadas e sensíveis que
 a) Os dados, informações e sistemas de informa- trafegam em redes inseguras, incluindo as sem
 ção do Governo devem ser protegidos contra fio, devem ser criptografadas de modo adequa-
 ameaças, de forma a reduzir riscos e garantir a do, conforme os componentes de segurança es-
 integridade, confidencialidade, disponibilidade pecificados neste documento;
 e autenticidade;
39 I SÉRIE SÃO TOMÉ E PRÍNCIPE - DIÁRIO DA REPÚBLICA N.o 07 – 29 de Janeiro de 2024

 d) Os requisitos de segurança da informação dos
 serviços e de infraestrutura devem ser identifi-
 cados e tratados de acordo com a classificação
 da informação, níveis de serviço definidos e
 com o resultado da análise de riscos;

 e) A segurança deve ser tratada de forma preven-
 tiva. Para os sistemas que apoiam processos
 críticos, devem ser elaborados planos de conti-
 nuidade, nos quais serão tratados os riscos re-
 siduais, visando atender aos níveis mínimos de
 produção;

 f) A segurança é um processo que deve estar in-
 serido em todas as etapas do ciclo de desenvol-
 vimento de um sistema;

 g) Os sistemas devem possuir registos históricos
 (logs) para permitir auditorias e provas materi-
 ais, sendo imprescindível a adopção de um sis-
 tema de sincronismo de tempo centralizado,
 bem como a utilização de mecanismos que ga-
 rantam a autenticidade dos registos armazena-
 dos, se possível, com assinatura digital;

 h) Nas redes sem fio metropolitanas recomenda-
 se a adopção de valores aleatórios nas associa-
 ções de segurança, diferentes identificadores
 para cada serviço e a limitação do tempo de vi-
 da das chaves de autorização;

 i) A documentação dos sistemas, dos controles de
 segurança e das topologias dos ambientes deve
 ser mantida actualizada e protegida, mantendo-
 se grau de sigilo compatível;

 j) Os utilizadores devem conhecer suas responsa-
 bilidades com relação à segurança e devem es-
 tar capacitados para a realização de suas tarefas
 e utilização correcta dos meios de acesso.
N.o 07 – 29 de Janeiro de 2024 SÃO TOMÉ E PRÍNCIPE - DIÁRIO DA REPÚBLICA I SÉRIE 40
41 I SÉRIE SÃO TOMÉ E PRÍNCIPE - DIÁRIO DA REPÚBLICA N.o 07 – 29 de Janeiro de 2024
N.o 07 – 29 de Janeiro de 2024 SÃO TOMÉ E PRÍNCIPE - DIÁRIO DA REPÚBLICA I SÉRIE 42
43 I SÉRIE SÃO TOMÉ E PRÍNCIPE - DIÁRIO DA REPÚBLICA N.o 07 – 29 de Janeiro de 2024
N.o 07 – 29 de Janeiro de 2024 SÃO TOMÉ E PRÍNCIPE - DIÁRIO DA REPÚBLICA I SÉRIE 44
45 I SÉRIE SÃO TOMÉ E PRÍNCIPE - DIÁRIO DA REPÚBLICA N.o 07 – 29 de Janeiro de 2024
N.o 07 – 29 de Janeiro de 2024 SÃO TOMÉ E PRÍNCIPE - DIÁRIO DA REPÚBLICA I SÉRIE 46
47 I SÉRIE SÃO TOMÉ E PRÍNCIPE - DIÁRIO DA REPÚBLICA N.o 07 – 29 de Janeiro de 2024
N.o 07 – 29 de Janeiro de 2024 SÃO TOMÉ E PRÍNCIPE - DIÁRIO DA REPÚBLICA I SÉRIE 48
49 I SÉRIE SÃO TOMÉ E PRÍNCIPE - DIÁRIO DA REPÚBLICA N.o 07 – 29 de Janeiro de 2024
N.o 07 – 29 de Janeiro de 2024 SÃO TOMÉ E PRÍNCIPE - DIÁRIO DA REPÚBLICA I SÉRIE 50
51 I SÉRIE SÃO TOMÉ E PRÍNCIPE - DIÁRIO DA REPÚBLICA N.o 07 – 29 de Janeiro de 2024
N.o 07 – 29 de Janeiro de 2024 SÃO TOMÉ E PRÍNCIPE - DIÁRIO DA REPÚBLICA I SÉRIE 52
53 I SÉRIE SÃO TOMÉ E PRÍNCIPE - DIÁRIO DA REPÚBLICA N.o 07 – 29 de Janeiro de 2024
N.o 07 – 29 de Janeiro de 2024 SÃO TOMÉ E PRÍNCIPE - DIÁRIO DA REPÚBLICA I SÉRIE 54
55 I SÉRIE SÃO TOMÉ E PRÍNCIPE - DIÁRIO DA REPÚBLICA N.o 07 – 29 de Janeiro de 2024

 DIÁRIO DA REPÚBLICA
 AVISO
 A correspondência respeitante à publicação de anúncios no Diário da República, a sua assinatura ou falta
 de remessa, deve ser dirigida ao Centro de Informática e Reprografia do Ministério da Justiça, Adminis-
 tração Pública e Direitos Humanos – Telefone: 2225693 - Caixa Postal n.o 901 – E-mail: cir-reprografia
 @hotmail.com São Tomé e Príncipe. - S. Tomé.
