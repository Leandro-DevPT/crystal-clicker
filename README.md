# CRYSTAL CLICKER

**CRYSTAL CLICKER** é um jogo incremental 2D para navegador. Clica num cristal mágico, ganha moedas, compra melhorias, coleciona Pets e artefactos, explora mundos e faz Rebirth para aumentar permanentemente o teu poder.

O jogo é individual e funciona sem conta ou servidor. A interface e o progresso foram feitos para correr localmente no navegador.

## Começar a jogar

1. Abre [`index.html`](./index.html) num navegador moderno, como Chrome, Edge ou Firefox.
2. Clica no cristal para ganhar as primeiras moedas.
3. Usa o menu lateral para abrir as lojas, consultar o inventário e acompanhar a progressão.

Não é necessário instalar dependências, compilar o projeto ou iniciar um servidor.

## Controlos e interface

- **Clicar ou tocar no cristal:** ganhar moedas.
- **Tecla Espaço:** clicar no cristal quando o foco não está num campo de texto ou botão.
- **Menu lateral:** navegar entre Jogabilidade, Upgrades, Itens, Pets, Ovos, Mundos, Rebirth, Conquistas, Códigos e Definições.
- **Barra superior:** consultar moedas, Gems e Rebirths.

O jogo adapta-se a ecrãs móveis. As definições permitem ativar sons e reduzir animações.

## Ciclo principal

1. Ganha moedas ao clicar e, mais tarde, com Auto Click.
2. Compra upgrades e ovos para aumentar a produção.
3. Equipa Pets e artefactos para acumular bónus.
4. Desbloqueia mundos com base nas moedas ganhas ao longo da aventura.
5. Faz Rebirth quando tiveres moedas suficientes e continua com um multiplicador permanente maior.

Os ganhos podem ser fracionários; o jogo apresenta casas decimais quando necessário.

## Moedas, Gems e multiplicadores

- **Moedas:** usadas nos upgrades, nos ovos de cada mundo e em vários itens.
- **Gems:** obtidas em Rebirths, conquistas, recompensas diárias e códigos; podem comprar o Gem Egg, alguns artefactos e espaços extra.
- **Multiplicador permanente de Rebirth:** começa em ×1 e aumenta em ×0,5 por Rebirth.
- **Multiplicador de mundo:** aumenta à medida que exploras mundos mais avançados.
- **Pets e artefactos:** os respetivos efeitos combinam-se com os restantes multiplicadores.
- **Evento de fim de semana:** aos sábados e domingos, os ganhos de moedas são multiplicados por ×2, segundo a data local do dispositivo.
- **Boosts temporários:** aparecem na interface enquanto estão ativos.

## Upgrades

Os upgrades normais são comprados com moedas. O preço sobe a cada nível segundo a fórmula `preço base × crescimento ^ nível atual`, arredondada para baixo.

| Upgrade | Preço inicial | Crescimento do preço | Efeito |
|---|---:|---:|---|
| Click Power | 25 moedas | ×1,62 | +1 moeda base por clique em cada nível. |
| Auto Click | 80 moedas | ×1,75 | +2 moedas base por segundo em cada nível. |
| Coin Multiplier | 180 moedas | ×2,05 | +12% ao multiplicador de moedas por nível. |
| Pet Luck | 250 moedas | ×2,10 | Aumenta a sorte nos ovos; +8% por nível. |
| Hatch Speed | 300 moedas | ×2,05 | Reduz o intervalo do Auto Hatch; desbloqueia-o no nível 3. |
| Extra Pet Equip | 750 moedas | ×3,20 | Permite equipar mais um Pet por nível. |
| Critical Click | 500 moedas | ×2,15 | +5 pontos percentuais de hipótese de crítico por nível, até 50%; um crítico dá ×3 moedas. |

O Auto Click produz moedas continuamente. Os ganhos offline também dependem dele.

## Rebirth

O Rebirth troca as moedas atuais e os upgrades normais por Gems e poder permanente.

- **Custo:** `floor(5.000 × 2,15 ^ número atual de Rebirths)` moedas.
- **Gems recebidas:** `5 + 2 × número atual de Rebirths`.
- **Multiplicador permanente depois do Rebirth:** `1 + 0,5 × número de Rebirths`.
- **Reinicia:** moedas atuais e níveis de upgrades normais; o Auto Hatch também fica desligado.
- **Mantém:** Pets, Gems, mundos desbloqueados, conquistas e itens/artefactos.

Os títulos e marcos de Rebirth incluem Awakened, Veteran, Cosmic Reborn, Void Ascendant, Eternity Keeper e Infinity Walker.

## Pets e ovos

Os Pets são obtidos nos ovos e ficam no inventário até serem equipados. O limite inicial é de **3 Pets equipados**. O upgrade Extra Pet Equip aumenta esse limite. Os multiplicadores dos Pets equipados combinam-se multiplicativamente entre si.

### Raridades e probabilidades base

| Raridade | Probabilidade base |
|---|---:|
| Common | 50% |
| Uncommon | 25% |
| Rare | 15% |
| Epic | 7% |
| Legendary | 2,5% |
| Mythic | 0,5% |
| Secret | 1 em 100.000, como hipótese adicional por ovo |

Pet Luck altera a ponderação a favor das raridades superiores. Divine aparece em Pets especiais obtidos por códigos; não tem uma probabilidade base própria na tabela de ovos atual. Os Pets Secret são identificados como desconhecidos até serem descobertos.

Cada mundo tem um conjunto de Pets próprio. A imagem do Pet é representada por um ícone/emoji no jogo.

### Abrir ovos

- Abre **1, 3 ou 8 ovos** de cada vez.
- Os lotes de 3 e 8 ovos têm, respetivamente, **4% e 8% de desconto** no custo total.
- O **Gem Egg** custa 25 Gems por ovo e usa os Pets do mundo atual.
- O **Auto Hatch** desbloqueia no nível 3 de Hatch Speed. Compra e ativa-o na página Ovos; abre ovos do mundo atual enquanto houver moedas para os pagar.
- O intervalo do Auto Hatch diminui com Hatch Speed. A Ampulheta Astral reduz esse intervalo mais 20%.
- O **Bilhete de Ovo** abre gratuitamente um ovo do mundo atual.

## Mundos

Os mundos desbloqueiam-se pelo total de moedas ganhas ao longo da aventura, não pelo saldo atual. Cada um oferece um multiplicador e um ovo próprios.

| Mundo | Moedas ganhas para desbloquear | Multiplicador | Ovo | Preço do ovo |
|---|---:|---:|---|---:|
| Starter World | 0 | ×1 | Starter Egg | 100 moedas |
| Forest World | 1.200 | ×1,35 | Forest Egg | 900 moedas |
| Desert World | 9.000 | ×1,8 | Desert Egg | 6.500 moedas |
| Ice World | 65.000 | ×2,5 | Frost Egg | 42.000 moedas |
| Lava World | 500.000 | ×3,6 | Magma Egg | 340.000 moedas |
| Space World | 4.000.000 | ×5,2 | Cosmic Egg | 2.800.000 moedas |
| Galaxy World | 32.000.000 | ×7,8 | Nebula Egg | 22.000.000 moedas |
| Heaven World | 260.000.000 | ×12 | Celestial Egg | 180.000.000 moedas |
| Void World | 2.100.000.000 | ×19 | Void Egg | 1.450.000.000 moedas |
| Infinity World | 17.500.000.000 | ×32 | Infinity Egg | 12.000.000.000 moedas |

## Itens e artefactos

A página **Itens** tem mercado, mochila e uma vitrine para os artefactos equipados. Começa com **2 espaços de relíquia**. Cada melhoria Espaço de Relíquia custa 40 Gems, acrescenta um espaço e pode ser comprada até duas vezes.

| Item | Preço | Efeito |
|---|---:|---|
| Amuleto Lunar | 2.500 moedas | +15% a todos os ganhos de moedas. |
| Prisma de Foco | 7.500 moedas | +35% aos ganhos por clique. |
| Núcleo Automático | 18.000 moedas | +30% aos ganhos de Auto Click. |
| Orbe da Fortuna | 20 Gems | +30% Pet Luck. |
| Ampulheta Astral | 35 Gems | Auto Hatch 20% mais rápido. |
| Poção de Riqueza | 3.000 moedas | Duplica os ganhos de moedas durante 2 minutos. |
| Elixir da Sorte | 4.500 moedas | +80% Pet Luck durante 3 minutos. |
| Bilhete de Ovo | 1.800 moedas | Abre gratuitamente um ovo do mundo atual. |
| Espaço de Relíquia | 40 Gems | +1 espaço de artefacto; máximo de 2 compras. |

Os artefactos são únicos e permanentes depois de comprados; podes equipá-los e desequipá-los na mochila. Os consumíveis são gastos ao serem usados. Os bónus dos artefactos e os efeitos temporários são apresentados na vitrine.

## Conquistas e atividades diárias

### Conquistas

Há 10 conquistas. As recompensas são atribuídas automaticamente quando a condição é cumprida.

| Conquista | Condição | Recompensa |
|---|---|---:|
| First Click | Clicar no cristal pela primeira vez. | 100 moedas |
| 1,000 Coins | Ganhar 1.000 moedas no total. | 3 Gems |
| First Rebirth | Fazer o primeiro Rebirth. | 5 Gems |
| First Legendary Pet | Descobrir um Pet Legendary ou superior. | 10 Gems |
| 100 Eggs Opened | Abrir 100 ovos. | 15 Gems |
| 10 Rebirths | Fazer 10 Rebirths. | 50 Gems |
| Unlock All Worlds | Desbloquear os 10 mundos. | 30 Gems |
| Click Master | Clicar no cristal 1.000 vezes. | 25.000 moedas |
| Pet Collector | Colecionar 10 Pets. | 8 Gems |
| Beyond Rare | Descobrir um Pet Mythic ou superior. | 20 Gems |

### Recompensa de login

Pode ser recolhida uma vez por dia, segundo a data local do dispositivo. A sequência diária percorre estas recompensas e recomeça após um dia sem recolha:

1. 100 moedas
2. 5 Gems
3. 500 moedas
4. 10 Gems
5. 1.500 moedas
6. 15 Gems
7. 25 Gems

Esta é uma recompensa local; não requer conta.

### Missão diária

Todos os dias é escolhida uma missão:

- clicar 25 vezes (mais 5 por cada Rebirth);
- abrir 5 ovos; ou
- ganhar 1.000 moedas (o objetivo duplica a cada Rebirth).

Concluir a missão dá **5 Gems**. O progresso reinicia à meia-noite local.

## Códigos promocionais

Na página **Códigos**, introduz um código conhecido para receber a recompensa. Cada código pode ser resgatado uma única vez por progresso guardado. A lista está no ficheiro separado [`codes.txt`](./codes.txt); os nomes não são mostrados no menu do jogo.

## Gravação, cópias de segurança e ganhos offline

- O jogo guarda automaticamente no armazenamento local do navegador, aproximadamente a cada 10 segundos e ao sair da página.
- O botão **Guardar** grava imediatamente.
- **Exportar** descarrega uma cópia JSON do progresso.
- **Importar** restaura uma cópia JSON válida.
- **Reiniciar** apaga o progresso local após confirmação; esta ação é irreversível se não tiveres uma cópia de segurança.
- Se tiveres Auto Click, podes receber ganhos offline por até **8 horas**. A sessão tem de ter estado fechada mais de 30 segundos para esse cálculo ser aplicado.

Os dados ficam neste navegador e dispositivo. Para transferi-los, exporta a gravação e importa-a no outro dispositivo.

## O que não está incluído

O jogo não tem servidor, contas, sincronização entre dispositivos, ranking global, estatísticas globais ou trocas entre jogadores. As recompensas de login, o progresso e os dados são locais; não representam uma simulação de funcionalidades online.

## Estrutura do projeto

- [`index.html`](./index.html): jogo completo, com estrutura HTML, estilos CSS e lógica JavaScript.
- [`codes.txt`](./codes.txt): lista separada dos códigos promocionais e respetivas recompensas.
- `README.md`: documentação do jogo.

Não são necessárias bibliotecas externas nem ferramentas de build.
