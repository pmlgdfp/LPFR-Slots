# LPFR Slots

Take-off slots (CTOT) for Faro.

**English** · [Português](README.pt.md) · [Download](download) · [Manual in PDF](manual/LPFR-Slots-Manual-EN.pdf)

![LPFR Slots](images/lpfr-slots.png)

## Install and use, in short

1. Download [`LPFR-Slots-Setup.exe`](download/LPFR-Slots-Setup.exe?raw=true), close EuroScope and open the installer. Choose the **Plugins** folder of the package of your vACC.
2. Open EuroScope: **OTHER SET** > **Plug-ins...** > **Load** > **LPFR-Slots.dll**. In the same window, move your displays to the list **Allowed to draw on types**.
3. The window appears on the radar. Type `.LFRSLOTS` and press <kbd>Enter</kbd> to close it or open it again.

## Introduction

### What it is

**LPFR Slots** calculates the take-off time (CTOT) of the departures of Faro when there are more movements than the runway can take, and shows the use of the next two hours.

### What it is for

- Give slots without doing the maths.
- See at what time the runway will be full.
- Tell the pilot when to ask for push.

### What you need

- EuroScope 3.2 (Windows) with the package of your vACC working.

## Installation

### What there is to download

Everything is on the project page, in the folder [`download`](download). Choose **one** of these files:

| File | What it is for |
|---|---|
| [`LPFR-Slots-Setup.exe`](download/LPFR-Slots-Setup.exe?raw=true) | Installer. This is the easiest way. |
| [`LPFR-Slots.zip`](download/LPFR-Slots.zip?raw=true) | The plug-in, this manual and the licences, to copy by hand. |
| [`LPFR-Slots.dll`](download/LPFR-Slots.dll?raw=true) | Only the plug-in. |

### With the installer

1. Close EuroScope.
2. Open **LPFR-Slots-Setup.exe**. If Windows says “Windows protected your PC”, click **More info** and then **Run anyway**: the program does not have a paid signature.
3. Choose the **Plugins** folder of the package of your vACC, inside the EuroScope folder (for example, `EuroScope\LPPC\Plugins`).
4. Press **Install** and wait until it ends.

### By hand

1. Close EuroScope.
2. Copy **LPFR-Slots.dll** to the **Plugins** folder of the package of your vACC. Do not rename the file: the name tells the plug-in which part to switch on.

### Loading the plug-in in EuroScope

1. Open EuroScope and press **OTHER SET**, then **Plug-ins...**
2. Press **Load** and choose **LPFR-Slots.dll**.
3. Click **LPFR Slots** in the list at the top. Below it, move the displays where you want to see it (for example, **Standard ES radar screen**) from the list **Forbidden to draw on types** to the list **Allowed to draw on types**, with the **<<** button.
4. Press **Close**. When you close EuroScope, accept saving the profile.

> [!TIP]
> You can have several parts loaded at the same time: they join by themselves and do not disturb each other. If you want all of them at once, use the project **Radar-Tools**, which has everything in one file.

### Updating and removing

**To update:** close EuroScope and install over it, or replace **LPFR-Slots.dll** with the new one. The positions of the windows are kept.

**To remove:** in **OTHER SET** > **Plug-ins...**, select **LPFR Slots**, press **Unload** and delete the file. EuroScope goes back to what it was: none of its files are changed.

## The window

### The Slots window

![The Slots window](images/lpfr-slots-numbered.png)

| No. | What it is |
|---|---|
| **1** | Movements per hour in force now: total and arrivals only. |
| **2** | **TWY B**: open or closed. Click to change it. **AUTO** follows the NOTAM. |
| **3** | Use of each half hour: movements / maximum. Yellow means full. |
| **4** | **TTOT**: time at which the flight wanted to take off. |
| **5** | **CTOT**: the slot. Only the flights that have to wait get one. |
| **6** | **PUSH**: between what times it may ask for push. |

### The rules

| What you see | Meaning |
|---|---|
| Taxiway B open | 30 movements per hour, of which 20 may be arrivals. |
| Taxiway B closed | 15 movements per hour, of which 10 may be arrivals. |
| Who goes first | The arrivals that are already in the air. The departures get the minutes that are left, in order of their expected time. |
| Who gets a CTOT | A departure that has to wait 5 minutes or more. |
| CTOT window | From 5 minutes before to 10 minutes after. The CTOT stays the same while the flight can still make it. |

## Step by step

### Opening and closing

1. Type `.LFRSLOTS` and press <kbd>Enter</kbd>. The window appears.
2. Drag the title bar to where you want it.
3. Next time it opens in the same place, open or closed as you left it.

### Giving the slot to the pilot

1. Find the flight in the lower list. If it has a **CTOT**, tell the pilot the time.
2. Approve the push between the times in the **PUSH** column.
3. Five minutes before the window closes, a warning appears in the messages.

### Changing the capacity

1. Click **TWY B** to change from automatic to open or closed.
2. For other numbers, type for example `.LFRCAP 24 16`.

> [!NOTE]
> With the project **Departure-List** also loaded, the CTOT appears in the **CTOT** column of the departure list. Slots caused by other airports come from the network, not from here.

## Commands

| Command | What it does |
|---|---|
| `.LFRSLOTS` | Opens or closes the window. |
| `.LFRCAP 30 20` | Movements per hour: total and arrivals. `.LFRCAP 0` switches the slots off. |
| `.LFRBCLSD` | Taxiway B closed. |
| `.LFRBOPEN` | Taxiway B open. |
| `.LFRBAUTO` | Taxiway B automatic, from the NOTAM. |

## If something goes wrong

| Problem | What to do |
|---|---|
| Nothing appears on the radar. | In **OTHER SET** > **Plug-ins...** check that the display you are using is in the list **Allowed to draw on types**. |
| EuroScope says that it cannot load the plug-in. | Right-click the `.dll` file > **Properties** > tick **Unblock** > **OK**. Windows blocks files that come from the internet. |

If none of this helps, open an **Issue** on the project page (https://github.com/pmlgdfp/LPFR-Slots/issues) with the EuroScope version, what you did and what appeared. A picture of the screen helps a lot.

## Source code

The code is in [`src`](src). All the tools come from the same code: the name of the DLL tells which part is switched on (the table is in `mod199.h`).

To build it: Python 3 with `pip install ziglang`, the file `EuroScopePlugIn.h` (EuroScope plug-in development files) in the folder `src/inc`, and then

```
bash src/build.sh LPFR-Slots
```

## Licence

GPL-3.0: [LICENSE](LICENSE). The work of other people is in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). For flight simulation only.
