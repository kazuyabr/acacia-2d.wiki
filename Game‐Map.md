# Guia de Mapa do Kaetram

O Kaetram usa o editor de mapas [Tiled](https://www.mapeditor.org) para gerenciar facilmente grandes mapas de tiles. Suportamos uma grande quantidade dos recursos do editor Tiled. Isso inclui rotações, ferramentas de polígono e animações. O programa funciona através do posicionamento em camadas de pedaços de uma folha de tiles em uma tela, esses pedaços (representados por suas dimensões em pixels, por exemplo, 16x16, 32x32, etc) são colocados um por um para produzir uma imagem. Uma vez que o mapa foi criado de acordo com o gosto do autor, ele é analisado pelo parser do Kaetram e todos os dados necessários são compactados de forma organizada.

## Conjuntos de Tiles

Cada mapa de tiles contém um ou mais conjuntos de tiles, estas são as imagens que usamos para posicionar os tiles. Um tile é um grupo definido de pixels do conjunto de tiles. Por exemplo, o Kaetram por padrão usa 16x16 pixels para representar um tile. Dada a versatilidade do motor do jogo, você pode colocar mapas de tiles maiores e, com alguns ajustes, fazê-los funcionar com o Kaetram. Cada tile na folha de tiles corresponde a um ID. O primeiro tile é o ID 0, o próximo é o ID 1, e assim por diante. Quando chegamos à borda da folha de tiles, passamos para a próxima linha e continuamos contando. Quando combinamos múltiplas folhas de tiles juntas, a contagem recomeça com cada nova folha de tiles. Quando realmente analisamos os dados da folha de tiles no cliente ou servidor, anexamos o último ID da folha de tiles anterior ao primeiro ID da próxima folha de tiles. Considere duas folhas de tiles de tamanho 1024x1024 pixels e um tamanho de tile de 16x16. Cada folha de tiles terá 4096 tiles. Como começamos a contar do 0, o último tile é 4095, significando que o primeiro ID de tile da segunda folha de tiles é 4096. Quando nos referimos a um ID de tile no cliente para fins de renderização, devemos primeiro identificar a qual folha de tiles o tile corresponde. Ao armazenar o primeiro e último ID de tile para cada folha de tiles, podemos facilmente iterar e determinar onde o tile pertence.

### Propriedades dos Conjuntos de Tiles

Os tiles em cada conjunto podem receber propriedades. Estas são fornecidas para manipular o comportamento dos elementos no jogo. Para acessar o menu de propriedades do tile, clique no botão de chave inglesa na parte inferior da janela de conjuntos de tiles.

![Propriedades do Conjunto de Tiles](https://i.imgur.com/r5a6446.png)

Você deve conseguir ver todos os tiles disponíveis no conjunto. Ao clicar neles, você tem algumas opções para manipular o tile em questão. No lado esquerdo, você pode adicionar propriedades. As propriedades disponíveis são as seguintes:

- `c` - (Não precisa de valor) Tile de colisão, este tile será considerado um tile de colisão e não será atravessável
- `v` - (Não precisa de valor) Representa um tile 'alto', ou seja, um tile desenhado por cima de outros jogadores e mobs
- `o` - (Não precisa de valor) Um tile de colisão interativo. Jogadores não podem andar sobre ele, mas podem se aproximar dele, momento em que o servidor trata a ação.
- `h`/`obs` (Não precisa de valor) Tiles obstrutivos/ocultos. São tiles que, quando na camada superior, os tiles das camadas abaixo não serão analisados. Usamos estes quando queremos eliminar renderização desnecessária de tiles.
- `cursor` - Recebe um valor string correspondente a um sprite de cursor. Só se aplica se o tile tiver a propriedade 'o'. Quando esta propriedade está presente, um cursor específico será mostrado quando o jogador passar o mouse sobre o tile.
- `tree`/`stump`/`cutstump` - Recebe um valor string relacionado ao tipo de árvore. Esta propriedade é usada pelo sistema de recursos para determinar o tipo de árvore e o toco que a substituirá quando for cortada. Isto faz parte do sistema de tiles dinâmicos que muda a natureza estática do mapa do mundo e transmite atualizações para todos os jogadores.
- `rock`/`rockbase`/`rockempty` - Igual às propriedades da árvore, mas usado para rochas.

![Exemplo de Propriedades](https://i.imgur.com/ARIwvYA.png)

As animações podem ser acessadas selecionando um tile e pressionando o botão da câmera no topo do aplicativo Tiled.

![Botão de Animação](https://i.imgur.com/Of5K5wM.png)

Este menu permite criar animações e especificar a velocidade de animação entre quadros. O cliente lida automaticamente com a animação. Você pode começar a adicionar animações arrastando e soltando os tiles no menu esquerdo do menu de animação. Comece com o tile que você selecionou.

![Menu de Animação](https://i.imgur.com/V2UwEwG.png)

## Camadas

O mapa de tiles contém uma série de camadas. Estas são divididas em dois tipos, camadas de objetos e camadas de tiles. Camadas de objetos são usadas para aplicar propriedades a uma parte específica do mapa. Por exemplo, podemos usar camada de objeto para tocar música quando um jogador entra em uma área. Camadas de tiles são onde toda a parte visual acontece. Usamos estas camadas para estruturar tiles uns sobre os outros.

![Camadas](https://i.imgur.com/HEWWCtl.png)

### Camadas de Tiles

Existem algumas camadas de tiles especiais que vamos discutir. Estas incluem as camadas 'blocking', 'entities' e 'plateau':

- Blocking: A camada de bloqueio é uma camada de colisão adicional usada em situações onde você não quer definir a propriedade do tile como colidindo o tempo todo, mas há momentos em que você quer que ele colida. Um exemplo inclui as bordas de penhascos, embora você queira que os jogadores andem sobre elas na maioria dos casos, você não quer que sejam atravessáveis quando em uma caverna e o penhasco deve atuar como uma parede.
- Entities: Tiles colocados na camada de entidades devem ser da folha de tiles `Entities`. O valor string da primeira propriedade do tile colocado na camada corresponde à chave do mob/item/NPC que queremos gerar.
- Plateau: Estes tiles especiais são usados para delimitar condições de movimentação e ataque dos mobs. Um mob que nasce em um plateau (padrão 0) só pode vagar dentro daquele plateau. Um mob ou um jogador que está em um nível de plateau inferior ao seu alvo pretendido não poderá usar ataques à distância. Isso é usado para evitar que jogadores usem pontos seguros para atacar mobs.

As camadas de tiles restantes são normalmente renderizadas e as respectivas propriedades dos tiles são armazenadas no arquivo de mapa exportado após o processamento.

> NOTA: Ao sobrepor tiles, geralmente é uma boa prática não desenhar tiles completos sobre outros tiles desnecessariamente. Embora isso não cause problemas (diferente de antes), por questão de convenção, quando possível e quando não houver restrições de tempo, ainda é uma boa prática remover os tiles que estão atrás de tiles completos. A propriedade `h` do tile lida com esses casos automaticamente e reduz o array de tiles para um se detectar que o tile é o mais alto em seu índice. Segue um exemplo:

> ![Tiles Desnecessários](https://i.imgur.com/Iy3aQUZ.png) ![Tiles Desnecessários](https://i.imgur.com/ITXkhUQ.png)

### Camadas de Objetos

Camadas de objetos são usadas para aplicar propriedades especiais a um ou mais tiles no mapa. Por exemplo, podemos especificar uma propriedade de porta em uma coordenada, ou podemos especificar uma área onde, se o jogador entrar, aplicamos uma sobreposição. Para criar um objeto em uma das camadas, selecione a camada e use uma das ferramentas de objeto na barra de ferramentas:

![Ferramentas de Objeto](https://i.imgur.com/RJMXSQz.png)

> Nota: É preferível usar objetos retangulares na maioria dos casos, embora polígonos sejam suportados, objetos retangulares produzem menos sobrecarga.

As seguintes camadas de objetos estão disponíveis:

- Dinâmico - Tiles dinâmicos são tiles que sofrem alterações de acordo com o progresso do jogador. Por exemplo, se um jogador completar uma conquista, uma porta pode se tornar acessível. Propriedades dinâmicas consistem em uma área retangular, a propriedade necessária para a área deve ser um tipo de objeto chamado `mapping`. A propriedade `mapping` é então conectada a outro objeto com o qual queremos que os tiles sejam substituídos após completar uma conquista ou missão (também especificada nas propriedades). Por exemplo:
  - ![Tiles Dinâmicos](https://i.imgur.com/JNSID46.png)

Neste exemplo, o objeto retangular mapeia para outro objeto retangular (ID 350). Quando a conquista com a chave `pathofdeath` for completada, a área vazia (para este exemplo) será substituída pelos tiles no objeto mapeado (ID 350).

- Overlay - A camada de objetos overlay cria objetos retangulares que alteram os gráficos no lado do cliente. Essas sobreposições também podem aplicar efeitos de status, por exemplo, ao entrar nas montanhas nevadas, um efeito de congelamento, um efeito de escurecimento e uma sobreposição de imagem de névoa são aplicados na tela de renderização superior:
  - ![Overlay](https://i.imgur.com/QZQcQ2y.png)

    Este sistema será expandido após mais decisões de desenvolvimento serem tomadas em relação ao sistema de renderização.

- PVP - Usado para indicar uma área na qual, se o jogador entrar, poderá atacar outros jogadores.

- Chests (Áreas de Baús) - Áreas de baús são usadas para tarefas de eliminação. Uma área de baú procurará todos os mobs na área, quando um jogador matar todos os mobs, um baú aparecerá. As propriedades para estes objetos são as seguintes:
  - `items` - Uma lista de chaves de itens que o baú irá dropar (separados por vírgula, escolhidos aleatoriamente).
  - `spawnX` - A coordenada X da grade onde o baú aparecerá.
  - `spawnY` - A coordenada Y da grade onde o baú aparecerá.
  - `achievement` - (Opcional) A chave de uma conquista que queremos recompensar o jogador.

- Chest (Baú) - Gera um único baú estático em uma coordenada (deve ter o tamanho de um tile, se maior, então a primeira coordenada do primeiro tile será usada). Um baú estático aparece e reaparece depois de ser saqueado. As propriedades para objetos de baú são as seguintes:
  - `items` - Uma lista de chaves de itens que o baú irá dropar (separados por vírgula, escolhidos aleatoriamente).
  - `achievement` - (Opcional) A chave de uma conquista que queremos recompensar o jogador.

- Doors (Portas) - As portas são tratadas inteiramente através do editor de mapas tiled. É uma questão de criar dois objetos, adicionar a propriedade personalizada `destination` a ambos (tipo objeto) e conectá-los. As propriedades disponíveis são as seguintes:
  - `destination` - O ID do objeto para o qual queremos teleportar o jogador (outro objeto de porta).
  - `quest`/`stage` - (Opcional) Usado para progressão de missões, usado para indicar que o jogador deve estar em um determinado estágio de uma missão antes de poder passar pela porta (a missão deve estar ativa). Depois que o jogador passar pela porta, a missão avançará.
  - `level` - (Opcional) Requer que um nível seja alcançado antes de passar.
  - `reqItem`/`reqItemCount` - (Opcional) Requer que um item esteja no inventário do jogador antes de passar (`reqItemCount` indica quantos desse item o jogador deve ter, padrão é 1 se não especificado).
  - `reqQuest` - (Opcional) Requer que uma missão seja completada antes de passar.
  - `reqAchievement` - (Opcional) Requer que uma conquista seja completada antes de passar.
    > ![Door](https://i.imgur.com/RtMhQAL.png)

- Warps - Warps são objetos para os quais o jogador pode se teleportar usando o menu de warp. Os warps e as propriedades especificadas no arquivo de mapa devem corresponder aos nomes enum de warp fornecidos nos `Módulos`. As propriedades disponíveis para um objeto de warp são:
  - `name` - O nome do warp (deve corresponder ao nome enum do warp).
  - `level` - (Opcional) Requer que um nível seja alcançado antes de poder usar o warp.
  - `quest` - (Opcional) Requer que uma missão seja completada antes de poder usar o warp.
  - `achievement` - (Opcional) Requer que uma conquista seja completada antes de poder usar o warp.

- Music (Música) - Similar a uma área de overlay, este é um objeto retangular simples (ou polígono) que especifica a chave da música que será tocada (corresponde ao nome do arquivo). As propriedades disponíveis são:
  - `song` - A chave da música que será tocada.

- Signs (Placas) - Objetos colocados em cima de tiles com a propriedade `o`. Ao interagir com o objeto, o jogo exibirá o texto da placa até que a lista de texto seja esgotada (a lista é uma série de palavras separadas por vírgulas). Cada vírgula representa uma bolha de texto no jogo. As propriedades disponíveis são:
  - `text` - O texto que será exibido no jogo, separado por vírgulas.

### Notas Extras

- É uma boa prática tentar colocar objetos na camada de tile que corresponde ao seu tipo (árvores na camada de árvores, água na camada de água, etc). Se você não tiver certeza, a camada miscelânea é um bom lugar para colocar objetos que não se encaixam em nenhuma outra camada.
- Ao colocar o chão, tenha pelo menos 3 camadas para o chão e comece a trabalhar com base na do meio. Isso porque certos tiles de chão têm tiles de terra abaixo deles.
- Evite criar camadas de tiles desnecessárias, isso pode levar a um arquivo de mapa desorganizado, que se torna muito mais difícil de manter.
- Use a viewport da câmera para espaçar áreas. A regra geral é que para o Kaetram, a câmera (com zoom no máximo) pode ver cerca de 30 tiles na largura e 15 tiles na altura. Isso pode variar dependendo do uso que você faz deste motor ou se você modificar o tamanho dos tiles.
- Não coloque as mesmas árvores uma ao lado da outra. As árvores são analisadas recursivamente procurando por todos os tiles vizinhos, então você deve dar pelo menos 1 tile de distância entre árvores iguais. Você pode colocar um `oak2` e `oak3` um ao lado do outro, mas não um `oak2` e `oak2`.
