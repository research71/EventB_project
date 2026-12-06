# Verifying Safety Requirements for Critical Cases in Air Traffic Control

![Overview of the approach](docs/overview.png)

This repository accompanies the paper *Verifying Safety Requirements for Critical Cases in Air Traffic Control*. It contains a generic Event-B model of landing and take-off operations whose arrivals are sequenced by Point Merge, its proofs in Rodin, and two airport instances: Dublin and Oslo.

The paper identifies six critical cases (CS1 to CS6), in which aircraft share a resource (a TMA entry point, the merge point or the runway), and associates with each a requirement (R1 to R6) drawn from the standards. These requirements are formalized and proved with Rodin for any number of aircraft. The model is generic: an airport is described only by an instance context, and the machines and the generic contexts are not modified.

## Repository structure

```
Verif/       Rodin project: contexts, machines, proofs and proof trees
scenarios/   ProB animation of the Dublin instance (captures, videos)
TheoryPath/  Rodin project TheoryLanding: mathematical theories (Seq, Time) used by the model
docs/        Figures used in this README
```

## Model

The development has five refinement levels. Each machine refines the previous one and sees a context; the contexts extend each other.

| Level | Context | Machine | Content | Requirements |
|---|---|---|---|---|
| 0 | `C0` | `M0` | Runway and aircraft statuses | R4 |
| 1 | `C0` | `M1` | Landing and take-off clearances | R4 |
| 2 | `C1` | `M2` | Separations and Point Merge sequencing | R1, R2 |
| 3 | `C2` | `M3` | Runway allocation from the TMA entry | |
| 4 | `C3` | `M4` | Mixed mode | R3, R5, R6 |

| Case | Requirement | Where it is formalized |
|---|---|---|
| CS1 | R1: separation at the same TMA entry point | `inv7` of M2, `act6`–`act8` of `Entry_in_TMA` |
| CS2 | R2: separation at the merge point | `grd7`, `grd12`, `grd13` of `Direct_To`, `grd7` of `Move_On_Leg`, `inv19` of M2 |
| CS3 | R3: separation between two landings | `grd9` of `Touchdown`, `inv16` of M4 |
| CS4 | R4: runway status and lights | `inv5`, `inv6` of M0 and M1 |
| CS5 | R5: separation between a landing and a take-off | `grd7` of `Touchdown`, `grd6` of `Start_takingoff`, `inv17`, `inv18` of M4 |
| CS6 | R6: separation between two take-offs | `grd5` of `Start_takingoff`, `inv19` of M4 |

## Proofs

All proof obligations are discharged in Rodin: 766 in total, 732 automatically and 34 interactively, with none left undischarged.

| Element | Total | Automatic | Interactive |
|---|---:|---:|---:|
| C0 | 6 | 6 | 0 |
| C1 | 13 | 11 | 2 |
| C2 | 0 | 0 | 0 |
| C3 | 1 | 1 | 0 |
| M0 | 48 | 48 | 0 |
| M1 | 66 | 66 | 0 |
| M2 | 373 | 351 | 22 |
| M3 | 90 | 83 | 7 |
| M4 | 169 | 166 | 3 |
| **Total** | **766** | **732** | **34** |

The instance contexts and machines (`C4_*`, `M4_*`) generate no proof obligations.

The proof trees are stored in the `*.bpr` files of `Verif/` and can be opened in Rodin (Proof Tree view). The paper details the preservation of `inv19` by `Direct_To` in M2 (proof obligation `Direct_To/inv19/INV`): the proof distinguishes the two aircraft compared and uses the guards `grd12` and `grd13`.

## Mathematical theories

The model uses the sequence operators `seq`, `seqSize`, `seqDelete` and `emptySeq` (theory **Seq**), for the landing queue, and the time operators of theory **Time**. Both theories are defined in the Rodin project `TheoryLanding`, stored in the folder `TheoryPath/`, with their proofs, and require the Rodin **Theory plug-in**. The proof files of the model refer to `/TheoryLanding/Seq.tuf` and `/TheoryLanding/Time.tuf`; the project name, given in `TheoryPath/.project`, must therefore remain `TheoryLanding`.

## Airport instances

An instance consists of a context that extends `C3` and a machine that sees this context and refines `M4`.

| Airport | Context | Machine | Runways | Merge points | Legs | Entry points |
|---|---|---|---|---|---|---|
| Dublin | `C4_Dublin` | `M4_Dublin` | 1 (`RWY28L`) | 1 (`LAPMO`) | 2 | 10 |
| Oslo | `C4_Oslo` | `M4_OSLO` | 2 (`RWY01L`, `RWY01R`) | 2 (`VALPU`, `INSUV`) | 4 | 6 |

![Dublin and Oslo instances](docs/instances.png)

The figure shows the waypoints, the legs and the merge points of each instance, as described in the instance contexts (coordinates in model units).

The separations by wake turbulence category are taken from the literature. The values of `RwySep` and `DepDepSep` are assumptions of the optimization article used as the source, not values imposed by a standard.

## Animation with ProB

The folder `scenarios/` contains the animation of the Dublin instance: the scenario of the paper, in which four aircraft make each critical case occur, and other scenarios that animate each critical case separately, with their captures and videos. Oslo is animated in the same way, by opening `M4_OSLO`.

## Getting started

1. Install Rodin with the Event-B plug-ins, the ProB plug-in and the Theory plug-in (`Help` > `Install New Software`, Rodin update site).
2. Import the two projects into the same workspace: `File` > `Import` > `General` > `Existing Projects into Workspace`, then select the `TheoryPath` folder (imported as the project `TheoryLanding`), and repeat with the `Verif` folder.
3. If needed, deploy the two theories: right-click on `Seq` and on `Time` in `TheoryLanding` > `Deploy`.
4. Let Rodin build the project (use `Project` > `Clean` first if the project was already built). The generated files (`*.bcc`, `*.bcm`, `*.bpo`) are not versioned, and the proof files (`*.bpr`, `*.bps`) are applied to the regenerated proof obligations.
5. To animate an airport, open `M4_Dublin` or `M4_OSLO` with ProB. The animation starts with `SETUP_CONTEXT`, which loads the instance context, followed by `INITIALISATION`.
