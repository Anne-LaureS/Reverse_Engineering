# 🧩 Reverse Engineering

![Python](https://img.shields.io/badge/Python-3670A0?logo=python&logoColor=white)
![C](https://img.shields.io/badge/C-00599C?logo=c&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black)
![Windows](https://img.shields.io/badge/Windows-0078D6?logo=windows&logoColor=white)
![Ghidra](<https://img.shields.io/badge/Ghidra-reverse%20engineering-CC3333>)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![WebAssembly](https://img.shields.io/badge/WebAssembly-654FF0?logo=webassembly&logoColor=white)
[![Licence MIT](https://img.shields.io/badge/licence-MIT-green)](LICENSE)

## 📌 Description

Travaux pratiques du module **Reverse Engineering**

15 TP répartis sur quatre terrains : binaires natifs Linux (statique), applications web côté client (JS/WASM/HTTP), analyse mémoire/débogage live sur une VM Windows isolée, et protections mémoire/anti-debug/code sécurisé sur cette même VM.

## 🗺️ En un coup d'œil

Le risque traité (en rouge), les quatre terrains du module, ce qu'ils apportent. Une couleur par terrain.

```mermaid
%%{init: {"flowchart":{"wrappingWidth":320}}}%%
flowchart TB
  R["❓ Un binaire ou une page qu'on ne lit pas<br/>cache ses secrets et ses failles"]:::risk
  N["🐧 Reverse_natif<br/>ELF Linux, analyse statique<br/>Ghidra, GDB, binutils"]:::nat
  W["🌐 Reverse_web · TP07-10<br/>secret en dur, HMAC forgé,<br/>JS obfusqué, WebAssembly"]:::web
  M["💻 Reverse_windows · TP11-14<br/>secret en RAM, dump mémoire,<br/>x64dbg, ret2win"]:::win
  D["🛡️ Reverse_defense · TP15-18<br/>ASLR, canari, DEP face au même exploit,<br/>anti-debug neutralisé,<br/>code corrigé à la source et vérifié"]:::def
  VM[("VM Windows isolée<br/>sans réseau sortant")]:::vm
  V["✅ Savoir comment un contrôle tombe,<br/>et le corriger là où il doit l'être"]:::value
  R --> N & W & M
  M -- "même exploit,<br/>protections activées" --> D
  VM -.- M
  VM -.- D
  N & W & D --> V
  classDef risk fill:#fee2e2,stroke:#dc2626,stroke-width:2px,color:#7f1d1d
  classDef value fill:#ffffff,stroke:#1f2328,stroke-width:2px,color:#1f2328
  classDef vm fill:#ffffff,stroke:#8c959f,stroke-dasharray:4 3,color:#1f2328
  classDef nat fill:#ccfbf1,stroke:#0d9488,stroke-width:2px,color:#1f2328
  classDef web fill:#fef9c3,stroke:#ca8a04,stroke-width:2px,color:#1f2328
  classDef win fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#1f2328
  classDef def fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#1f2328
```

## 🎯 Objectifs

- ✅ Désassembler et décompiler des binaires (ELF et PE, Ghidra/GDB/binutils)
- ✅ Contourner des contrôles d'accès posés côté client (jamais une vraie protection)
- ✅ Désobfusquer du JavaScript et lire du WebAssembly
- ✅ Lire et **modifier** la mémoire d'un processus vivant (Cheat Engine, x64dbg)
- ✅ Retrouver un secret dans un dump mémoire
- ✅ Exploiter un débordement de tampon pour détourner l'exécution (ret2win)
- ✅ Mesurer l'effet réel des protections mémoire (canari, ASLR, DEP) face au même exploit
- ✅ Identifier et neutraliser des contrôles anti-debug enchaînés (PEB, API Windows) tout en restant attaché au débogueur
- ✅ Corriger une vulnérabilité à la source et vérifier le résultat par comparaison binaire

## 📁 Structure du dépôt

```text
Reverse_Engineering/
├── Reverse_natif/              # Binaires ELF Linux — Ghidra, GDB, binutils
│   ├── login_rapport/          # login_O0 : désactivation/contournement, -O0 vs -O2
│   ├── suspicious_rapport/     # Analyse d'un binaire au comportement suspect
│   ├── xor_stripped_rapport/   # Binaire strippé : mot de passe XOR, binutils puis Ghidra
│   └── exo2_rapport/           # ELF 64 bits PIE strippé : reconstruction du code
│
├── Reverse_web/                 # Reverse engineering web côté client (TP07–TP10)
│   ├── tp07/                    # Reconnaissance côté client (endpoint caché, secret en dur, contrôle d'accès délégué)
│   ├── tp08/                    # Requête signée : clé HMAC lisible dans le client, forge.py
│   ├── tp09/                    # Obfuscation JS — skimmer simulé, fiche d'IOC
│   └── tp10/                    # WebAssembly : clé de licence, frontière JS↔WASM
│
├── Reverse_windows/               # VM Windows isolée — analyse mémoire & débogage live (TP11–TP14)
│   ├── tp11/                      # Cheat Engine : extraction d'un secret en RAM
│   ├── tp12/                      # Dump mémoire (System Informer + HxD), secret XOR masqué
│   ├── tp13/                      # x64dbg attaché à un process actif, vérification XOR à clé glissante
│   └── tp14/                      # Buffer overflow 32 bits — ret2win (x32dbg + payload.py)
│
└── Reverse_defense/               # Même VM Windows, suite (Jour 4) — protections, anti-debug, code sécurisé (TP15, TP16, TP18)
    ├── outils/                    # motif.py + payload.py : refabriquer une charge ret2win pour TP15/TP18
    ├── tp15/                      # Effet réel des protections (ASLR, canari, DEP) face au ret2win du Jour 3
    ├── tp16/                      # Anti-debug enchaîné (PEB + CheckRemoteDebuggerPresent), patch x64dbg
    └── tp18/                      # Code source sécurisé (lecture bornée, effacement du secret, validation de longueur)
```

Chaque dossier de TP contient son énoncé, un rapport (`RAPPORT.md` ou équivalent) avec captures d'écran à l'appui, et les scripts/preuves produits (`.py`, `curl`, etc.).

## 🛠️ Outils utilisés

| Domaine                 | Outils                                                                          |
| ----------------------- | ------------------------------------------------------------------------------- |
| Binaires natifs (Linux) | Ghidra, GDB, `objdump`, `strings`, `file`                                 |
| Web côté client       | DevTools (Network/Sources), `curl`, `webcrack`, `wasm2wat`                |
| Windows (VM isolée)    | Cheat Engine, System Informer, HxD, x64dbg/x32dbg, Ghidra, ScyllaHide, gcc (w64devkit) pour compiler le code durci du TP18 |
| Scripts de preuve       | Python 3 (stdlib uniquement : `hmac`, `hashlib`, `struct`, `base64`...) |

## ⚠️ Précautions

- Les TP11–TP16 et TP18 se déroulent dans une **VM Windows isolée, sans réseau sortant** une fois les outils installés — les cibles manipulées (débordement de tampon, process patché en mémoire, anti-debug neutralisé) ne doivent jamais tourner sur une machine connectée.
- Toutes les cibles (binaires, pages web, scripts serveur) sont **fournies par le formateur dans un cadre pédagogique**, simulées et inertes — aucune donnée réelle, aucune communication externe.

## 📚 Détail des TP

| TP           | Sujet                                              | Rapport                                                                                         |
| ------------ | -------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| Login        | Contournement de vérification, `-O0` vs `-O2` | [`Reverse_natif/login_rapport/README.md`](Reverse_natif/login_rapport/README.md)               |
| Suspicious   | Analyse d'un binaire au comportement suspect       | [`Reverse_natif/suspicious_rapport/README.md`](Reverse_natif/suspicious_rapport/README.md)     |
| XOR strippé | Mot de passe XOR, binaire sans symboles            | [`Reverse_natif/xor_stripped_rapport/README.md`](Reverse_natif/xor_stripped_rapport/README.md) |
| exo2         | Reconstruction de code, ELF PIE strippé           | [`Reverse_natif/exo2_rapport/README.md`](Reverse_natif/exo2_rapport/README.md)                 |
| TP07         | Reconnaissance côté client                       | [`Reverse_web/tp07/RAPPORT.md`](Reverse_web/tp07/RAPPORT.md)                                   |
| TP08         | Requête signée (HMAC lisible côté client)      | [`Reverse_web/tp08/RAPPORT.md`](Reverse_web/tp08/RAPPORT.md)                                   |
| TP09         | Obfuscation JS — skimmer simulé                  | [`Reverse_web/tp09/FICHE_IOC.md`](Reverse_web/tp09/FICHE_IOC.md)                               |
| TP10         | WebAssembly — clé de licence                     | [`Reverse_web/tp10/RAPPORT.md`](Reverse_web/tp10/RAPPORT.md)                                   |
| TP11         | Secret en RAM (Cheat Engine)                       | [`Reverse_windows/tp11/RAPPORT.md`](Reverse_windows/tp11/RAPPORT.md)                           |
| TP12         | Dump mémoire, secret masqué                      | [`Reverse_windows/tp12/RAPPORT.md`](Reverse_windows/tp12/RAPPORT.md)                           |
| TP13         | Débogueur sur process actif                       | [`Reverse_windows/tp13/RAPPORT.md`](Reverse_windows/tp13/RAPPORT.md)                           |
| TP14         | Buffer overflow — ret2win                         | [`Reverse_windows/tp14/RAPPORT.md`](Reverse_windows/tp14/RAPPORT.md)                           |
| TP15         | Protections mémoire (ASLR, canari, DEP) vs ret2win | [`Reverse_defense/tp15/RAPPORT.md`](Reverse_defense/tp15/RAPPORT.md)                           |
| TP16         | Anti-debug enchaîné (PEB + CheckRemoteDebuggerPresent) | [`Reverse_defense/tp16/RAPPORT.md`](Reverse_defense/tp16/RAPPORT.md)                       |
| TP18         | Code source sécurisé, vérifié par comparaison binaire | [`Reverse_defense/tp18/RAPPORT.md`](Reverse_defense/tp18/RAPPORT.md)                       |
