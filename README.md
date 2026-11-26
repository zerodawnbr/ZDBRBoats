# 🚤 Sistema Avançado de Manipulação de Botes

![DayZ](https://img.shields.io/badge/DayZ-Standalone-brightgreen?style=flat-square)
![Version](https://img.shields.io/badge/Version-1.0-blue?style=flat-square)
![Dependency](https://img.shields.io/badge/Dependency-Community%20Framework%20(CF)-orange?style=flat-square)
![Author](https://img.shields.io/badge/ZeroDawnBR-CoreTools-red?style=flat-square)

O **ZDBRBoats** é um mod desenvolvido para servidores de DayZ que resolve o problema clássico de botes encalhados em terra firme ou spawnados longe da margem, permitindo que jogadores carreguem embarcações nas mãos e as posicionem com precisão através de um **sistema de holograma**, além de oferecer controle granular de performance, combustível, imunidade e proteção contra decay por modelo de bote.

<img src="https://github.com/zerodawnbr/ZDBRBoats/blob/main/imgs/ZDBRBoats.png">
---

## 📋 Índice

- [✨ Funcionalidades Principais](#-funcionalidades-principais)
- [📦 Dependências e Instalação](#-dependências-e-instalação)
- [⚙️ Arquivo de Configuração (`Config.json`)](#️-arquivo-de-configuração-configjson)
  - [Parâmetros Globais](#parâmetros-globais)
  - [Parâmetros por Classe (`m_classNameBots`)](#parâmetros-por-classe-m_classnamebots)
  - [Exemplo Completo de `Config.json`](#exemplo-completo-de-configjson)
- [🎮 Como Funciona In-Game](#-como-funciona-in-game)
- [🛡️ Segurança e Anti-Exploit](#️-segurança-e-anti-exploit)
- [🔧 Solução de Problemas](#-solução-de-problemas)

---

## ✨ Funcionalidades Principais

* **Carregar Bote nas Mãos (`Pegar com as mãos`):** Permite recolher botes vazios e desligados diretamente para as mãos do jogador, mantendo a cor/textura original da embarcação (`Black`, `Blue`, `Camo`, `Orange`).
* **Posicionamento via Holograma:** Exibe uma prévia 3D do bote à frente do jogador antes de soltá-lo, ajustando-se automaticamente ao nível do mar (`SurfaceGetSeaLevel`) ou do terreno.
* **Checagem Real de Colisão:** Impede que jogadores posicionem botes dentro de paredes, bases, rochas ou outros veículos (o holograma fica vermelho e bloqueia a ação).
* **Ajuste Individual por Classe:** Configure capacidade do tanque, taxa de consumo de combustível e multiplicador de velocidade separadamente para cada variante de bote.
* **Modo Indestrutível (`GodMode`) e Botes Sucata (`Damager`):** Defina modelos específicos como imunes a qualquer dano ou configure variantes para nascerem destruídas como decoração/sucata.
* **Proteção em Territory Flag:** Desativa o desgaste (*decay*) nativo do motor enquanto o bote estiver estacionado dentro do raio de uma bandeira de território.
* **Auto-Deploy de Emergência:** Converte o item carregado de volta no bote real caso o jogador drope (`G`), morra ou desconecte do servidor com o bote nas mãos.

---

## 📦 Dependências e Instalação

### Pré-requisitos
* **Community Framework (`@CF`)** — Obrigatório para a sincronização automática das configurações entre servidor e cliente via RPC.

### Passo a Passo
1. Adicione a pasta `@ZDBRBoats` no diretório raiz do seu servidor de DayZ.
2. Copie o arquivo `.bikey` da pasta `Keys` do mod para a pasta `keys` do servidor.
3. Adicione o mod na linha de inicialização do servidor (sempre após o `@CF`):
   ```text
   -mod=@CF;@ZDBRBoats
   ```
4. Inicie o servidor uma vez para que a estrutura de pastas e o arquivo de configuração padrão sejam gerados automaticamente em:
   ```text
   $profile:ZeroDawnBRCoreTools\Boats\Config.json
   ```

---

## ⚙️ Arquivo de Configuração (`Config.json`)

Toda a configuração do mod é centralizada no arquivo `Config.json`, localizado dentro da pasta de profiles do servidor (`ZeroDawnBRCoreTools\Boats\`). As alterações feitas no arquivo são aplicadas ao reiniciar o servidor e sincronizadas automaticamente com todos os jogadores conectados.

### Parâmetros Globais

| Parâmetro | Tipo | Padrão | Descrição |
| :--- | :---: | :---: | :--- |
| `m_version` | `int` | `1` | Versão da estrutura do arquivo de configuração. |
| `m_description` | `string` | `"Sistema de..."` | Campo informativo de descrição do arquivo. |
| `m_enable` | `int` | `1` | Habilita (`1`) ou desabilita (`0`) todas as funcionalidades do mod. |
| `m_distance` | `float` | `3.0` | Distância em metros à frente do jogador onde o holograma posicionará o bote. **Trava de segurança:** valores abaixo de `1.5` são ajustados internamente para `1.5` metros. |
| `m_classNameBots` | `array` | `[...]` | Lista de objetos contendo as regras individuais de cada classe de bote suportada. |

---

### Parâmetros por Classe (`m_classNameBots`)

Cada entrada dentro de `m_classNameBots` representa uma classe específica de bote (`BoatScript`). Classes que não estiverem listadas neste array não exibirão a opção de serem carregadas nas mãos.

| Parâmetro | Tipo | Padrão | Descrição |
| :--- | :---: | :---: | :--- |
| `m_ClassName` | `string` | `"Boat_01_Black"` | Nome exato da classe (`classname`) do bote (não diferencia maiúsculas de minúsculas). |
| `m_fuelCapacity` | `float` | `40.0` | Capacidade máxima do tanque de combustível em litros (padrão vanilla: `25.0`). |
| `m_fuelConsumptionRate` | `float` | `0.4` | Multiplicador de consumo de combustível:<br>• `1.0` = Consumo original do jogo (100%)<br>• `0.4` = Consome 40% do normal (60% mais econômico)<br>• `1.5` = Consome 50% a mais<br>• `0.0` = Combustível infinito |
| `m_speedCoef` | `float` | `1.0` | Multiplicador de velocidade e empuxo na água:<br>• `1.0` = Velocidade original (~55 km/h)<br>• `1.5` = +50% de velocidade (~85 km/h)<br>• `1.8` = +80% de velocidade (~100 km/h)<br>*(Recomendado manter até `2.2` para evitar capotamentos em ondas).* |
| `m_damager` | `int` | `0` | Define o estado de inutilização da classe:<br>• `0` = Funcionamento normal<br>• `1` = Bote nasce totalmente destruído (*Ruined*), impede ligar o motor e bloqueia a ação de pegar nas mãos. |
| `m_godMode` | `int` | `0` | Imunidade total a danos:<br>• `0` = Recebe dano normalmente<br>• `1` = Imune a tiros, explosões, colisões em pedras/docas e desgaste por tempo (*decay*). |
| `m_checkCollision` | `int` | `1` | Validação de obstáculos no holograma:<br>• `1` = Verifica colisão com paredes, bases, rochas e veículos (holograma fica vermelho e bloqueia o deploy)<br>• `0` = Ignora colisões ao posicionar. |
| `m_disableDecayInTerritory` | `int` | `1` | Proteção de base:<br>• `1` = Bloqueia o desgaste (*decay*) nativo do motor quando o bote estiver dentro do raio de uma *Territory Flag*<br>• `0` = Mantém o decay padrão do DayZ. |
| `m_autoDeployOnDrop` | `int` | `1` | Proteção contra perda do veículo:<br>• `1` = Converte o item de volta no bote real automaticamente caso o jogador drope (`G`), morra ou desconecte com ele nas mãos<br>• `0` = Permanece como item no chão. |

---

### Exemplo Completo de `Config.json`

```json
{
    "m_version": 1,
    "m_description": "Sistema de manipulação de botes no DayZ",
    "m_enable": 1,
    "m_distance": 3.0,
    "m_classNameBots": [
        {
            "m_ClassName": "Boat_01_Black",
            "m_fuelCapacity": 40.0,
            "m_fuelConsumptionRate": 0.4,
            "m_speedCoef": 1.0,
            "m_damager": 0,
            "m_godMode": 0,
            "m_checkCollision": 1,
            "m_disableDecayInTerritory": 1,
            "m_autoDeployOnDrop": 1
        },
        {
            "m_ClassName": "Boat_01_Blue",
            "m_fuelCapacity": 60.0,
            "m_fuelConsumptionRate": 0.8,
            "m_speedCoef": 1.0,
            "m_damager": 0,
            "m_godMode": 0,
            "m_checkCollision": 1,
            "m_disableDecayInTerritory": 1,
            "m_autoDeployOnDrop": 1
        },
        {
            "m_ClassName": "Boat_01_Camo",
            "m_fuelCapacity": 100.0,
            "m_fuelConsumptionRate": 0.4,
            "m_speedCoef": 1.8,
            "m_damager": 0,
            "m_godMode": 1,
            "m_checkCollision": 1,
            "m_disableDecayInTerritory": 1,
            "m_autoDeployOnDrop": 1
        },
        {
            "m_ClassName": "Boat_01_Orange",
            "m_fuelCapacity": 40.0,
            "m_fuelConsumptionRate": 0.4,
            "m_speedCoef": 1.0,
            "m_damager": 1,
            "m_godMode": 0,
            "m_checkCollision": 1,
            "m_disableDecayInTerritory": 1,
            "m_autoDeployOnDrop": 1
        }
    ]
}
```

---

## 🎮 Como Funciona In-Game

1. **Recolher o Bote:**
   * Aproxime-se do bote com as mãos vazias.
   * Certifique-se de que o motor esteja **desligado**, o bote não esteja destruído (*Ruined*) e **não haja jogadores sentados** nele.
   * Mire no bote e segure a tecla de interação (**`F` — Pegar com as mãos**) por 2 segundos.
2. **Posicionar com Holograma:**
   * Com o bote nas mãos, clique com o **Botão Esquerdo do Mouse** para ativar a projeção do holograma.
   * Gire o bote na direção desejada usando a **roda do mouse (Scroll)** ou a tecla de rotação configurada.
   * Quando o holograma estiver branco (sem colisão), segure o **Botão Esquerdo do Mouse** para colocar o bote na água ou na margem.

---

## 🛡️ Segurança e Anti-Exploit

* **Persistência Total de Estado:** Ao recolher um bote, o servidor salva e restaura fielmente:
  * Nível exato de combustível no tanque;
  * Presença e integridade da vela de ignição (`SparkPlug`);
  * Integridade individual de todas as **6 zonas de dano** (`GlobalHealth`, `Engine`, `Chassis`, `LeftFloat`, `RightFloat` e `FrontFloat`), impedindo que jogadores usem o sistema para auto-reparar botes danificados.
* **Física Determinística:** O incremento de velocidade (`m_speedCoef`) utiliza `ApplyCentralImpulse` dentro da simulação determinística do veículo, evitando *rubberbanding* ou dessincronização entre cliente e servidor.
* **Trava Anti-Duplicação:** O processo de conversão entre item em mãos e entidade de veículo possui validação de estado no servidor para evitar duplicação em casos de queda de conexão simultânea.

---

## 🔧 Solução de Problemas

* **A opção "Pegar com as mãos" não aparece:**
  * Verifique se o mod **Community Framework (`@CF`)** está carregado antes do `@ZDBRBoats`.
  * Confirme se `m_enable` está definido como `1` no `Config.json`.
  * Verifique se a classe do bote está cadastrada em `m_classNameBots` com `m_damager` igual a `0`.
  * Valide a sintaxe do seu `Config.json` (o parser JSON do DayZ rejeita vírgulas sobrando após o último elemento de uma lista). Caso haja erro de sintaxe, o mod registrará um aviso no `script.log` e recriará o arquivo padrão.
* **O holograma fica vermelho na água ou na praia:**
  * Verifique se há pedras submersas, docas, cercas ou veículos na área da projeção. Arbustos, árvores e itens pequenos no chão são ignorados automaticamente pela checagem de colisão.
