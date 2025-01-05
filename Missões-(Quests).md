# Sistema de Missões

Missões consistem em uma série de tarefas (estágios) que o jogador deve completar para finalizar a missão. Uma missão completa pode conceder múltiplas recompensas, como itens, habilidade de acessar novas áreas (através de regiões dinâmicas), experiência em habilidades, novos feitiços/habilidades (em breve), ou acesso a um item. As missões consistem em dois arquivos, o JSON da missão e o arquivo TypeScript da missão. O JSON contém todos os dados da missão, como o nome exibido ao jogador, a descrição, os requisitos, estágios, etc. O arquivo TypeScript da missão é uma subclasse da classe `Quest`, que contém a lógica de código para manipular missões. Funções dentro da subclasse podem ser sobrescritas para cenários e situações especiais (por exemplo, queremos que portas tenham uma mensagem diferente quando não podem ser acessadas).

## Adicionando uma nova missão

O seguinte é o mínimo absoluto necessário para adicionar uma missão. Note que o dicionário de estágios está vazio, resultando na missão sendo marcada como completa quando implementada no jogo.

Primeiro, crie um novo arquivo JSON (o nome deve ser todo em minúsculas) em `packages/server/data/quests/`.
testquest.json

```
{
    "name": "Test Quest",
    "description": "This is a demo short description.|This is a demo long description.",
    "rewards": ["A test reward", "420 Smithing experience"],
    "stages": {}
}
```

Em segundo lugar, crie um arquivo TypeScript para a missão em `/packages/server/src/game/entity/character/player/quest/impl`.

```
import Quest from '../quest';
import Data from '../../../../../../../data/quests/testquest.json';

export default class TestQuest extends Quest {
    public constructor(key: string) {
        super(key, Data);
    }
}
```

Por fim, você deve adicionar a chave ao arquivo `index.ts` no mesmo diretório em que você está.

```
...
import testquest from './testquest';

export default {
    ...
    testquest
}

```

Basicamente é isso. Isso irá inicializar uma missão vazia, e quando você fizer login, a missão será exibida como concluída (porque não há estágios).

## Detalhando o sistema de missões

Para esta seção, vamos examinar a missão Miner's Quest II (Missão do Minerador II). Note que esta missão não contém todos os valores possíveis, no entanto, vamos abordar tudo que não está incluído nesta missão logo abaixo.

```
{
    "name": "Miner's Quest II",
    "description": "The miner is at it again, this time he doesn't just need ores.|The miner requires your help once again, this time his sketch creations include bars of metals and stuff like that. You should probably go see what he's up to and whatnot.",
    "rewards": ["Access to the mining cave"],
    "skillRequirements": {
        "mining": 30
    },
    "questRequirements": ["minersquest"],
    "stages": {
        "0": {
            "task": "talk",
            "npc": "miner",
            "text": [
                "Oh it's you again, seems you didn't learn your lesson last time.",
                "Anyway, what do you say you help me out again, this time I need",
                "to do something with the ores I've collected.",
                "But I'm not gonna give them to you, you have to actually go",
                "and collect ores again and this time smelt them.",
                "Doesn't that sound like an amazing deal where only I benefit?",
                "Tell you what, you help me out and I will give you access to",
                "my special secret cave where only miners are allowed.",
                "Okay so anyway, I need you to bring me 5 tin bars, 5 copper bars."
            ],
            "completedText": ["Please hurry, the time is ticking!", "Bring me 5 tin bars and 5 copper bars."]
        },
        "1": {
            "task": "talk",
            "npc": "miner",
            "hasItemText": [
                "Oh wonderful, but unfortunately it's not enough.",
                "I want you to bring me 5 bronze bars."
            ],
            "completedText": ["Please hurry, the time is ticking!", "Bring me 5 bronze bars."],
            "itemRequirements": [
                {
                    "key": "tinbar",
                    "count": 5
                },
                {
                    "key": "copperbar",
                    "count": 5
                }
            ]
        },
        "2": {
            "task": "talk",
            "npc": "miner",
            "hasItemText": [
                "Okay fine, I think I'm done sending you on errands.",
                "For now that is, who knows maybe I'll need you in",
                "the future for redundant tasks like these.",
                "Thank you for your help, I guess you can use my cave now."
            ],
            "itemRequirements": [
                {
                    "key": "bronzebar",
                    "count": 5
                }
            ],
            "popup": {
                "title": "Quest completed!",
                "text": "@green@You have just finished @crimson@Miner's Quest II@green@. You've been awarded @crimson@Access to the mining cave@green@!",
                "colour": "#33cc33"
            }
        }
    }
}
```

#### O objeto da missão

Usando a Missão do Minerador II, as chaves têm as seguintes funcionalidades:

- `name` - Este é o nome da missão que o jogador vê, portanto, certifique-se de que esteja formatado corretamente.
- `description` - O componente de descrição contém tanto a descrição curta quanto a longa. A primeira metade do delimitador | é a descrição curta, e a última é a descrição longa.
- `rewards` - Estas são as recompensas que queremos mostrar aos jogadores (como visto no registro de missões).
- `skillRequirements` - Um dicionário contendo as habilidades que o jogador deve ter antes de iniciar a missão. Se o jogador não cumprir esses requisitos, não há prompt de missão. A chave é o nome da habilidade em minúsculas (veja `modules.ts`) para uma enumeração de todas as habilidades, e o valor é o nível necessário.
- `questRequirements` - Uma matriz contendo as chaves das missões necessárias para iniciar a missão atual. Isso deve corresponder à chave da missão conforme o arquivo TypeScript.
- `stages` - Um dicionário contendo as etapas da missão. A chave é o número da etapa (0, 1, 2), e o valor é um objeto contendo dados para cada etapa (veja abaixo).

Os seguintes são valores que não estão presentes no exemplo da missão, mas podem ser usados:

- `hideNPCs` - Um dicionário de chaves de NPCs que queremos ocultar. A chave é a chave do NPC que estamos ocultando (veja `npcs.json`), e o valor pode ser `after`/`before`. Se definido como after, o NPC com a respectiva chave será ocultado após a missão ser concluída, e vice-versa para `before`.
- `difficulty` - Parâmetro usado para organizar missões no registro de missões por dificuldade.

#### O objeto de etapa

Cada etapa dentro da lista de etapas pode conter várias variáveis. Dentro do objeto de etapa, uma chave e valor `task` deve ser fornecido, isso determina a tarefa necessária para progredir através da etapa da missão. Atualmente existem 4 tarefas disponíveis que você pode escolher, estas são `talk`, `kill`, `door` e `tree`. Modificar o `quest.ts` e incluir uma verificação de missão no manipulador para uma ação é uma maneira de adicionar etapas adicionais. No entanto, isso está fora do escopo deste documento.

- `talk` - A tarefa de fala requer que o jogador se comunique com um NPC para progredir na missão.
- `kill` - A tarefa de matar requer que o jogador mate uma certa quantidade de mobs para progredir.
- `door` - A tarefa de porta requer que o jogador passe por uma porta para progredir. A porta DEVE ter uma propriedade de missão e uma propriedade de etapa que pertence à missão (no editor de mapas Tiled).
- `tree` - A tarefa de árvore requer que um jogador corte uma árvore específica e uma certa quantidade para progredir.
Dependendo da tarefa especificada, diferentes variáveis podem ser especificadas.

Olhando o exemplo acima com a Missão do Minerador, vamos analisar as propriedades disponíveis para a tarefa de fala e o que cada uma significa:

Tarefa `talk`:

- `npc` - A chave do NPC com o qual o jogador deve interagir (veja `npcs.json` para uma lista de chaves).
- `text` - Este é o array de texto que o jogador vê do NPC quando o estágio não foi iniciado. O jogador deve passar por cada índice no array, e uma vez que tenha esgotado o diálogo, o estágio progredirá (se cumprir os requisitos do estágio).
- `completedText` - Este é o array de texto que o NPC repetirá quando o jogador tentar falar com eles após completar o estágio. Caso o NPC exija que o jogador traga um item e eles não o tenham, este é o texto de fallback quando o jogador fala com o NPC novamente.
- `hasItemText` - O array de texto que será exibido pelo NPC se o jogador tiver os requisitos necessários para o estágio.
- `itemRequirements` - Um array de dicionários de itens que representa os itens que o jogador deve ter em seu inventário para progredir para o próximo estágio (cada objeto dicionário deve conter uma chave e contagem). No exemplo acima, o jogador deve ter 5 barras de estanho e 5 barras de cobre, a chave para itens pode ser encontrada em `items.json`.
- `popup` - O popup é exibido quando o jogador termina a missão. É recomendado apenas copiar e colar o formato e usar outras missões como exemplos.

Parâmetros adicionais que não são especificados:

- `itemRewards` - Mesma formatação que `itemRequirements`. Estes são itens que são concedidos ao jogador após a conclusão do estágio. Se o jogador não tiver espaço suficiente em seu inventário para armazenar estes itens, não poderá completar a missão.

Tarefa `kill`:

- `mob` - Usado para especificar a chave para um mob se a tarefa for uma tarefa de matar.
- `mobCountRequirement` - O número de mobs com a chave especificada que o jogador deve matar para completar o estágio. A progressão é feita automaticamente assim que derrotarem os mobs necessários.

Exemplo de um estágio com requisito de mob:

```
"3": {
    "task": "kill",
    "mob": ["santa"],
    "mobCountRequirement": 1
},
```

`tree` task:

- `tree` - A chave da árvore que o jogador deve cortar para progredir para o próximo estágio (veja trees.json).
- `treeCount` - A quantidade de árvores que o jogador deve cortar para progredir para o próximo estágio.

Para uma tarefa de porta, você deve apenas especificar a tarefa como porta, e configurar o objeto de porta no editor de mapas Tiled para conter a chave da missão e o estágio necessário. Aqui está um exemplo:

![Exemplo de Porta](https://i.imgur.com/zAJa2ml.png)

No exemplo acima, o jogador deve estar no estágio 1 da missão `tutorial` para poder passar pela porta. Se o jogador não atender aos requisitos, não poderá passar pela porta. Se o jogador estiver no estágio 1, poderá passar pela porta e a missão progredirá para o estágio 2.

Além disso, segue um exemplo de substituição das mensagens da porta do arquivo `evilsanta.ts`:

```
protected override handleDoor(door: ProcessedDoor, player: Player): void {
    log.debug(`[${this.name}] Door: ${door.x}-${door.y} - stage: ${this.stage}.`);

    if (this.stage === 0) return player.notify(`misc:WHY_GO_THERE`);

    // If the player is not on the correct stage, don't let them through.
    if (this.stage < door.stage) return player.notify(`misc:DONT_THINK_GO_IN`);

    // Handle door requiring an item to proceed (and remove the item from the player's inventory).
    if (door.reqItem) {
        let count = door.reqItemCount || 1;

        if (!player.inventory.hasItem(door.reqItem, count))
            return player.notify('misc:NO_KEY_DOOR');

        player.inventory.removeItem(door.reqItem, count);

        player.notify(`misc:DOOR_KEY_CRUMBLES`);
    }

    // Let the super class handle the rest.
    super.handleDoor(door, player);
}
```

O `handleDoor` padrão apenas verifica os requisitos de estágio e retorna um texto padrão. Neste exemplo, sobrescrevemos a função para substituir nossas próprias mensagens sob certas condições, como por exemplo, se o jogador estiver no estágio 0 (ou seja, não iniciou a missão) enviaremos uma notificação "Por que eu iria entrar ali?" quando ele tentar passar pela porta prematuramente. No caso da missão ter iniciado, mas o jogador não estar no estágio correto, enviaremos uma notificação "Acho que não deveria entrar ali ainda..." Por último, adicionamos uma verificação de `reqItem` e `reqItemCount` (ambos especificados no objeto da porta de forma similar ao exemplo acima). Estes verificam se o jogador possui o item necessário e a quantidade em seu inventário para poder passar pela porta. Note que estas duas variáveis podem ser aplicadas a portas que não são de missões também, esta é apenas uma sobrescrita para exibir uma mensagem diferente.
