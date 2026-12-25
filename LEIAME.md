# ShadowOfTheColossus-X360

*[English](README.md) | Português*

Port nativo e não oficial de **Shadow of the Colossus** (PlayStation 2) para Xbox 360, **em desenvolvimento**.

Não é um emulador de PS2. O jogo é traduzido a partir do seu próprio disco para um `.xex` nativo, que roda direto no Xbox 360, com a placa de vídeo, o som e o controle do próprio console. Versão-base: a europeia (PAL, SCES-53326).

**Estado:** já dá para jogar num Xbox 360 de verdade. Os dois primeiros colossos já foram derrotados no console, e salvar e carregar funcionam. A velocidade ainda é o que mais trabalho (veja [Desempenho](#desempenho)). Falta testar os outros 14 colossos no console. Por enquanto esta página só mostra o projeto: ainda não há código nem download aqui.

**Nenhum dado do jogo é ou será incluído:** nada de ISO, arquivos do jogo, BIOS ou recursos da Sony. É preciso ter a sua própria cópia. Por favor, não me peça ISOs.

## Capturas

| | |
|---|---|
| ![Tela de título em português do Brasil](screenshots/01-title-screen.jpg) | ![Templo de Adoração](screenshots/02-shrine-of-worship.jpg) |
| ![Cavalgando o Agro](screenshots/03-riding-agro.jpg) | ![O primeiro colosso](screenshots/04-first-colossus.jpg) |
| ![Escalando o colosso](screenshots/05-climbing.jpg) | ![O golpe na marca](screenshots/06-colossus-sigil.jpg) |

*Capturado de um Xbox 360 de verdade, na resolução original do jogo, 512x448, em 16:9.*

## Desempenho

Medido num Xbox 360 de verdade, em 512x448:

| Sessão de jogo | Média | Mediana | Tempo em 15 fps ou mais | Tempo abaixo de 10 fps |
|---|---|---|---|---|
| Abertura, Templo de Adoração, campo aberto e a luta inteira com o segundo colosso (12 min, versão mais recente) | 18,1 fps | 15,6 fps | 64% | 5% |
| Abertura, menus, Templo de Adoração e saída a cavalo para o campo aberto (8 min, versão anterior) | 19,0 fps | 16,2 fps | 70% | 0% |
| Abertura, campo aberto e a luta inteira com o primeiro colosso (18 min, versão anterior, ainda sem nova medição) | 15,9 fps | 14,4 fps | 44% | 6% |

A versão mais recente melhorou principalmente a fluidez. Nas mesmas cenas da abertura, a média subiu de 17,3 para 18,9 fps, e os engasgos (quadros com mais de 100 ms) caíram de 41 para 17 por minuto. Na luta com o segundo colosso, caíram de cerca de 88 para 40 por minuto. O momento mais lento agora é a morte desse colosso, entre 6 e 9 fps.

Em 1280x720, o campo aberto ficava em cerca de 9 fps de média (de 7 a 10) numa versão anterior, ainda sem nova medição, então a resolução para jogar continua sendo 512x448.

O fps varia conforme a região do mapa e o que você está fazendo: as lutas com os colossos e as áreas abertas pesam mais do que os lugares pequenos.

## Correções recentes

- **Lutas e abertura mais fluidas:** o desenho na placa de vídeo ficou bem mais leve, e ela não segura mais o jogo em 512x448. Confirmado num Xbox 360 de verdade.
- **Arco:** a mira não fica mais descontrolada. Confirmado num Xbox 360 de verdade.
- **Movimentos do cavalo:** um toque rápido para um lado podia fazer o Agro virar primeiro para o lado contrário. Agora ele obedece no toque e segurando o analógico. Confirmado num Xbox 360 de verdade.

## Recursos

- Roda a partir da imagem do seu próprio disco, que nunca é modificada
- Os 5 idiomas originais (inglês, francês, alemão, italiano e espanhol) e mais o português do Brasil: menus, legendas, dicas e avisos
- Ícones dos botões do Xbox 360 no lugar dos do PlayStation, em todos os idiomas
- Tela larga em 16:9
- 7 resoluções internas, da original 512x448 até 1280x720, trocadas durante o jogo (a recomendada é 512x448; 1280x720 funciona no console, mas com cerca de metade da velocidade)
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
