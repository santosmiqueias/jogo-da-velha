# JOGO-DA-VELHA-
Criando um jogo da velha do início.

## Versões

- **`index.html`** — versão web animada. Basta abrir o arquivo no navegador (não precisa instalar nada).
- **`jogo da velha.py`** — versão original para terminal (`python "jogo da velha.py"`).

## O que a versão web tem

- **Adversário:** 2 jogadores no mesmo aparelho ou contra a CPU (Fácil, Médio ou Impossível, que usa minimax com poda alfa-beta e nunca perde).
- **Formatos:** partida avulsa, campeonato melhor de 3 ou melhor de 5, como no menu original. Quem começa alterna a cada partida.
- **Modo Infinito:** cada jogador mantém só 3 marcas; ao colocar a 4ª, a mais antiga some (ela pisca antes de sumir). Não existe "dar velha".
- **Jogada relâmpago:** 8 segundos por jogada, com barra de tempo; se acabar, uma casa é sorteada.
- **Animações:** traços de X e O desenhados, linha de vitória, confete, tabuleiro que treme na jogada inválida e balança no empate, troféu do campeão.
- **Trilha sonora adaptativa:** música gerada na hora (Web Audio) que acompanha o clima da partida. Começa calma e, conforme o tabuleiro enche, surgem ameaças de vitória, chega o match point ou o cronômetro aperta, ganha bateria, arpejo, melodia e velocidade (de 92 a 152 BPM). O medidor "Clima" no topo mostra o nível e o tabuleiro pulsa e brilha no ritmo.
- **Efeitos sonoros** sintetizados (música e efeitos têm botões separados), **desfazer**, teclado (1–9, setas, U, N).
- **Placar geral** com percentuais e histórico das últimas partidas, salvo no navegador.
