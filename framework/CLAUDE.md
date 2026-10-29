# SuperbulletFrameworkV1-Knit

Roblox project built on SuperbulletFrameworkV1-Knit (a wrapper over Sleitnick's Knit), synced to Studio with Rojo.

## MUST READ before writing or changing code

Read these files in full before your first code edit in a session. They define how this codebase works; follow them over general Roblox or vanilla Knit habits.

1. [documentations/codebase/organizing-project-structure.md](documentations/codebase/organizing-project-structure.md): where code goes, Accessor/Mutator/Others components, communication rules, security.
2. [documentations/superbullet-knit/auto-components.md](documentations/superbullet-knit/auto-components.md): `Instance = script`, the component lifecycle, how to reach components.
3. [documentations/superbullet-knit/dynamic-remotes.md](documentations/superbullet-knit/dynamic-remotes.md): `RegisterClientSignal` / `RegisterClientMethod` / `RegisterClientProperty` from components.

Read when relevant:

- [documentations/codebase/DataStore-Guide.md](documentations/codebase/DataStore-Guide.md): before touching player data, `ProfileTemplate`, `ProfileService` or `DataController`.

## Hard rules (details in the docs above)

- Server systems go in `src/ServerScriptService/ServerSource/Server/`, client systems in `src/ReplicatedStorage/ClientSource/Client/`, shared data in `src/ReplicatedStorage/SharedSource/Datas/`.
- Copy the structure of `TemplateService` / `TemplateController` for new systems, and set `Instance = script`.
- Never yield in `SuperbulletInit()` or a component `Init()`.
- Never trust the client: remotes are action-based and the server validates everything.

If a doc and the framework source disagree, the source wins: `src/ReplicatedStorage/Packages/_Index/superbullet_knit@0.0.1/knit/`.
