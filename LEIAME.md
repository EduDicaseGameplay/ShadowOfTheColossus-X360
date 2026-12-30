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

Medido num Xbox 360 de verdade em **1280x720**, sem contar menus e telas de carregamento:

| Parte do jogo | Média | Do menor ao maior |
|---|---|---|
| Cutscene de abertura | 18,3 fps | 12 a 28 |
| Templo de Adoração, cutscene | 16,5 fps | 13 a 23 |
| Templo de Adoração, jogando | 16,5 fps | 15 a 19 |
| Campo aberto a cavalo | **20,0 fps** | 18 a 21 |
| Rochas, árvores e arco | **21,2 fps** | 18 a 24 |
| Luta com o primeiro colosso (versão um pouco anterior) | 13.6 fps | 11 to 17 |

Cada valor é a média de 5 segundos. Na sessão mais recente, 89% do tempo ficou em 15 fps ou mais, e nunca abaixo de 10. O momento mais lento medido até agora em 720p é a queda do primeiro colosso, com 8,4 fps na versão um pouco anterior.

Numa versão antiga, o campo aberto rodava a cerca de 9 fps em 1280x720. Agora roda a cerca de 20.

**Comparado com o PS2:** a Digital Foundry descreveu o original com saltos repentinos entre 30, 20 e 15 quadros por segundo ([Engadget, 2011, em inglês](https://www.engadget.com/2011-09-08-eurogamer-compares-ico-shadow-of-the-colossus-ps2-and-ps3-incar.html)). Fora das lutas, este port fica na maior parte do tempo na faixa de 15 a 20, desenhando quatro vezes mais pontos na tela (1280x720 em vez de 512x448). Os dois não foram medidos lado a lado.

O fps varia conforme a região do mapa e o que você está fazendo: as lutas com os colossos são a parte mais pesada.

## Correções recentes

- **Abertura mais fluida:** em 1280x720 o jogo agarrava nas trocas de cena. As paradas de 150 ms ou mais caíram de 14 para 3. Confirmado num Xbox 360 de verdade.
- **Tiara do Wander:** não mostra mais riscos verdes quando vista de longe. Confirmado num Xbox 360 de verdade.
- **Arco:** a mira não fica mais descontrolada. Confirmado num Xbox 360 de verdade.
- **Movimentos do cavalo:** o Agro obedece no toque rápido e segurando o analógico. Confirmado num Xbox 360 de verdade.

## Recursos

- Roda a partir da imagem do seu próprio disco, que nunca é modificada
- Os 5 idiomas originais (inglês, francês, alemão, italiano e espanhol) e mais o português do Brasil: menus, legendas, dicas e avisos
- Ícones dos botões do Xbox 360 no lugar dos do PlayStation, em todos os idiomas
- Tela larga em 16:9
- 7 resoluções internas, da original 512x448 até 1280x720, trocadas durante o jogo (as menores são mais rápidas)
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
