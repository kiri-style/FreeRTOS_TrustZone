# Phase 1 — Inspection Secure/NonSecure et configuration des piles

Ce document rassemble les résultats de l'inspection en lecture seule du projet STM32L552ZE-Q afin de pouvoir reprendre l'analyse plus tard.

## Périmètre et état de l'inspection

- Inspection effectuée à partir des sources, scripts de linkage et artefacts ELF/MAP déjà présents.
- Aucun fichier firmware modifié.
- Aucun build, flash, erase ou reset exécuté pendant cette phase.
- GDB/OpenOCD n'ont pas été attachés pendant cette inspection; aucun état de débogage n'a été changé.
- Les données matérielles indiquées comme historiques viennent d'une capture antérieure. Elles ne représentent pas une lecture fraîche de la carte.

Les indications suivantes distinguent la nature des preuves:

- **Source** : confirmé dans le code ou la configuration.
- **Artefact** : confirmé dans un ELF ou MAP déjà généré.
- **Observation matérielle antérieure** : mesuré lors d'une interaction précédente, non actualisé ici.
- **À vérifier** : nécessite une lecture sur la carte ou une inspection supplémentaire.

## 1. Structure du projet

Répertoires et fichiers principaux:

- Firmware Secure : [`Secure/`](Secure/)
- Firmware NonSecure : [`NonSecure/`](NonSecure/)
- Code Secure partagé / NSC : [`Secure_nsclib/`](Secure_nsclib/)
- Configuration CMake : [`CMakeLists.txt`](CMakeLists.txt)
- Startup Secure : [`Secure/Core/Startup/startup_stm32l552zetxq.s`](Secure/Core/Startup/startup_stm32l552zetxq.s)
- Startup NonSecure : [`NonSecure/Core/Startup/startup_stm32l552zetxq.s`](NonSecure/Core/Startup/startup_stm32l552zetxq.s)
- Entrées principales : [`Secure/Core/Src/main.c`](Secure/Core/Src/main.c) et [`NonSecure/Core/Src/main.c`](NonSecure/Core/Src/main.c)
- Scripts de linkage : [`Secure/STM32L552ZETXQ_FLASH.ld`](Secure/STM32L552ZETXQ_FLASH.ld) et [`NonSecure/STM32L552ZETXQ_FLASH.ld`](NonSecure/STM32L552ZETXQ_FLASH.ld)
- Configuration SAU/interruptions : [`Secure/Core/Inc/partition_stm32l552xx.h`](Secure/Core/Inc/partition_stm32l552xx.h)
- Configuration FreeRTOS : [`NonSecure/Core/Inc/FreeRTOSConfig.h`](NonSecure/Core/Inc/FreeRTOSConfig.h)

Deux ensembles d'artefacts existent:

- CMake : [`build/FreeRTOS_TrustZone_Secure.elf`](build/FreeRTOS_TrustZone_Secure.elf), [`build/FreeRTOS_TrustZone_Secure.map`](build/FreeRTOS_TrustZone_Secure.map), et leurs équivalents NonSecure.
- CubeIDE : [`Secure/Debug/FreeRTOS_TrustZone_Secure.elf`](Secure/Debug/FreeRTOS_TrustZone_Secure.elf), [`Secure/Debug/FreeRTOS_TrustZone_Secure.map`](Secure/Debug/FreeRTOS_TrustZone_Secure.map), et leurs équivalents NonSecure.

## 2. Initialisation des piles

### Secure

**Source :**

- Le `Reset_Handler` Secure charge `sp` depuis `_estack` ([startup, ligne 62](Secure/Core/Startup/startup_stm32l552zetxq.s#L62)).
- Le script Secure définit `_estack` comme le haut de la région RAM Secure, à `0x30018000` ([linker, lignes 39–47](Secure/STM32L552ZETXQ_FLASH.ld#L39)).
- La startup n'initialise pas explicitement PSP_S et ne programme pas MSPLIM_S ou PSPLIM_S.

**Artefact :**

- Le premier mot de la table des vecteurs Secure est `0x30018000`.
- La taille minimale de pile réservée par le script est `0x400` octets. C'est une vérification/réservation du linker, pas une limite matérielle de pile ni un symbole runtime de borne basse.

**FreeRTOS externe :**

- CMake utilise le checkout externe `$HOME/STM32Cube/Repository/FreeRTOS-Kernel` ([CMakeLists.txt, lignes 21–24 et 90–93](CMakeLists.txt#L21)); le checkout inspecté est FreeRTOS-Kernel v11.2.0.
- Le code SecureContext alloue des piles Secure PSP, écrit deux mots `0xFEF5EDA5` et mémorise une limite ([secure_context.c, lignes 57–62 et 217–235](../../../../Users/user/STM32Cube/Repository/FreeRTOS-Kernel/portable/GCC/ARM_CM33/secure/secure_context.c#L57)).
- Le port programme PSP_S/PSPLIM_S lors des changements de contexte ([secure_context_port.c, lignes 40–55](../../../../Users/user/STM32Cube/Repository/FreeRTOS-Kernel/portable/GCC/ARM_CM33/secure/secure_context_port.c#L40)).
- La configuration du projet demande une pile Secure minimale de 256 octets, cinq contextes Secure et un tas Secure de 10 KiB ([FreeRTOSConfig.h, lignes 87–106](NonSecure/Core/Inc/FreeRTOSConfig.h#L87)).

**Conclusion :** MSP_S démarre à `0x30018000`. Les piles Secure PSP gérées par FreeRTOS sont scellées et ont PSPLIM_S; cela ne prouve pas une protection équivalente pour la pile MSP_S.

### NonSecure

**Source :**

- La startup NonSecure charge `sp` depuis `_estack` ([startup, ligne 62](NonSecure/Core/Startup/startup_stm32l552zetxq.s#L62)).
- `NonSecure_Init()` place l'adresse de la table des vecteurs NonSecure dans VTOR_NS, charge MSP_NS depuis son premier mot, puis appelle le reset handler NonSecure ([Secure main.c, lignes 134–145](Secure/Core/Src/main.c#L134)).
- L'application démarre FreeRTOS. La startup seule ne configure pas PSP_NS ou MSPLIM_NS.

**Artefact :**

- Le premier mot de la table des vecteurs NonSecure vaut `0x20030000`, qui est aussi `_estack`.
- En Thread mode, le port FreeRTOS utilise PSP_NS pour les tâches.

## 3. Carte mémoire et bornes de piles

| Région | Adresse / taille | Conclusion |
|---|---|---|
| Secure RAM principale | `0x30000000–0x30017FFF` (96 KiB) | `_estack = 0x30018000`; MSP_S croît vers le bas. |
| Secure RAM2 déclarée | `0x30030000–0x3003FFFF` (64 KiB) | Déclarée dans le linker; aucune section applicative observée dans le MAP CMake. MPCBB2 est attribué NonSecure. |
| NonSecure RAM principale | `0x20018000–0x2002FFFF` (96 KiB) | `_estack = 0x20030000`; MSP_NS commence au haut de cette région. |
| NonSecure RAM2 | `0x20030000–0x2003FFFF` (64 KiB) | Déclarée NonSecure; le `_estack` principal se trouve à son adresse de départ. |
| Secure Flash | `0x0C000000–0x0C03DFFF` | Région FLASH du linker Secure. |
| NSC | `0x0C03E000–0x0C03FFFF` | Région NSC de 8 KiB. |
| NonSecure Flash | `0x08040000–0x0807FFFF` | La table des vecteurs NonSecure commence à `0x08040000`. |

Les MAP CMake confirment les régions RAM/FLASH, `_estack`, la section `.isr_vector` et la réservation `._user_heap_stack`. Cette dernière réserve les minima heap/stack après BSS; elle ne définit pas la borne basse runtime de MSP_S/MSP_NS.

Fichiers artefacts : [`Secure MAP`](build/FreeRTOS_TrustZone_Secure.map) et [`NonSecure MAP`](build/FreeRTOS_TrustZone_NonSecure.map).

## 4. Stack sealing et registres de limites

**Recherche dans le projet :**

- Aucun usage trouvé de `0xFEF5EDA5`, `STACKSEAL`, `__TZ_set_STACKSEAL_S` ou `__TZ_get_STACKSEAL_S` dans les sources du projet.
- Aucun appel applicatif Secure trouvé qui programme MSPLIM_S.
- La présence d'accesseurs CMSIS pour MSPLIM/PSPLIM ne signifie pas que le firmware les configure.

**Dépendance externe FreeRTOS :**

- Le SecureContext FreeRTOS écrit deux mots `0xFEF5EDA5` à la fin de chaque pile Secure PSP allouée et conserve son adresse limite.
- Le port charge ensuite PSP_S et PSPLIM_S pour le contexte concerné.
- Ce mécanisme est lié aux contextes Secure FreeRTOS; il n'active pas un mécanisme global de sealing et ne couvre pas automatiquement MSP_S.

**À vérifier sur la carte :** la valeur actuelle de PSPLIM_S, la mémoire contenant les mots de sealing et l'image réellement démarrée. Aucun contenu de pile n'a été lu pendant cette phase.

## 5. Configuration TrustZone

### SAU

**Source :** `SystemInit()` appelle `TZ_SAU_Setup()` ([system Secure, lignes 224–227](Secure/Core/Src/system_stm32l5xx_s.c#L224)). SAU est activé avec `ALLNS=0`; les régions non configurées restent Secure.

Régions NonSecure/NSC configurées dans [`partition_stm32l552xx.h`](Secure/Core/Inc/partition_stm32l552xx.h):

- NSC : `0x0C03E000–0x0C03FFFF`
- Flash NonSecure : `0x08040000–0x0807FFFF`
- SRAM NonSecure : `0x20018000–0x2003FFFF`
- Périphériques NonSecure : `0x40000000–0x4FFFFFFF`
- Mémoire externe NonSecure : `0x60000000–0x9FFFFFFF`
- OTP NonSecure : `0x0BF90000–0x0BFA8FFF`

### GTZC, périphériques et interruptions

- Secure main configure MPCBB1 : VCTR 0–11 Secure, VCTR 12–23 NonSecure; MPCBB2 : VCTR 0–7 NonSecure ([Secure main.c, lignes 154–169](Secure/Core/Src/main.c#L154)).
- PA9 est attribuée Secure et PC7 NonSecure ([Secure main.c, lignes 178–179](Secure/Core/Src/main.c#L178)).
- ITNS0–3 sont à zéro, donc les interruptions externes configurées sont ciblées Secure ([partition header, lignes 405–524 et 623–635](Secure/Core/Inc/partition_stm32l552xx.h#L405)).
- `SCB_CSR_AIRCR_INIT` vaut zéro; les macros de configuration AIRCR définies dans l'en-tête ne sont donc pas appliquées par ce chemin d'initialisation.
- Aucun réglage logiciel IDAU n'a été trouvé; son attribution est matérielle.
- Les handlers Secure HardFault/SecureFault tournent en boucle sans sauvegarder les registres de statut ni la frame d'exception ([handlers Secure](Secure/Core/Src/stm32l5xx_it.c#L84)).

## 6. Écart entre artefacts ELF et firmware Flash

Les ELF CMake et CubeIDE Debug diffèrent. Les valeurs d'initial stack sont identiques, mais les Reset_Handler diffèrent :

| Image | ELF CMake `build/` | ELF CubeIDE `Debug/` |
|---|---:|---:|
| Secure Reset_Handler | `0x0C000909` | `0x0C00078D` |
| NonSecure Reset_Handler | `0x080404B1` | `0x08040389` |

Les CMake MAPs indiquent GNU Arm 15.3; les MAPs Debug indiquent GNU Arm 12.3. Les artefacts CMake contiennent les symboles FreeRTOS `xTaskCreate`, `vTaskStartScheduler` et `SecureContext_Init`; les ELF Debug examinés ne les contiennent pas.

Le launch Secure CubeIDE pointe sur l'ELF Debug et active build/download avec une connexion sous reset ([launch configuration](Secure/FreeRTOS_TrustZone_Secure.launch#L15)). Ne pas l'utiliser pour reprendre une inspection sans réévaluer ces options.

**Observation matérielle antérieure, non actualisée :** une lecture de vecteurs Flash a correspondu aux Reset_Handler CMake (`0x0C000909` et `0x080404B1`) et a indiqué TZEN activé. Ce n'est pas une comparaison complète des images. Une tentative antérieure de `compare-sections .isr_vector` a échoué sur l'utilisation d'une zone RAM temporaire OpenOCD; l'identité complète Flash/ELF n'est donc pas établie.

## 7. Capture matérielle antérieure

Valeurs issues d'une capture précédente, à considérer comme historiques et non comme état actuel :

| Registre | Valeur historique |
|---|---:|
| MSP_S | `0x30017F78` |
| PSP_S | `0x30000190` |
| MSPLIM_S | `0x00000000` |
| PSPLIM_S | `0x30000090` |
| MSP_NS | `0x2002FF78` |
| PSP_NS | `0x20018270` |
| PSPLIM_NS | `0x20018080` |
| CONTROL_S / CONTROL_NS | `2` |
| PC | `0x080425C8`, résolu précédemment vers FreeRTOS `prvIdleTask` |

Pas de lecture actuelle de GDB/OpenOCD pendant cette inspection; aucun processus debugger n'était actif.

## 8. Points importants pour la suite

1. L'absence de MSPLIM_S configuré signifie que le minimum linker de 1 KiB n'est pas une protection matérielle de la pile MSP_S.
2. Les piles Secure PSP FreeRTOS et la pile Secure MSP_S sont deux piles distinctes; le sealing/PSPLIM observé dans le port concerne les contextes PSP Secure.
3. La configuration ITNS cible les IRQ externes Secure; ne pas supposer qu'une interruption périphérique ordinaire sera traitée en NonSecure.
4. Les handlers de faute actuels ne conservent pas les informations permettant d'analyser précisément une exception.
5. L'ELF Debug sélectionné par CubeIDE ne correspond pas au binaire indiqué par les vecteurs Flash de la capture antérieure.
6. La présente inspection ne démontre ni underflow matériel, ni invalid exception return, ni SecureFault, ni transition de contrôle inattendue.

## 9. Commandes de lecture à exécuter lors d'une prochaine séance

**Non exécutées pendant cette phase.** Après approbation, ces commandes permettent une vérification de base. `monitor halt` met le CPU en pause temporairement; les commandes ci-dessous ne demandent ni reset ni programmation. Ne pas charger d'ELF dans GDB, et ne pas utiliser `compare-sections` pour cette lecture.

Terminal 1 — OpenOCD :

```sh
openocd \
  -f interface/stlink-dap.cfg \
  -c "transport select dapdirect_swd" \
  -c "set CHIPNAME STM32L552ZETxQ" \
  -f target/stm32l5x.cfg \
  -c "reset_config none" \
  -c "STM32L552ZETxQ.cpu configure -event examine-end {}" \
  -c "gdb_port 3333" \
  -c "telnet_port disabled" \
  -c "tcl_port disabled" \
  -c "init"
```

Terminal 2 — GDB sans ELF chargé :

```text
arm-none-eabi-gdb -q -nx
(gdb) target extended-remote localhost:3333
(gdb) monitor halt
(gdb) monitor reg
(gdb) info registers
(gdb) monitor stm32x5x_ahb_ap_secure_access
(gdb) monitor mdw 0x0C000000 2
(gdb) monitor stm32x5x_ahb_ap_non_secure_access
(gdb) monitor mdw 0x08040000 2
(gdb) monitor resume
(gdb) detach
```

`monitor reg` et `info registers` servent à relever les registres bankés et d'état; les deux `mdw` lisent seulement les deux premiers mots des tables de vecteurs Secure et NonSecure. Cette vérification ne compare pas l'image Flash complète.

**Fin de Phase 1.** Aucune modification du firmware ni expérience d'exception invalide n'a été effectuée. Attendre l'approbation avant de poursuivre en Phase 2.
