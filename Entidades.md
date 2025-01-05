# Entidades

Uma entidade dentro do Kaetram pode se referir a qualquer objeto com o qual o jogador pode interagir. A seguir está uma lista de todas as entidades disponíveis no jogo:

- Personagens dos Jogadores
- Monstros
- NPCs
- Mascotes
- Itens
- Baús
- Projéteis
- Efeitos especiais

Entre estes, uma subclasse chamada `Character` indica entidades que podem se mover, realizar combate, ter efeitos de status e podem interagir mais ativamente com o jogador. O jogador, monstros e mascotes são todas subclasses de personagens. Todos eles podem participar de combates ou se mover pelo mapa.

## Adicionando uma entidade ao jogo

Quase todas as entidades seguem um procedimento similar ao serem adicionadas ao jogo. Primeiro e mais importante, você deve ter a imagem do sprite associada a cada entidade. Para itens é uma única imagem de 16x16, para o resto geralmente consiste em uma folha de sprites com todos os quadros de animação.

Em seguida, você deve ir para `packages/client/data/sprites.json`. Este é um arquivo bastante grande, no entanto, tentei organizar as entidades em grupos, separados por um espaço. Aqui você deve primeiro fornecer o caminho (relativo à pasta `sprites` em `packages/client/public/img/sprites`). Este caminho é usado para separar cada sprite em categorias (`player`, `npc`, `mobs`, etc.). No caso do jogador, também dividimos em subcategorias (`helmet`, `chestplate`, `legplates`, etc.) No final do arquivo, os itens são definidos. Recentemente, tentamos condensar a quantidade de informações neste arquivo tendo variáveis predefinidas para entidades que seguem o mesmo formato em todo o jogo. No caso dos itens, fornecemos apenas o caminho, e os valores padrão são substituídos durante a inicialização (ou seja, seus deslocamentos). Os valores padrão podem ser substituídos, aqui está um exemplo de uma entidade com todas as propriedades:

    {
        "id": "mobs/beetle",
        "width": 64,
        "height": 72,
        "idleSpeed": 300,
        "animations": {
            "atk_right": {
                "length": 6,
                "row": 0
            },
            "walk_right": {
                "length": 6,
                "row": 1
            },
            "idle_right": {
                "length": 2,
                "row": 2
            },
            "atk_up": {
                "length": 6,
                "row": 3
            },
            "walk_up": {
                "length": 6,
                "row": 4
            },
            "idle_up": {
                "length": 2,
                "row": 5
            },
            "atk_down": {
                "length": 6,
                "row": 6
            },
            "walk_down": {
                "length": 6,
                "row": 7
            },
            "idle_down": {
                "length": 2,
                "row": 8
            }
        },
        "offsetX": -24,
        "offsetY": -54
    },

Analisando em detalhes, esta é uma lista de todas as propriedades e seus significados:

- `id` - Refere-se ao caminho do arquivo de imagem relativo ao diretório de imagens `sprites`. No exemplo acima, o caminho da imagem é `packages/client/public/img/sprites/mbos/beetle.png`.
- `width`/`height` - A largura e altura de um quadro. Isso não é o mesmo que as dimensões da imagem, apenas um quadro singular. Você geralmente pode determinar isso dividindo a largura/altura pela quantidade de quadros.
- `idleSpeed` - Substituição de quão rápida queremos que seja a velocidade da animação quando a entidade está ociosa.
- `animations` - Um dicionário de objetos contendo animações para cada ação que a entidade irá executar. Geralmente para monstros/jogadores/mascotes, a lista disponível de ações é `idle|walk|atk|atk___down|right|up`. Para o jogador, uma ação adicional para `bow_atk` foi adicionada ao usar arcos. O formato exato para cada entidade pode ser encontrado em `packages/client/src/utils/util.ts` na função `getDefaultAnimations()`. O comprimento indica quantos quadros percorrer, e a linha qual linha dentro da folha de sprites selecionar.
- `offsetX`/`offsetY` - Estas são propriedades de deslocamento usadas para posicionar adequadamente a entidade em relação a um tile. Isso se deve ao fato de que o ponto de ancoragem da imagem está no canto superior esquerdo, então temos que deslocar o sprite para ser centralizado em relação a isso. O padrão é -16 se não especificado, a menos que predefinido em `getDefaultOffset` no arquivo `util.ts`.

Depois de ter adicionado a entidade de sua escolha ao `sprites.json` (e na pasta apropriada dos sprites), você deve configurar suas propriedades, se aplicável. Isso geralmente é o caso para itens, monstros e NPCs. Podemos definir seu respectivo arquivo no lado do servidor. Vá para `packages/server/data/` e aqui você verá `mobs.json`, `npcs.json` e `items.json`. Escolha o arquivo apropriado. Aqui você pode copiar um dos exemplos existentes e alterar os valores de acordo com suas necessidades. Observe que no caso de `items.json`, os itens geralmente são agrupados por capacetes, peitorais, perneiras, então tente seguir essa ordem de alguma forma. No caso de itens diversos aleatórios, eles estão localizados mais abaixo no arquivo.
