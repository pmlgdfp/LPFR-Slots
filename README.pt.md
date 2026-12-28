# LPFR Slots

Slots de descolagem (CTOT) para Faro.

[English](README.md) · **Português** · [Descarregar](https://github.com/pmlgdfp/LPFR-Slots/releases/latest) · [Manual em PDF](manual/LPFR-Slots-Manual-PT.pdf)

![Downloads](https://img.shields.io/github/downloads/pmlgdfp/LPFR-Slots/total?label=downloads)

![LPFR Slots](images/lpfr-slots.png)

## Instalar e usar, em resumo

1. Descarrega [`LPFR-Slots-Quick.exe`](https://github.com/pmlgdfp/LPFR-Slots/releases/latest/download/LPFR-Slots-Quick.exe), fecha o EuroScope e dá-lhe dois cliques. Ele instala tudo sozinho.
2. Abre o EuroScope: já está ligado.
3. A janela aparece no radar. Escreve `.LFRSLOTS` e carrega em <kbd>Enter</kbd> para a fechar ou voltar a abrir.

Também há o instalador normal, o `.zip` e os ficheiros soltos: está tudo em [Instalar](#instalar).

## Introdução

### O que é

O **LPFR Slots** calcula a hora de descolagem (CTOT) das partidas de Faro quando há mais movimentos do que a pista aguenta, e mostra a ocupação das próximas duas horas.

### Para que serve

- Dar slots sem fazer contas.
- Ver a que horas a pista vai estar cheia.
- Dizer ao piloto quando pode pedir o push.

### O que é preciso

- O EuroScope 3.2 (Windows) com o pacote da tua vACC a funcionar.

## Instalar

### O que há para descarregar

Está tudo na página do projeto, nos [Releases](https://github.com/pmlgdfp/LPFR-Slots/releases/latest). Escolhe **um** destes ficheiros:

| Ficheiro | Para que serve |
|---|---|
| [`LPFR-Slots-Quick.exe`](https://github.com/pmlgdfp/LPFR-Slots/releases/latest/download/LPFR-Slots-Quick.exe) | Rápido. Dois cliques e fica pronto: encontra o EuroScope, instala e liga. Com mais dois cliques, tira. |
| [`LPFR-Slots-Setup.exe`](https://github.com/pmlgdfp/LPFR-Slots/releases/latest/download/LPFR-Slots-Setup.exe) | Normal. Instalador em que escolhes a pasta. |
| [`LPFR-Slots.zip`](https://github.com/pmlgdfp/LPFR-Slots/releases/latest/download/LPFR-Slots.zip) | O plugin, este manual e as licenças, para copiar à mão. |
| [`LPFR-Slots.dll`](https://github.com/pmlgdfp/LPFR-Slots/releases/latest/download/LPFR-Slots.dll) | Só o plugin. |

### Rápido

1. Fecha o EuroScope.
2. Dá dois cliques em **LPFR-Slots-Quick.exe** e aceita o pedido de permissão do Windows. Se o Windows disser «O Windows protegeu o PC», clica em **Mais informações** e depois em **Executar mesmo assim**: o programa não tem uma assinatura paga.
3. Quando disser **Feito**, abre o EuroScope: o **LPFR Slots** já está ligado em todos os perfis do pacote da tua vACC.

> [!TIP]
> Para tirar, abre outra vez o **LPFR-Slots-Quick.exe** e responde **Sim**. Se a vACC mandar um pacote novo e a ferramenta deixar de aparecer, abre-o também: volta a ligá-la.

### Normal, com o instalador

1. Fecha o EuroScope.
2. Abre **LPFR-Slots-Setup.exe**.
3. Escolhe a pasta **Plugins** do pacote da tua vACC, dentro da pasta do EuroScope (por exemplo, `EuroScope\LPPC\Plugins`).
4. Carrega em **Install** e espera pelo fim. Depois liga o plugin no EuroScope, como está mais abaixo.

### À mão

1. Fecha o EuroScope.
2. Copia **LPFR-Slots.dll** para a pasta **Plugins** do pacote da tua vACC. Não mudes o nome do ficheiro: é o nome que diz ao plugin que parte tem de ligar.

### Ligar o plugin no EuroScope

Só no modo normal e à mão. O rápido já faz isto.

1. Abre o EuroScope e carrega em **OTHER SET** e depois em **Plug-ins...**
2. Carrega em **Load** e escolhe **LPFR-Slots.dll**.
3. Clica em **LPFR Slots** na lista de cima. Em baixo, passa os ecrãs onde o queres ver (por exemplo, **Standard ES radar screen**) da lista **Forbidden to draw on types** para a lista **Allowed to draw on types**, com o botão **<<**.
4. Carrega em **Close**. Ao fechar o EuroScope, aceita guardar o perfil.

> [!TIP]
> Podes ter várias partes ligadas ao mesmo tempo: juntam-se sozinhas e não se atrapalham. Se quiseres todas de uma vez, usa o projeto **Radar-Tools**, que traz tudo num só ficheiro.

### Atualizar e tirar

**Atualizar:** abre o **LPFR-Slots-Quick.exe** da versão nova, ou fecha o EuroScope e instala por cima. As posições das janelas ficam guardadas.

**Tirar:** abre o **LPFR-Slots-Quick.exe** outra vez e responde **Sim**. À mão: em **OTHER SET** > **Plug-ins...**, escolhe **LPFR Slots**, carrega em **Unload** e apaga o ficheiro. O EuroScope volta a ficar como estava.

## A janela

### A janela Slots

![A janela Slots](images/lpfr-slots-numbered.png)

| N.º | O que é |
|---|---|
| **1** | Movimentos por hora que valem agora: total e só de chegadas. |
| **2** | **TWY B**: aberta ou fechada. Clica para mudar. **AUTO** segue o NOTAM. |
| **3** | Ocupação de cada meia hora: movimentos que há / máximo. A amarelo está cheia. |
| **4** | **TTOT**: hora a que o voo queria descolar. |
| **5** | **CTOT**: o slot. Só aparece a quem tem de esperar. |
| **6** | **PUSH**: entre que horas pode pedir o push. |

### As regras

| O que se vê | Significado |
|---|---|
| Taxiway B aberta | 30 movimentos por hora, dos quais 20 podem ser chegadas. |
| Taxiway B fechada | 15 movimentos por hora, dos quais 10 podem ser chegadas. |
| Quem fica primeiro | As chegadas que já estão no ar. As partidas ficam com os minutos que sobram, por ordem da hora prevista. |
| Quem recebe CTOT | A partida que tiver de esperar 5 minutos ou mais. |
| Janela do CTOT | De 5 minutos antes a 10 minutos depois. O CTOT fica igual enquanto o voo o conseguir cumprir. |

## Passo a passo

### Abrir e fechar

1. Escreve `.LFRSLOTS` e carrega em <kbd>Enter</kbd>. A janela aparece.
2. Arrasta a barra de título para o sítio onde a queres.
3. Da próxima vez abre no mesmo sítio, aberta ou fechada como a deixaste.

### Dar o slot ao piloto

1. Procura o voo na lista de baixo. Se tiver **CTOT**, diz-lhe a hora.
2. Autoriza o push entre as horas da coluna **PUSH**.
3. Cinco minutos antes de a janela fechar, aparece um aviso nas mensagens.

### Mudar a capacidade

1. Clica em **TWY B** para passar de automático a aberta ou fechada.
2. Para outros números, escreve por exemplo `.LFRCAP 24 16`.
3. Os outros controladores de Faro com o plugin ficam com os mesmos números. `.LFRSYNC` desliga a partilha.

> [!NOTE]
> Com o projeto **Departure-List** também ligado, o CTOT aparece na coluna **CTOT** da lista de partidas. Slots por causa de outros aeroportos vêm da rede e não daqui.

## Comandos

| Comando | O que faz |
|---|---|
| `.LFRSLOTS` | Abre ou fecha a janela. |
| `.LFRCAP 30 20` | Movimentos por hora: total e chegadas. `.LFRCAP 0` desliga os slots. |
| `.LFRBCLSD` | Taxiway B fechada. |
| `.LFRBOPEN` | Taxiway B aberta. |
| `.LFRBAUTO` | Taxiway B automática, pelo NOTAM. |

## Se algo correr mal

| Problema | O que fazer |
|---|---|
| Não aparece nada no radar. | Em **OTHER SET** > **Plug-ins...** confirma que o ecrã que estás a usar está na lista **Allowed to draw on types**. |
| O EuroScope diz que não consegue carregar o plugin. | Botão direito no ficheiro `.dll` > **Propriedades** > visto em **Desbloquear** > **OK**. O Windows bloqueia ficheiros que vêm da internet. |

Se nada disto resolver, abre um **Issue** na página do projeto (https://github.com/pmlgdfp/LPFR-Slots/issues) e diz a versão do EuroScope, o que fizeste e o que apareceu. Uma imagem do ecrã ajuda muito.

## Código

O código está em [`src`](src). Todas as ferramentas saem do mesmo código: o nome da DLL diz que parte se liga (a tabela está em `core/parts.h`).

Para compilar: Python 3 com `pip install ziglang`, o ficheiro `EuroScopePlugIn.h` (ficheiros de desenvolvimento de plugins do EuroScope) na pasta `src/inc`, e depois

```
bash src/build.sh LPFR-Slots
```

Os instaladores estão em [`installer`](installer) (NSIS). O [`plugon.cpp`](installer/plugon.cpp) é o que liga os plugins nos perfis do EuroScope.

## Licença

GPL-3.0: [LICENSE](LICENSE). O trabalho de outras pessoas está em [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). Só para simulação de voo.
