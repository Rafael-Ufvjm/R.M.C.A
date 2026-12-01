# R.M.C.A — Conecta Dupla

Jogo cooperativo local em HTML5 (`conecta-dupla.html`) desenvolvido para experimentos de **IHC e Colaboração / TCAC (Trabalho Cooperativo Apoiado por Computador)** — *Eixo 3: construção coletiva de soluções*.

**Autores:** Rafael Martins · Márcio Antônio · Christian Netto · Álex Herivelton

---

## Como executar

Não requer servidor nem dependências externas: basta abrir o arquivo [`conecta-dupla.html`](conecta-dupla.html) diretamente em qualquer navegador moderno.

---

## Como o jogo funciona

**Conecta Dupla** é um jogo de plataforma cooperativa para **2 pessoas no mesmo teclado** (`J1` de cachecol azul e `J2` de cachecol laranja). Nenhuma fase pode ser vencida individualmente: a dupla precisa se coordenar, dividir papéis e agir em conjunto para avançar.

### Fluxo da partida (3 passos)

1. **Menu principal**
   - **Escolha do modo de jogo:** *Clássico* ou *Corda*.
   - **Condição da rodada** *(para comparação experimental)*:
     - **Comunicação livre:** os jogadores podem conversar normalmente.
     - **Em silêncio (sem falar):** comunicação verbal proibida; a dupla depende apenas da observação mútua (*awareness*).
     - **Só gestos:** sem palavras faladas, apenas gestos e apontamentos.
   - **Identificação da dupla (opcional):** apelido de até 24 caracteres (ex.: `Dupla 3`).
2. **Seleção de personagens**
   - Cada jogador escolhe entre **10 animais**: Pinguim, Gato, Cachorro, Coelho, Raposa, Panda, Sapo, Capivara, Pintinho e Coala.
   - Seleção por clique nos botões `J1`/`J2` ou pelas teclas de movimento (`WASD` para J1, setas para J2).
3. **Seleção de cenário**
   - Escolha entre **6 temas visuais** com efeitos animados: *Deserto*, *Praia*, *Floresta*, *Céu*, *Montanha nevada* e *Oceano*.

Ao concluir todas as fases do modo escolhido, o jogo exibe o **resumo de desempenho** (tempo por fase, quedas e reinícios), **perguntas norteadoras para reflexão da dupla** e salva os dados no **Histórico** local do navegador.

---

## Controles

| Ação | Jogador 1 (`J1` · Azul) | Jogador 2 (`J2` · Laranja) |
| :--- | :---: | :---: |
| Mover para esquerda / direita | `A` / `D` | `←` / `→` |
| Pular | `W` | `↑` |
| Segurar / ancorar *(apenas modo Corda)* | `S` | `↓` |
| Puxar a corda *(apenas modo Corda)* | `W` *(segurando ou com o parceiro ancorado)* | `↑` *(segurando ou com o parceiro ancorado)* |

### Atalhos gerais
- `R`: reinicia a fase atual (zera checkpoint, placas, portas, pontes e gemas coletadas).
- `Esc`: pausa ou retoma a partida (no menu de pausa, apresentadores também podem reiniciar ou **pular a fase**).
- `Enter`: inicia/avança nas telas de menu, introdução e conclusão de fase.

---

## Regras do jogo

### Regras gerais (válidas para os dois modos)

- **Vitória simultânea:** a fase só é concluída quando **J1 e J2 chegam juntos** ao objetivo final e estão apoiados no chão ao mesmo tempo.
- **Empilhamento (subir na cabeça):** um jogador pode pular sobre a cabeça do parceiro para alcançar plataformas mais altas. Quem está em cima acompanha o movimento horizontal de quem está embaixo.
- **Placas de pressão comuns (roxa, verde-água, amarela e verde):** mantêm portas abertas ou pontes/degraus ativos **apenas enquanto** houver alguém em cima delas. Ao sair da placa, a porta fecha ou a ponte desaparece. *(Se um jogador estiver exatamente no espaço da porta/ponte no momento do fechamento/ativação, o bloco aguarda ele sair para não prendê-lo).*
- **Placa rosa cooperativa (`os 2 juntos`):** só é ativada quando **J1 e J2 pisam nela simultaneamente**. Uma vez ativada, a porta rosa permanece aberta pelo resto da tentativa.
- **Perigos e quedas:** tocar em **espinhos** ou cair fora da área inferior da tela conta como queda (`quedas` no placar).

---

### Modo Clássico (3 fases)

Focado em divisão de papéis, placas de pressão e afinidade elemental por cor:

- **Água azul:** apenas o **J1 (cachecol azul)** atravessa com segurança; o J2 cai se pisar nela.
- **Lava laranja:** apenas o **J2 (cachecol laranja)** atravessa com segurança; o J1 cai se pisar nela.
- **Respawn individual:** ao cair na poça da cor errada, em espinhos ou fora do mapa, apenas o jogador que caiu retorna ao ponto inicial da fase.
- **Objetivo:** cada jogador deve entrar na sua respectiva porta final (`J1` azul e `J2` laranja).

**Fases:**
1. **Abre pra mim?** *(Interdependência e coordenação)* — Um segura a placa roxa para o outro passar, troca os papéis e cada um atravessa a poça da sua cor até sua porta.
2. **Confia em mim** *(Confiança e percepção social / awareness)* — Um mantém a ponte amarela ativa sobre os espinhos enquanto o outro atravessa; no muro final, sobem um na cabeça do outro e usam a placa verde para criar o degrau do parceiro. *(Esta fase também possui gemas opcionais azul e laranja).*
3. **Cada um no seu papel** *(Divisão de papéis, comunicação e decisão conjunta)* — Caminhos separados (J2 por cima, J1 por baixo), onde a placa de um abre a porta do outro, culminando na placa rosa que exige os dois juntos.

---

### Modo Corda (3 fases)

Os dois personagens ficam fisicamente conectados por uma corda (comprimento máximo padrão de `144 px`):

- **Física da corda:** quando esticada, a corda limita a distância entre os dois jogadores e transmite impulso/tração conforme quem está ancorado, no chão ou no ar.
- **Ancorar / Segurar (`S` ou `↓`):**
  - **No chão:** fixa o jogador com uma âncora (`⚓`), impedindo que seja puxado pelo peso do parceiro.
  - **Na parede ou na argola dourada:** permite pendurar-se no ar (alcance próximo à argola).
- **Estamina das mãos:** pendurar-se em argolas ou paredes consome a barra de energia acima do personagem (aprox. **5 segundos** de duração). Se a barra esvaziar, o jogador solta automaticamente por cansaço e só recupera a força ao pisar no chão.
- **Balançar e puxar (`W` ou `↑`):** enquanto um jogador está ancorado, quem está pendurado/no ar pode balançar com esquerda/direita; segurar `W`/`↑` (estando ancorado ou com o parceiro ancorado) encurta a corda (até `36 px`), puxando o parceiro para cima ou atravessando vãos.
- **Bandeiras de checkpoint:** tocar uma bandeira salva um ponto de controle para a dupla.
- **Respawn conjunto:** se **qualquer** um dos jogadores cair em espinhos ou fora da tela, **os dois voltam juntos** para o último checkpoint salvo (ou início da fase).
- **Objetivo:** ambos devem alcançar a área de **CHEGADA** simultaneamente.

**Fases:**
1. **Amarrados** *(Interdependência: o que um faz afeta o outro)* — Uso da argola dourada para balançar até a outra plataforma, alcançar a bandeira e puxar o parceiro.
2. **Confia em mim** *(Confiança e percepção social / awareness)* — Travessia por duas argolas em sequência sobre espinhos antes que a estamina acabe, seguida de empilhamento para alcançar o topo e puxar o parceiro.
3. **Sincronia** *(Coordenação e decisão conjunta)* — Superação da placa roxa com a corda curta, puxada sincronizada após a argola no exato momento em que o parceiro solta e ativação conjunta da placa rosa antes da chegada.

---

## Histórico e coleta de dados

O jogo registra automaticamente todas as rodadas concluídas no `localStorage` do navegador (chave `conectaDupla.rodadas.v2`), armazenando:
- Número da rodada, identificação da dupla, modo de jogo, condição de comunicação, cenário e personagens escolhidos;
- Tempo total e tempo individual das fases 1, 2 e 3;
- Total de quedas, itens (gemas) coletados, reinícios e horário.

Na tela **Histórico** (acessível pelo Menu ou ao fim da partida), é possível:
- Visualizar médias de tempo e quedas agrupadas por **jogo + condição**;
- **Baixar CSV** (`conecta-dupla-rodadas.csv`, separado por `;`);
- **Copiar tabela** para a área de transferência (formato tabulado, pronto para colar em planilhas);
- **Limpar histórico** (com confirmação em dois cliques).
