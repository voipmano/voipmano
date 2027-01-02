<p align="center"><img src="imagens/banner-ct7aos.png" alt="CT7AOS, Mano Santos" width="100%"></p>

> [!IMPORTANT]
> ## 📻 Queres testar o HamDecoder? · Want to test HamDecoder?
>
> **PT:** Procuro radioamadores para testar o programa. Envia um email para **[ct7aos@gmail.com](mailto:ct7aos@gmail.com?subject=Testar%20o%20HamDecoder)** com o teu nome, indicativo, versão do Windows e rádio.
>
> **EN:** I'm looking for radio amateurs to test the program. Send an email to **[ct7aos@gmail.com](mailto:ct7aos@gmail.com?subject=Testing%20HamDecoder)** with your name, callsign, Windows version and radio.

**[Português](#português) · [English](#english)**

---

# Português

Olá, sou o Mano Santos, CT7AOS, radioamador em Portugal. Estou a criar dois projetos para quem anda no ar.

## CT7AOS HamDecoder

**O rádio todo num só programa para Windows, sem instalação.** Em vez de um programa para o log, outro para o FT8 e outro para o cluster, está tudo na mesma janela.

**Estado:** em testes, versão 3.50.

### O que já faz

- **Controla o rádio:** VFO, modos, filtros, medidores e memórias. Feito para Kenwood, Icom, Yaesu, Elecraft, QRP Labs e FlexRadio, embora nem todos os modelos tenham sido testados num rádio real.
- **Controla o rotor:** mapa azimutal e apontar ao DX, com os protocolos GS-232, SPID, DCU-1, Prosistel e rotctld. Ainda por testar em rotores reais.
- **CW:** descodifica, mostra as várias estações da banda ao mesmo tempo e emite com macros. Lê melhor com desvanecimento, manipulação irregular e em pileups (dois descodificadores por estação), e confirma os indicativos com o Super Check Partial.
- **Fonia:** espectro e cascata, filtro que se ajusta com o rato, mensagens de voz e redução de ruído. Cores e sensibilidade do espectro à mão em todos os modos.
- **Digitais:** FT8, FT4, RTTY, SSTV e WSPR, sem precisar de outros programas. O FT8 e o FT4 também fazem QSOs com indicativos compostos, como SV9/OS4K, e fazem os QSOs de concurso do princípio ao fim, com a sequência automática (RTTY Roundup, Field Day, EU VHF). O SSTV emite e regista o QSO no próprio painel.
- **Log:** importa e exporta ADIF, envia para LoTW, QRZ, eQSL, Club Log e outros, e recebe as confirmações.
- **Cluster e propagação:** spots DX, POTA, SOTA e WWFF no mapa, estado do Sol, bandas abertas e quem te ouve. Para a estação com quem estás a falar, a probabilidade de cada banda estar aberta e a melhor hora, acertada com as ionossondas ao vivo e com o que se ouve agora perto de ti.
- **Concursos:** calendário sempre atualizado, número de série, Super Check Partial, duplicados, multiplicadores e Cabrillo.
- **QSL e diplomas:** desenha o cartão, envia por email ou prepara para o bureau, e acompanha os diplomas.
- **Usar a estação de fora:** pelo telemóvel, com qualquer VPN e sem abrir portas no router: ver e mudar o rádio, ouvir, emitir e ligar ou desligar o rádio (opções desligadas de origem, com PIN).
- **Línguas:** português, inglês, espanhol, francês, alemão e italiano.
- **Quem manda é o operador:** o programa não emite nem muda de frequência sem ordem tua, e Esc para tudo.

### Em que se está a trabalhar

- Confirmar o uso de fora pela VPN com testers, em telemóveis diferentes
- Confirmar RTTY, SSTV e WSPR em rádios reais, com sinais verdadeiros
- Melhorar o descodificador de CW com sinais fracos, desvanecimento e pileups
- Testar mais modelos de rádio, com a ajuda de quem os tem
- Testar o controlo de rotores: **procuro quem tenha rotor e queira experimentar**
- Completar as traduções e acrescentar polaco, russo, ucraniano, japonês, coreano e chinês

### Próximos passos

- Enviar os contactos diretamente para o Portugal no Ar
- Afinar o FT4 com gravações reais
- Juntar mais modos digitais, como JS8, PSK31 e MSK144

| | |
|---|---|
| ![FT8 / FT4](imagens/hamdecoder-ft8.jpg) **FT8 / FT4** | ![Controlo do rádio](imagens/hamdecoder-radio.jpg) **Controlo do rádio** |
| ![CW](imagens/hamdecoder-cw.jpg) **CW** | ![Fonia](imagens/hamdecoder-fonia.jpg) **Fonia** |
| ![RTTY](imagens/hamdecoder-rtty.jpg) **RTTY** | ![SSTV](imagens/hamdecoder-sstv.jpg) **SSTV** |
| ![Cluster](imagens/hamdecoder-cluster.jpg) **Cluster** | ![Log](imagens/hamdecoder-log.jpg) **Log** |
| ![Propagação](imagens/hamdecoder-propagacao.jpg) **Propagação** | ![Diplomas](imagens/hamdecoder-diplomas.jpg) **Diplomas** |
| ![Usar de fora pela VPN](imagens/hamdecoder-vpn.jpg) **Usar de fora pela VPN** | <img src="imagens/hamdecoder-telemovel.jpg" alt="No telemóvel" width="240"><br>**No telemóvel** |

---

## Portugal no Ar

**O mapa, os diplomas e o logbook dos radioamadores em Portugal.** São 5415 locais no continente, na Madeira e nos Açores: castelos, muralhas e fortes, faróis, serras, parques, canhões, ilhas, estações de comboio, Aldeias do Xisto, centros escutistas, concelhos e freguesias.

Funciona como um jogo de caçador e presa. Quem está num local entra no ar, os outros vão à caça e, quando os dois logs batem certo, ganha-se o cartão desse local. É grátis para operadores de qualquer país.

**Estado:** em preparação, versão 0.8.0, ainda não está online. O que se segue já funciona na versão de testes.

### O que já faz

- **Mapa ao vivo:** quem está no ar, em que local, frequência e modo, e o que ainda te falta trabalhar.
- **Ativar um local:** escolhes o local, a frequência e o modo, e apareces no mapa até terminares.
- **Spots só de Portugal:** WWFF, SOTA, POTA e clusters, com quem estiver num dos locais do site, português ou estrangeiro. Também podes indicar quem ouviste.
- **Spots que perdem cor:** cada etiqueta diz há quantos minutos a estação foi ouvida, vai esbatendo e sai do mapa ao fim de 60 minutos.
- **No ar, agenda e avisos:** quem está agora em locais que dão diploma, as ativações marcadas e um aviso quando aparece um local que te falta.
- **Cartões e diplomas:** um cartão com imagem por cada local, e diplomas também por banda e modo. Saem em PDF, com o teu indicativo, as datas e um código que se pode confirmar.
- **Diplomas das associações:** o teu progresso em diplomas portugueses que já existem, como estações ferroviárias, centros escutistas, Aldeias do Xisto e prefixos. Quem os atribui continua a ser a associação.
- **Concursos criados por ti:** associações e operadores, portugueses ou de visita, criam a sua prova, com regras e diplomas próprios. A classificação é automática.
- **Logbook aberto:** contactos à mão ou por ficheiro ADIF, ADX, CSV ou Cabrillo, de qualquer programa de log.
- **Log enviado em casa:** os contactos ligam-se ao local pela hora a que lá estiveste.
- **Confirmação dos dois lados:** um contacto só conta quando os dois logs coincidem.
- **Perfil de operador:** a tua apresentação, a estação, os últimos contactos e os cartões ganhos.
- **Contas às claras:** quanto custa manter o site, quanto entrou em donativos e quanto falta.

### Em que se está a trabalhar

- **Mais locais e diplomas:** marcos geodésicos, Serras de Portugal e as posições que ainda faltam no mapa
- **Clubes e indicativos especiais:** vários operadores com o mesmo log
- **Diplomas para quem ativa:** e não só para quem está à caça
- **Envio direto a partir dos programas de log:** a ligação está feita e falta testá-la com programas reais, como o Log4OM
- **Fotografias** dos locais que ainda não têm

### Próximos passos

- Testar num servidor real e fazer uma verificação de segurança independente
- Abrir o site ao público
- Ligação direta ao HamDecoder
- Site também em inglês

| | |
|---|---|
| ![Mapa](imagens/portugalnoar-mapa.jpg) **Mapa** | ![Diplomas](imagens/portugalnoar-diplomas.jpg) **Diplomas** |
| ![Estações de comboio](imagens/portugalnoar-estacoes.jpg) **Estações de comboio** | ![No ar](imagens/portugalnoar-noar.jpg) **No ar e agenda** |
| ![Concursos](imagens/portugalnoar-concursos.jpg) **Concursos** | ![Logbook](imagens/portugalnoar-logbook.jpg) **Logbook** |
| ![Perfil](imagens/portugalnoar-perfil.jpg) **Perfil** | |

---

# English

Hi, I'm Mano Santos, CT7AOS, a radio amateur in Portugal. I'm building two projects for people on the air.

## CT7AOS HamDecoder

**Your whole station in one Windows program, with no installation.** Instead of one program for the log, another for FT8 and another for the cluster, everything is in the same window.

**Status:** in testing, version 3.50.

### What it already does

- **Radio control:** VFO, modes, filters, meters and memories. Made for Kenwood, Icom, Yaesu, Elecraft, QRP Labs and FlexRadio, although not every model has been tested on a real radio.
- **Rotator control:** azimuthal map and point to the DX, with the GS-232, SPID, DCU-1, Prosistel and rotctld protocols. Not yet tested on real rotators.
- **CW:** decodes, shows several stations on the band at once, and sends with macros. Better copy through fading, irregular keying and in pileups (two decoders per station), and checks callsigns against Super Check Partial.
- **Phone:** spectrum and waterfall, a filter you adjust with the mouse, voice messages and noise reduction. Spectrum colours and sensitivity at hand in every mode.
- **Digital:** FT8, FT4, RTTY, SSTV and WSPR, with no other programs needed. FT8 and FT4 also work compound callsigns such as SV9/OS4K, and run contest QSOs from start to finish with automatic sequencing (RTTY Roundup, Field Day, EU VHF). SSTV sends and logs the QSO right in the panel.
- **Log:** imports and exports ADIF, uploads to LoTW, QRZ, eQSL, Club Log and others, and downloads confirmations.
- **Cluster and propagation:** DX, POTA, SOTA and WWFF spots on the map, solar conditions, open bands and who hears you. For the station you are working, the chance that each band is open and the best time, corrected with live ionosondes and with what is being heard near you right now.
- **Contests:** an always up-to-date calendar, serial numbers, Super Check Partial, dupes, multipliers and Cabrillo.
- **QSL and awards:** design your card, send it by email or prepare it for the bureau, and track your awards.
- **Use the station from away:** from a phone, with any VPN and without opening ports on the router: see and change the radio, listen, transmit and switch the radio on or off (options off by default, with a PIN).
- **Languages:** Portuguese, English, Spanish, French, German and Italian.
- **The operator is in charge:** the program never transmits or changes frequency unless you tell it to, and Esc stops everything.

### What is being worked on

- Confirming use from away over the VPN with testers, on different phones
- Confirming RTTY, SSTV and WSPR on real radios, with real signals
- Improving the CW decoder with weak signals, fading and pileups
- Testing more radio models, with help from people who own them
- Testing rotator control: **I'm looking for people with a rotator who want to try it**
- Completing the translations and adding Polish, Russian, Ukrainian, Japanese, Korean and Chinese

### Next steps

- Sending contacts straight to Portugal no Ar
- Fine-tuning FT4 with real recordings
- Adding more digital modes, such as JS8, PSK31 and MSK144

| | |
|---|---|
| ![FT8 / FT4](imagens/hamdecoder-ft8.jpg) **FT8 / FT4** | ![Radio control](imagens/hamdecoder-radio.jpg) **Radio control** |
| ![CW](imagens/hamdecoder-cw.jpg) **CW** | ![Phone](imagens/hamdecoder-fonia.jpg) **Phone** |
| ![RTTY](imagens/hamdecoder-rtty.jpg) **RTTY** | ![SSTV](imagens/hamdecoder-sstv.jpg) **SSTV** |
| ![Cluster](imagens/hamdecoder-cluster.jpg) **Cluster** | ![Log](imagens/hamdecoder-log.jpg) **Log** |
| ![Propagation](imagens/hamdecoder-propagacao.jpg) **Propagation** | ![Awards](imagens/hamdecoder-diplomas.jpg) **Awards** |
| ![Use from away over the VPN](imagens/hamdecoder-vpn.jpg) **Use from away over the VPN** | <img src="imagens/hamdecoder-telemovel.jpg" alt="On the phone" width="240"><br>**On the phone** |

---

## Portugal no Ar (Portugal on the Air)

**The map, awards and logbook for amateur radio in Portugal.** It covers 5,415 places across the mainland, Madeira and the Azores: castles, walls and forts, lighthouses, mountains, parks, cannons, islands, railway stations, schist villages, scout centres, municipalities and parishes.

It works like a game of hunter and prey. Someone at a place goes on air, everyone else goes hunting and, once both logs match, you earn that place's card. It is free for operators from any country.

**Status:** in preparation, version 0.8.0, not online yet. Everything below already works in the test version.

### What it already does

- **Live map:** who is on air, where, on which frequency and mode, and what you still need to work.
- **Activating a place:** choose the place, frequency and mode, and you stay on the map until you finish.
- **Spots for Portugal only:** WWFF, SOTA, POTA and clusters, showing Portuguese and foreign stations at one of the site's places. You can also report who you heard.
- **Spots that fade:** each label says how many minutes ago the station was heard, fades with time and leaves the map after 60 minutes.
- **On air, schedule and alerts:** who is now at a place that earns awards, planned activations, and an alert when a place you need comes up.
- **Cards and awards:** a card with a picture for each place, plus awards by band and mode. They come as PDF, with your callsign, the dates and a code anyone can check.
- **Awards from the clubs:** your progress in Portuguese awards that already exist, such as railway stations, scout centres, schist villages and prefixes. The clubs still issue them.
- **Contests created by you:** clubs and operators, from Portugal or visiting, create their own contest, with their own rules and awards. The ranking is automatic.
- **Open logbook:** enter contacts by hand or import ADIF, ADX, CSV or Cabrillo files from any logging program.
- **Upload your log at home:** contacts are linked to the place by the time you were there.
- **Confirmed by both sides:** a contact only counts when both logs match.
- **Operator profile:** your introduction, station, latest contacts and cards earned.
- **Open accounts:** what the site costs to run, what donations have brought in and what is still missing.

### What is being worked on

- **More places and awards:** geodesic marks, the Serras de Portugal award and the map positions still missing
- **Clubs and special callsigns:** several operators sharing one log
- **Awards for activators:** not just for hunters
- **Direct upload from logging programs:** the link is built and still has to be tested with real programs, such as Log4OM
- **Photos** of the places that don't have one yet

### Next steps

- Testing on a real server and getting an independent security check
- Opening the site to the public
- Direct link with HamDecoder
- English version of the site

| | |
|---|---|
| ![Map](imagens/portugalnoar-mapa.jpg) **Map** | ![Awards](imagens/portugalnoar-diplomas.jpg) **Awards** |
| ![Railway stations](imagens/portugalnoar-estacoes.jpg) **Railway stations** | ![On air](imagens/portugalnoar-noar.jpg) **On air and schedule** |
| ![Contests](imagens/portugalnoar-concursos.jpg) **Contests** | ![Logbook](imagens/portugalnoar-logbook.jpg) **Logbook** |
| ![Profile](imagens/portugalnoar-perfil.jpg) **Profile** | |

---

## Contacto · Contact

[ct7aos@gmail.com](mailto:ct7aos@gmail.com) · [QRZ.com](https://www.qrz.com/db/CT7AOS)

73, CT7AOS

<sub>As imagens usam dados de exemplo. / Screenshots use sample data. Foto / Photo: [Castelo de Bragança](https://commons.wikimedia.org/wiki/File:Castelo_de_Bragança.jpg), José Antonio Gil Martínez, [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/). Estações / Stations: © [OpenStreetMap](https://www.openstreetmap.org/copyright).</sub>
