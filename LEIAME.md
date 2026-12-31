# ShadowOfTheColossus-X360

*[English](README.md) | Português*

Port nativo e não oficial de **Shadow of the Colossus** (PlayStation 2) para Xbox 360, **em desenvolvimento**.

Não é um emulador de PS2. O jogo é traduzido a partir do seu próprio disco para um `.xex` nativo, que roda direto no Xbox 360, com a placa de vídeo, o som e o controle do próprio console. Versão-base: a europeia (PAL, SCES-53326).

**Estado:** já dá para jogar num Xbox 360 de verdade. Os dois primeiros colossos já foram derrotados no console, e salvar e carregar funcionam. A velocidade ainda é o que mais trabalho (veja [Desempenho](#desempenho)). Falta testar os outros 14 colossos no console. Por enquanto esta página só mostra o projeto: ainda não há código nem download aqui.

**Nenhum dado do jogo é ou será incluído:** nada de ISO, arquivos do jogo, BIOS ou recursos da Sony. É preciso ter a sua própria cópia. Por favor, não me peça ISOs.

## Capturas

| | |
|---|---|
| ![Tela de título em português do Brasil](screenshots/01-title-screen.jpg) | ![Chegada ao Templo de Adoração](screenshots/02-arriving-at-the-shrine.jpg) |
| ![Erguendo a espada](screenshots/03-raising-the-sword.jpg) | ![Saída para o campo aberto](screenshots/04-open-field.jpg) |
| ![Cavalgando o Agro](screenshots/05-riding-agro.jpg) | ![Mirando com o arco](screenshots/06-aiming-the-bow.jpg) |

*Capturado de um Xbox 360 de verdade, com o jogo rodando em 1280x720.*

## Desempenho

Tudo abaixo foi medido num Xbox 360 de verdade.

### Antes e agora

Média de fps na mesma cena, a cutscene de abertura:

| Versão | 512x448 (original) | 1280x720 (HD) |
|---|---|---|
| 24 de dezembro de 2026 | 14,0 fps | |
| 25 de dezembro de 2026 | 17,9 fps | |
| 29 de dezembro de 2026, primeiras versões do dia | 18,5 fps | 16,4 fps |
| 29 de dezembro de 2026, última versão do dia | 20,2 fps | 17,9 fps |
| 30 de dezembro de 2026 | 22,0 fps | 19,1 fps |
| **31 de dezembro de 2026** | ainda não medido | **21,2 fps** |

O HD hoje roda mais rápido do que a resolução original rodava seis dias antes. Antes disso, em 21 de dezembro, uma sessão inteira em 512x448 tinha mediana de só uns 7 fps (em outro trajeto).

O campo aberto em 1280x720 foi de cerca de 9 fps, numa versão antiga, para mais de 20 agora.

### HD agora, 31 de dezembro de 2026

Uma sessão em 1280x720, da abertura até o segundo colosso:

| Parte do jogo | Média | Mínimo |
|---|---|---|
| Cutscene de abertura | 21,2 fps | 13,5 fps |
| Templo de Adoração, jogando | 16,9 fps | 16,2 fps |
| A cavalo pelo campo e pelo desfiladeiro | 22,2 fps | 19,0 fps |
| Segundo colosso, lutando no chão | 18,4 fps | 17,4 fps |
| Segundo colosso, escalando | 17,4 fps | 15,9 fps |

Do templo até a luta, todas as medições ficaram acima de 15 fps.

A luta com o primeiro colosso foi de 13,6 para 18,4 fps em 1280x720 (medida na versão logo antes desta). O momento mais pesado ainda é a queda de um colosso: média de 11,6 fps naquela versão, com mínimo de 10,8 (antes, 8,4). A versão mais recente tem uma mudança para essa cena, ainda não medida no console.

### Resolução original e HD, 30 de dezembro de 2026

O mesmo trajeto jogado duas vezes, uma em cada resolução:

| Parte do jogo | 512x448 (original) | 1280x720 (HD) |
|---|---|---|
| Cutscene de abertura | 22,0 fps | 19,1 fps |
| Templo de Adoração, cutscene | 21,9 fps | 19,5 fps |
| Templo de Adoração, jogando | 17,1 fps | 16,8 fps |
| Campo aberto, rochas e arco | 23,5 fps | 22,8 fps |
| **Os quatro juntos** | **21,8 fps** | **19,6 fps** |
| Momento mais lento | 14,4 fps | 14,0 fps |
| Tempo em 15 fps ou mais | 99% | 94% |

A coluna 512x448 é da versão logo antes da mais recente. A única mudança desde então é uma correção para o HD.

O HD desenha quatro vezes mais pontos na tela e custa só cerca de 10% da velocidade. A resolução original não é muito mais rápida porque a placa de vídeo não é o limite nela: quem limita é o processador, que tem quase o mesmo trabalho nas duas.

*Cada valor é a média de 5 segundos. Ficam de fora menus, telas de carregamento e tudo acima de 30 fps.*

### Comparado com o PS2

A Digital Foundry descreveu o original com saltos repentinos entre 30, 20 e 15 quadros por segundo ([Engadget, 2011, em inglês](https://www.engadget.com/2011-09-08-eurogamer-compares-ico-shadow-of-the-colossus-ps2-and-ps3-incar.html)). Os dois não foram medidos lado a lado.

## Correções recentes

- **Lutas mais fluidas em HD:** sombras escondidas atrás de outras coisas não são mais desenhadas, e o processador passa bem menos tempo esperando a placa de vídeo. Confirmado num Xbox 360 de verdade.
- **Paradas menores nas trocas de cena:** passar de uma região para outra parava o jogo por 0,2 a 0,3 segundo, e agora são cerca de 0,15. Confirmado num Xbox 360 de verdade. Ainda resta uma parada de cerca de meio segundo na abertura, no corte para a chuva.
- **Salvar:** a tela congela por cerca de metade do tempo de antes, e um jogo salvo assim carrega normalmente. Confirmado num Xbox 360 de verdade.
- **Quedas em HD:** uma proteção podia passar, por engano, parte do desenho da placa de vídeo para o processador, e o jogo caía para cerca de 9 fps. Nas mesmas cenas, agora ele fica em 14 fps ou mais. Confirmado num Xbox 360 de verdade.
- **Abertura mais fluida:** em 1280x720 o jogo agarrava nas trocas de cena. As paradas de 150 ms ou mais caíram de 14 para 3. Confirmado num Xbox 360 de verdade.
- **Tiara do Wander:** não mostra mais riscos verdes quando vista de longe. Confirmado num Xbox 360 de verdade.
- **Arco:** a mira não fica mais descontrolada. Confirmado num Xbox 360 de verdade.
- **Movimentos do cavalo:** o Agro obedece no toque rápido e segurando o analógico. Confirmado num Xbox 360 de verdade.

## Recursos

- Roda a partir da imagem do seu próprio disco, que nunca é modificada
- Os 5 idiomas originais (inglês, francês, alemão, italiano e espanhol) e mais o português do Brasil: menus, legendas, dicas e avisos
- Ícones dos botões do Xbox 360 no lugar dos do PlayStation, em todos os idiomas
- Tela larga em 16:9
- 7 resoluções internas, da original 512x448 até 1280x720, trocadas durante o jogo
- Vibração do controle
- Jogo salvo num memory card virtual de PS2

## Controles

| Botão | Ação |
|---|---|
| Analógico esquerdo / direito | Andar / câmera |
| Y | Pular |
| B | Ação, erguer a espada |
| A | Chamar e controlar o Agro, confirmar nos menus |
| X | Atacar |
| RB (segurar) | Agarrar |
| LB | Ver o colosso |
| LT / RT | Centralizar a câmera / zoom |
| Direcional para a esquerda e a direita | Trocar de arma |
| Start | Mapa |
| Os dois analógicos apertados juntos | Próxima resolução |

Esses são os botões de fábrica. Dá para mudar nas opções do próprio jogo.

## Achou um defeito?

Abra uma [issue](../../issues) e conte o que estava fazendo. O arquivo `ps2x_log.txt`, ao lado do `default.xex`, ajuda muito.

## Créditos

- [recomp-ShadowOfTheColossus-pc](https://github.com/volstants/recomp-ShadowOfTheColossus-pc), de volstants (GPL-3.0): o port de PC de onde este partiu
- [PS2Recomp](https://github.com/ran-j/PS2Recomp), de ran-j e colaboradores (GPL-3.0): o recompilador e o runtime por trás dele
- [PCSX2](https://pcsx2.net) e [Xenia](https://xenia.jp): usados para comparar e testar
- Team Ico e Japan Studio, pelo jogo

Shadow of the Colossus, PlayStation e PlayStation 2 são marcas da Sony Interactive Entertainment. Xbox 360 é marca da Microsoft. Projeto de fã, sem vínculo com essas empresas e sem o apoio delas.
