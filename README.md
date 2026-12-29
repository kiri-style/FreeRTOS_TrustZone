# FreeRTOS TrustZone sur STM32L552

Ce projet construit deux images indépendantes avec CMake et Ninja :

- **Secure** : initialise le système TrustZone et démarre l'image NonSecure.
- **NonSecure** : contient FreeRTOS V11.2.0 et une tâche périodique de démonstration.

La tâche augmente `ulTaskCounter` et fait clignoter LD1 (PC7) toutes les 500 ms. LD3 (PA9), pilotée par Secure, reste allumée après le démarrage; les deux états permettent de distinguer visuellement Secure et NonSecure.

## Prérequis

- GNU Arm Embedded Toolchain (`arm-none-eabi-gcc`, `arm-none-eabi-gdb`, `arm-none-eabi-objcopy`)
- CMake 3.25 ou plus récent
- Ninja
- STM32CubeProgrammer (pour programmer et vérifier le microcontrôleur)
- Carte NUCLEO-L552ZE-Q connectée par ST-LINK
- Le dépôt FreeRTOS V11.2.0 à l'emplacement attendu :

  ```text
  ~/STM32Cube/Repository/FreeRTOS-Kernel
  ```

Vérifier la présence des outils et des sources :

```bash
command -v cmake ninja arm-none-eabi-gcc arm-none-eabi-gdb
test -f "$HOME/STM32Cube/Repository/FreeRTOS-Kernel/tasks.c"
```

Sur macOS, si STM32CubeProgrammer n'est pas dans le `PATH`, son exécutable est généralement dans l'application STM32CubeProgrammer. Par exemple :

```bash
export PATH="/Applications/STMicroelectronics/STM32Cube/STM32CubeProgrammer/STM32CubeProgrammer.app/Contents/Resources/bin:$PATH"
command -v STM32_Programmer_CLI
```

## Compiler

Depuis la racine du dépôt :

```bash
cmake -S . -B build -G Ninja
cmake --build build
```

La compilation NonSecure dépend de celle de Secure : l'import library CMSE doit être créée avant le lien NonSecure. Les cibles peuvent aussi être compilées séparément :

```bash
cmake --build build --target FreeRTOS_TrustZone_Secure
cmake --build build --target FreeRTOS_TrustZone_NonSecure
```

La cible `firmware` construit les deux images :

```bash
cmake --build build --target firmware
```

Pour repartir d'une compilation propre :

```bash
cmake --build build --target clean
cmake -S . -B build -G Ninja
cmake --build build
```

Fichiers générés dans `build/` :

| Fichier | Rôle |
| --- | --- |
| `FreeRTOS_TrustZone_Secure.elf` | Image Secure et démarrage TrustZone |
| `FreeRTOS_TrustZone_Secure.map` | Carte mémoire Secure |
| `secure_nsclib.o` | Import library CMSE Secure → NonSecure |
| `FreeRTOS_TrustZone_NonSecure.elf` | Image NonSecure avec FreeRTOS |
| `FreeRTOS_TrustZone_NonSecure.map` | Carte mémoire NonSecure |

## Programmer la carte et démarrer le programme

> **Attention :** il faut programmer les deux images. Le reset démarre l'image Secure à l'adresse Secure; son code configure le vecteur NonSecure puis branche vers l'image NonSecure. Ne programmez pas uniquement l'ELF NonSecure.
>
> L'activation de TrustZone et les option bytes du STM32L552 doivent déjà être configurés pour le partitionnement Secure/NonSecure de ce projet. Une programmation ELF ne configure pas automatiquement ces option bytes. Si la carte n'a pas encore cette configuration, utilisez STM32CubeProgrammer ou STM32CubeIDE pour configurer les option bytes conformément à la partition du projet, et vérifiez-les avant de poursuivre. Ne modifiez pas les option bytes au hasard : une configuration incorrecte peut empêcher le débogage ou le démarrage.
>
> Valeurs attendues pour ce projet : `TZEN=1`, `DBANK=1`, `SECWM1_PSTRT=0`, `SECWM1_PEND=0x7F`, `SECWM2_PSTRT=1`, `SECWM2_PEND=0`. Bank 1 est Secure et Bank 2 est NonSecure.

1. Connectez la carte par USB/ST-LINK et compilez les deux ELF avec les commandes ci-dessus.
2. Depuis la racine du dépôt, programmez d'abord Secure puis NonSecure :

   ```bash
   STM32_Programmer_CLI -c port=SWD -w build/FreeRTOS_TrustZone_Secure.elf -v
   STM32_Programmer_CLI -c port=SWD -w build/FreeRTOS_TrustZone_NonSecure.elf -v
   ```

   Chaque commande doit se terminer sans erreur et la vérification `-v` doit réussir.

3. Réinitialisez et lancez le cœur :

   ```bash
   STM32_Programmer_CLI -c port=SWD -rst -run
   ```

   Le démarrage doit passer par Secure, puis appeler le gestionnaire de reset NonSecure. Le scheduler FreeRTOS démarre ensuite la tâche périodique.

Si la connexion SWD échoue, vérifiez l'alimentation USB, le câble ST-LINK, les pilotes/outils, les option bytes et le mode de connexion. Il peut être nécessaire de choisir le mode « connect under reset » dans STM32CubeProgrammer.

## Observer l'exécution avec OpenOCD et GDB

Le projet fournit une configuration OpenOCD avec ST-LINK/SWD pour le STM32L552 :

```bash
openocd -f NonSecure/FreeRTOS_TrustZone_NonSecure.cfg
```

Laissez ce processus actif dans un terminal. Dans un second terminal, attachez GDB à l'image NonSecure déjà programmée :

```bash
arm-none-eabi-gdb build/FreeRTOS_TrustZone_NonSecure.elf
```

Dans GDB :

```gdb
target extended-remote :3333
monitor reset halt
continue
```

Le reset du cœur démarre l'image Secure, laquelle passe ensuite en NonSecure. Pour vérifier l'activité de la tâche, interrompez l'exécution avec `Ctrl-C`, puis inspectez son compteur :

```gdb
print ulTaskCounter
continue
```

La valeur doit augmenter d'un pas à l'autre. Le débogueur peut avoir besoin de charger les symboles Secure séparément pour examiner la phase Secure du démarrage. N'utilisez pas `load` dans GDB sauf si vous souhaitez explicitement reprogrammer l'image sélectionnée.

Pour quitter GDB, utilisez `quit`; arrêtez OpenOCD avec `Ctrl-C`.

## Notes

- Le SysTick Secure est arrêté et son interruption en attente acquittée au transfert vers NonSecure; l'application NonSecure initialise ensuite son propre tick.
- Le GTZC MPCBB garde les 96 premiers Kio de SRAM1 Secure, attribue la moitié restante de SRAM1 et toute la SRAM2 à NonSecure, conformément aux zones SAU et à la mémoire du linker.
- L'image NonSecure possède le `SysTick_Handler`, `PendSV_Handler` et `SVC_Handler` fournis par le port FreeRTOS Cortex-M33. Le handler SysTick FreeRTOS ne met pas à jour le tick HAL.
- Le Secure exporte les points d'entrée FreeRTOS sous forme de Secure Gateway veneers dans la région NSC existante. `SECURE_RegisterCallback` reste une API séparée.
- La compilation et l'inspection des ELF ne remplacent pas un essai sur la carte. Le comportement réel dépend de la configuration TrustZone/option bytes et doit être confirmé sur le matériel.

## Problèmes corrigés pendant le démarrage

### HardFault avant l'entrée dans `main`

Le premier défaut observé était un `SecureFault` avec le statut `INVEP`, ensuite escaladé en `HardFault`. Le statut indiquait une entrée invalide, mais la cause initiale était la pile NonSecure : l'application Secure avait configuré la SAU, sans configurer l'attribution physique de la SRAM dans le GTZC MPCBB. La pile et les données NonSecure n'étaient donc pas utilisables comme prévu. Au démarrage, `_init` ne récupérait pas son adresse de retour et tentait de continuer vers une adresse invalide; FreeRTOS ne pouvait pas démarrer.

`MX_GTZC_S_Init()` configure maintenant le MPCBB avant le transfert : les 96 premiers Kio de SRAM1 restent Secure, la moitié restante de SRAM1 et toute la SRAM2 sont NonSecure. Cette disposition correspond aux régions SAU et à la mémoire définie dans le linker.

### Interruption Secure pendant le transfert NonSecure

`HAL_Init()` Secure active son propre SysTick. Une interruption Secure encore active ou en attente pouvait interrompre le transfert CMSE vers l'image NonSecure pendant son démarrage. `NonSecure_Init()` arrête maintenant ce SysTick et acquitte son interruption en attente avant l'appel NonSecure. L'image NonSecure initialise ensuite son propre tick avec `HAL_Init()`.

### Option byte `SECWM1_PEND`

Lors de la première programmation, `SECWM1_PEND` ne correspondait pas au partitionnement demandé (`0x6D` au lieu de `0x7F`). Les images pouvaient être compilées et programmées, mais la configuration Secure/NonSecure de la Flash n'était pas celle attendue. La carte a été reconfigurée et les option bytes vérifiées avec les valeurs indiquées plus haut.

### Vérification après correction

Les deux images ont été flashées et vérifiées avec STM32CubeProgrammer. Sur la NUCLEO-L552ZE-Q, `ulTaskCounter` est passé de 21 à 25 en deux secondes après le redémarrage, confirmant que le scheduler et la tâche périodique tournaient. LD3 (PA9) indique l'initialisation Secure en restant allumée; LD1 (PC7) clignote depuis la tâche NonSecure.
