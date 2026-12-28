# LPFR Slots

Slots de descolagem (CTOT) para Faro.

[English](README.md) · **Português** · [Descarregar](download) · [Manual em PDF](manual/LPFR-Slots-Manual-PT.pdf)

![LPFR Slots](images/lpfr-slots.png)

## Instalar e usar, em resumo

1. Descarrega [`LPFR-Slots-Setup.exe`](download/LPFR-Slots-Setup.exe?raw=true), fecha o EuroScope e abre o instalador. Escolhe a pasta **Plugins** do pacote da tua vACC.
2. Abre o EuroScope: **OTHER SET** > **Plug-ins...** > **Load** > **LPFR-Slots.dll**. Na mesma janela, passa os teus ecrãs para a lista **Allowed to draw on types**.
3. A janela aparece no radar. Escreve `.LFRSLOTS` e carrega em <kbd>Enter</kbd> para a fechar ou voltar a abrir.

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

Está tudo na página do projeto, na pasta [`download`](download). Escolhe **um** destes ficheiros:

| Ficheiro | Para que serve |
|---|---|
| [`LPFR-Slots-Setup.exe`](download/LPFR-Slots-Setup.exe?raw=true) | Instalador. É a maneira mais fácil. |
| [`LPFR-Slots.zip`](download/LPFR-Slots.zip?raw=true) | O plugin, este manual e as licenças, para copiar à mão. |
| [`LPFR-Slots.dll`](download/LPFR-Slots.dll?raw=true) | Só o plugin. |

### Com o instalador

1. Fecha o EuroScope.
2. Abre **LPFR-Slots-Setup.exe**. Se o Windows disser «O Windows protegeu o PC», clica em **Mais informações** e depois em **Executar mesmo assim**: o programa não tem uma assinatura paga.
3. Escolhe a pasta **Plugins** do pacote da tua vACC, dentro da pasta do EuroScope (por exemplo, `EuroScope\LPPC\Plugins`).
4. Carrega em **Install** e espera pelo fim.

### À mão

1. Fecha o EuroScope.
2. Copia **LPFR-Slots.dll** para a pasta **Plugins** do pacote da tua vACC. Não mudes o nome do ficheiro: é o nome que diz ao plugin que parte tem de ligar.

### Ligar o plugin no EuroScope

1. Abre o EuroScope e carrega em **OTHER SET** e depois em **Plug-ins...**
2. Carrega em **Load** e escolhe **LPFR-Slots.dll**.
3. Clica em **LPFR Slots** na lista de cima. Em baixo, passa os ecrãs onde o queres ver (por exemplo, **Standard ES radar screen**) da lista **Forbidden to draw on types** para a lista **Allowed to draw on types**, com o botão **<<**.
4. Carrega em **Close**. Ao fechar o EuroScope, aceita guardar o perfil.

> [!TIP]
> Podes ter várias partes ligadas ao mesmo tempo: juntam-se sozinhas e não se atrapalham. Se quiseres todas de uma vez, usa o projeto **Radar-Tools**, que traz tudo num só ficheiro.

### Atualizar e tirar

**Atualizar:** fecha o EuroScope e instala por cima, ou troca o **LPFR-Slots.dll** pelo novo. As posições das janelas ficam guardadas.

**Tirar:** em **OTHER SET** > **Plug-ins...**, escolhe **LPFR Slots**, carrega em **Unload** e apaga o ficheiro. O EuroScope volta a ficar como estava: nenhum ficheiro dele é mudado.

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

O código está em [`src`](src). Todas as ferramentas saem do mesmo código: o nome da DLL diz que parte se liga (a tabela está em `mod199.h`).

Para compilar: Python 3 com `pip install ziglang`, o ficheiro `EuroScopePlugIn.h` (ficheiros de desenvolvimento de plugins do EuroScope) na pasta `src/inc`, e depois

```
bash src/build.sh LPFR-Slots
```

## Licença

GPL-3.0: [LICENSE](LICENSE). O trabalho de outras pessoas está em [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). Só para simulação de voo.
