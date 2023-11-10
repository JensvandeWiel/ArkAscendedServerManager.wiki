### ⚠️ ONLY DO THIS IF YOU KNOW WHAT YOU ARE DOING ⚠️ 
If you edit GameUserSettings.ini or Game.ini manually this will get overwritten by the manager. To set settings in these files you need to change the values through the app or the profile's config file. 
The config file has almost every value you can set in an ark server. If it is not in there you can safely edit the ini.

### ⚠️ WATCH OUT! ⚠️ 
ini values that are not in the schema can still get **overwritten** in the future, make sure you save a copy of them so you don't lose them. When we reach v1 this won't be a problem anymore.

Config schema:
```
{
  "$schema": "",
  "title": "profile config",
  "type": "object",
  "properties": {
    "disableUpdateOnStart": {
      "type": "boolean"
    },
    "restartOnServerQuit": {
      "type": "boolean"
    },
    "extraDashArgs": {
      "type": "string"
    },
    "extraQuestionmarkArguments": {
      "type": "string"
    },
    "mods": {
      "type": "string"
    },
    "id": {
      "type": "number"
    },
    "serverAlias": {
      "type": "string"
    },
    "serverPath": {
      "type": "string"
    },
    "serverName": {
      "type": "string"
    },
    "serverPassword": {
      "type": "string"
    },
    "adminPassword": {
      "type": "string"
    },
    "spectatorPassword": {
      "type": "string"
    },
    "ipAddress": {
      "type": "string"
    },
    "serverPort": {
      "type": "number"
    },
    "peerPort": {
      "type": "number"
    },
    "queryPort": {
      "type": "number"
    },
    "rconPort": {
      "type": "number"
    },
    "gameUserSettings": {
      "type": "object",
      "properties": {
        "serverSettings": {
          "type": "object",
          "properties": {
            "activeMods": {
              "type": "string"
            },
            "adminLogging": {
              "type": "boolean"
            },
            "allowAnyoneBabyImprintCuddle": {
              "type": "boolean"
            },
            "allowCaveBuildingPvE": {
              "type": "boolean"
            },
            "allowCaveBuildingPvP": {
              "type": "boolean"
            },
            "allowCrateSpawnsOnTopOfStructures": {
              "type": "boolean"
            },
            "allowFlyerCarryPvE": {
              "type": "boolean"
            },
            "allowFlyingStaminaRecovery": {
              "type": "boolean"
            },
            "allowHideDamageSourceFromLogs": {
              "type": "boolean"
            },
            "allowHitMarkers": {
              "type": "boolean"
            },
            "allowIntegratedSPlusStructures": {
              "type": "boolean"
            },
            "allowMultipleAttachedC4": {
              "type": "boolean"
            },
            "allowRaidDinoFeeding": {
              "type": "boolean"
            },
            "allowSharedConnections": {
              "type": "boolean"
            },
            "allowTekSuitPowersInGenesis": {
              "type": "boolean"
            },
            "allowThirdPersonPlayer": {
              "type": "boolean"
            },
            "alwaysAllowStructurePickup": {
              "type": "boolean"
            },
            "alwaysNotifyPlayerLeft": {
              "type": "boolean"
            },
            "autoDestroyDecayedDinos": {
              "type": "boolean"
            },
            "autoDestroyOldStructuresMultiplier": {
              "type": "number"
            },
            "autoSavePeriodMinutes": {
              "type": "number"
            },
            "banListUrl": {
              "type": "string"
            },
            "clampItemSpoilingTimes": {
              "type": "boolean"
            },
            "clampItemStats": {
              "type": "boolean"
            },
            "clampResourceHarvestDamage": {
              "type": "boolean"
            },
            "dayCycleSpeedScale": {
              "type": "number"
            },
            "dayTimeSpeedScale": {
              "type": "number"
            },
            "difficultyOffset": {
              "type": "number"
            },
            "dinoCharacterFoodDrainMultiplier": {
              "type": "number"
            },
            "dinoCharacterHealthRecoveryMultiplier": {
              "type": "number"
            },
            "dinoCharacterStaminaDrainMultiplier": {
              "type": "number"
            },
            "dinoCountMultiplier": {
              "type": "number"
            },
            "dinoDamageMultiplier": {
              "type": "number"
            },
            "dinoResistanceMultiplier": {
              "type": "number"
            },
            "disableDinoDecayPvE": {
              "type": "boolean"
            },
            "disableImprintDinoBuff": {
              "type": "boolean"
            },
            "disablePvEGamma": {
              "type": "boolean"
            },
            "disableStructureDecayPvE": {
              "type": "boolean"
            },
            "disableWeatherFog": {
              "type": "boolean"
            },
            "dontAlwaysNotifyPlayerJoined": {
              "type": "boolean"
            },
            "enableExtraStructurePreventionVolumes": {
              "type": "boolean"
            },
            "enablePvPGamma": {
              "type": "boolean"
            },
            "fastDecayUnsnappedCoreStructures": {
              "type": "boolean"
            },
            "forceAllStructureLocking": {
              "type": "boolean"
            },
            "globalVoiceChat": {
              "type": "boolean"
            },
            "harvestAmountMultiplier": {
              "type": "number"
            },
            "harvestHealthMultiplier": {
              "type": "number"
            },
            "ignoreLimitMaxStructuresInRangeTypeFlag": {
              "type": "boolean"
            },
            "itemStackSizeMultiplier": {
              "type": "number"
            },
            "kickIdlePlayersPeriod": {
              "type": "number"
            },
            "maxGateFrameOnSaddles": {
              "type": "number"
            },
            "maxHexagonsPerCharacter": {
              "type": "number"
            },
            "maxPersonalTamedDinos": {
              "type": "number"
            },
            "maxPlatformSaddleStructureLimit": {
              "type": "number"
            },
            "maxTamedDinos": {
              "type": "number"
            },
            "maxTributeCharacters": {
              "type": "number"
            },
            "maxTributeDinos": {
              "type": "number"
            },
            "maxTributeItems": {
              "type": "number"
            },
            "nightTimeSpeedScale": {
              "type": "number"
            },
            "nonPermanentDiseases": {
              "type": "boolean"
            },
            "npcNetworkStasisRangeScalePlayerCountStart": {
              "type": "number"
            },
            "npcNetworkStasisRangeScalePlayerCountEnd": {
              "type": "number"
            },
            "npcNetworkStasisRangeScalePercentEnd": {
              "type": "number"
            },
            "onlyAutoDestroyCoreStructures": {
              "type": "boolean"
            },
            "onlyDecayUnsnappedCoreStructures": {
              "type": "boolean"
            },
            "overrideOfficialDifficulty": {
              "type": "number"
            },
            "overrideStructurePlatformPrevention": {
              "type": "boolean"
            },
            "oxygenSwimSpeedStatMultiplier": {
              "type": "number"
            },
            "perPlatformMaxStructuresMultiplier": {
              "type": "number"
            },
            "personalTamedDinosSaddleStructureCost": {
              "type": "number"
            },
            "platformSaddleBuildAreaBoundsMultiplier": {
              "type": "number"
            },
            "playerCharacterFoodDrainMultiplier": {
              "type": "number"
            },
            "playerCharacterHealthRecoveryMultiplier": {
              "type": "number"
            },
            "playerCharacterStaminaDrainMultiplier": {
              "type": "number"
            },
            "playerCharacterWaterDrainMultiplier": {
              "type": "number"
            },
            "playerDamageMultiplier": {
              "type": "number"
            },
            "playerResistanceMultiplier": {
              "type": "number"
            },
            "preventDiseases": {
              "type": "boolean"
            },
            "preventMateBoost": {
              "type": "boolean"
            },
            "preventOfflinePvP": {
              "type": "boolean"
            },
            "preventOfflinePvPInterval": {
              "type": "number"
            },
            "preventSpawnAnimations": {
              "type": "boolean"
            },
            "preventTribeAlliances": {
              "type": "boolean"
            },
            "proximityChat": {
              "type": "boolean"
            },
            "pveAllowStructuresAtSupplyDrops": {
              "type": "boolean"
            },
            "pveDinoDecayPeriodMultiplier": {
              "type": "number"
            },
            "pveStructureDecayPeriodMultiplier": {
              "type": "number"
            },
            "pvpDinoDecay": {
              "type": "boolean"
            },
            "pvpStructureDecay": {
              "type": "boolean"
            },
            "raidDinoCharacterFoodDrainMultiplier": {
              "type": "number"
            },
            "randomSupplyCratePoints": {
              "type": "boolean"
            },
            "rconEnabled": {
              "type": "boolean"
            },
            "rconPort": {
              "type": "number"
            },
            "rconServerGameLogBuffer": {
              "type": "number"
            },
            "resourcesRespawnPeriodMultiplier": {
              "type": "number"
            },
            "serverAdminPassword": {
              "type": "string"
            },
            "serverAutoForceRespawnWildDinosInterval": {
              "type": "number"
            },
            "serverCrosshair": {
              "type": "boolean"
            },
            "serverForceNoHUD": {
              "type": "boolean"
            },
            "serverHardcore": {
              "type": "boolean"
            },
            "serverPVE": {
              "type": "boolean"
            },
            "showFloatingDamageText": {
              "type": "boolean"
            },
            "showMapPlayerLocation": {
              "type": "boolean"
            },
            "structureDamageMultiplier": {
              "type": "number"
            },
            "structurePickupHoldDuration": {
              "type": "number"
            },
            "structurePickupTimeAfterPlacement": {
              "type": "number"
            },
            "structurePreventResourceRadiusMultiplier": {
              "type": "number"
            },
            "structureResistanceMultiplier": {
              "type": "number"
            },
            "tamedDinoDamageMultiplier": {
              "type": "number"
            },
            "tamedDinoResistanceMultiplier": {
              "type": "number"
            },
            "tamingSpeedMultiplier": {
              "type": "number"
            },
            "theMaxStructuresInRange": {
              "type": "number"
            },
            "tribeLogDestroyedEnemyStructures": {
              "type": "boolean"
            },
            "tribeNameChangeCooldown": {
              "type": "number"
            },
            "useFjordurTraversalBuff": {
              "type": "boolean"
            },
            "useOptimizedHarvestingHealth": {
              "type": "boolean"
            },
            "xPMultiplier": {
              "type": "number"
            },
            "crossARKAllowForeignDinoDownloads": {
              "type": "boolean"
            },
            "minimumDinoReuploadInterval": {
              "type": "number"
            },
            "noTributeDownloads": {
              "type": "boolean"
            },
            "preventDownloadDinos": {
              "type": "boolean"
            },
            "preventDownloadItems": {
              "type": "boolean"
            },
            "preventDownloadSurvivors": {
              "type": "boolean"
            },
            "preventUploadDinos": {
              "type": "boolean"
            },
            "preventUploadItems": {
              "type": "boolean"
            },
            "preventUploadSurvivors": {
              "type": "boolean"
            },
            "tributeCharacterExpirationSeconds": {
              "type": "number"
            },
            "tributeDinoExpirationSeconds": {
              "type": "number"
            },
            "tributeItemExpirationSeconds": {
              "type": "number"
            },
            "enableCryoSicknessPVE": {
              "type": "boolean"
            },
            "badWordListURL": {
              "type": "string"
            },
            "badWordWhiteListURL": {
              "type": "string"
            },
            "bFilterCharacterNames": {
              "type": "boolean"
            },
            "bFilterChat": {
              "type": "boolean"
            },
            "bFilterTribeNames": {
              "type": "boolean"
            },
            "chatLogFileSplitIntervalSeconds": {
              "type": "number"
            },
            "chatLogFlushIntervalSeconds": {
              "type": "number"
            },
            "chatLogMaxAgeInDays": {
              "type": "number"
            },
            "dontRestoreBackup": {
              "type": "boolean"
            },
            "enableAFKKickPlayerCountPercent": {
              "type": "number"
            },
            "enableMeshBitingProtection": {
              "type": "boolean"
            },
            "freezeReaperPregnancy": {
              "type": "boolean"
            },
            "logChatMessages": {
              "type": "boolean"
            },
            "maxStructuresInSmallRadius": {
              "type": "number"
            },
            "maxStructuresToProcess": {
              "type": "number"
            },
            "preventOutOfTribePinCodeUse": {
              "type": "boolean"
            },
            "radiusStructuresInSmallRadius": {
              "type": "number"
            },
            "serverEnableMeshChecking": {
              "type": "boolean"
            },
            "tribeMergeAllowed": {
              "type": "boolean"
            },
            "tribeMergeCooldown": {
              "type": "number"
            },
            "updateAllowedCheatersInterval": {
              "type": "number"
            },
            "useExclusiveList": {
              "type": "boolean"
            }
          },
          "required": [
            "activeMods",
            "adminLogging",
            "allowAnyoneBabyImprintCuddle",
            "allowCaveBuildingPvE",
            "allowCaveBuildingPvP",
            "allowCrateSpawnsOnTopOfStructures",
            "allowFlyerCarryPvE",
            "allowFlyingStaminaRecovery",
            "allowHideDamageSourceFromLogs",
            "allowHitMarkers",
            "allowIntegratedSPlusStructures",
            "allowMultipleAttachedC4",
            "allowRaidDinoFeeding",
            "allowSharedConnections",
            "allowTekSuitPowersInGenesis",
            "allowThirdPersonPlayer",
            "alwaysAllowStructurePickup",
            "alwaysNotifyPlayerLeft",
            "autoDestroyDecayedDinos",
            "autoDestroyOldStructuresMultiplier",
            "autoSavePeriodMinutes",
            "banListUrl",
            "clampItemSpoilingTimes",
            "clampItemStats",
            "clampResourceHarvestDamage",
            "dayCycleSpeedScale",
            "dayTimeSpeedScale",
            "difficultyOffset",
            "dinoCharacterFoodDrainMultiplier",
            "dinoCharacterHealthRecoveryMultiplier",
            "dinoCharacterStaminaDrainMultiplier",
            "dinoCountMultiplier",
            "dinoDamageMultiplier",
            "dinoResistanceMultiplier",
            "disableDinoDecayPvE",
            "disableImprintDinoBuff",
            "disablePvEGamma",
            "disableStructureDecayPvE",
            "disableWeatherFog",
            "dontAlwaysNotifyPlayerJoined",
            "enableExtraStructurePreventionVolumes",
            "enablePvPGamma",
            "fastDecayUnsnappedCoreStructures",
            "forceAllStructureLocking",
            "globalVoiceChat",
            "harvestAmountMultiplier",
            "harvestHealthMultiplier",
            "ignoreLimitMaxStructuresInRangeTypeFlag",
            "itemStackSizeMultiplier",
            "kickIdlePlayersPeriod",
            "maxGateFrameOnSaddles",
            "maxHexagonsPerCharacter",
            "maxPersonalTamedDinos",
            "maxPlatformSaddleStructureLimit",
            "maxTamedDinos",
            "maxTributeCharacters",
            "maxTributeDinos",
            "maxTributeItems",
            "nightTimeSpeedScale",
            "nonPermanentDiseases",
            "npcNetworkStasisRangeScalePlayerCountStart",
            "npcNetworkStasisRangeScalePlayerCountEnd",
            "npcNetworkStasisRangeScalePercentEnd",
            "onlyAutoDestroyCoreStructures",
            "onlyDecayUnsnappedCoreStructures",
            "overrideOfficialDifficulty",
            "overrideStructurePlatformPrevention",
            "oxygenSwimSpeedStatMultiplier",
            "perPlatformMaxStructuresMultiplier",
            "personalTamedDinosSaddleStructureCost",
            "platformSaddleBuildAreaBoundsMultiplier",
            "playerCharacterFoodDrainMultiplier",
            "playerCharacterHealthRecoveryMultiplier",
            "playerCharacterStaminaDrainMultiplier",
            "playerCharacterWaterDrainMultiplier",
            "playerDamageMultiplier",
            "playerResistanceMultiplier",
            "preventDiseases",
            "preventMateBoost",
            "preventOfflinePvP",
            "preventOfflinePvPInterval",
            "preventSpawnAnimations",
            "preventTribeAlliances",
            "proximityChat",
            "pveAllowStructuresAtSupplyDrops",
            "pveDinoDecayPeriodMultiplier",
            "pveStructureDecayPeriodMultiplier",
            "pvpDinoDecay",
            "pvpStructureDecay",
            "raidDinoCharacterFoodDrainMultiplier",
            "randomSupplyCratePoints",
            "rconEnabled",
            "rconPort",
            "rconServerGameLogBuffer",
            "resourcesRespawnPeriodMultiplier",
            "serverAdminPassword",
            "serverAutoForceRespawnWildDinosInterval",
            "serverCrosshair",
            "serverForceNoHUD",
            "serverHardcore",
            "serverPVE",
            "showFloatingDamageText",
            "showMapPlayerLocation",
            "structureDamageMultiplier",
            "structurePickupHoldDuration",
            "structurePickupTimeAfterPlacement",
            "structurePreventResourceRadiusMultiplier",
            "structureResistanceMultiplier",
            "tamedDinoDamageMultiplier",
            "tamedDinoResistanceMultiplier",
            "tamingSpeedMultiplier",
            "theMaxStructuresInRange",
            "tribeLogDestroyedEnemyStructures",
            "tribeNameChangeCooldown",
            "useFjordurTraversalBuff",
            "useOptimizedHarvestingHealth",
            "xPMultiplier",
            "crossARKAllowForeignDinoDownloads",
            "minimumDinoReuploadInterval",
            "noTributeDownloads",
            "preventDownloadDinos",
            "preventDownloadItems",
            "preventDownloadSurvivors",
            "preventUploadDinos",
            "preventUploadItems",
            "preventUploadSurvivors",
            "tributeCharacterExpirationSeconds",
            "tributeDinoExpirationSeconds",
            "tributeItemExpirationSeconds",
            "enableCryoSicknessPVE",
            "badWordListURL",
            "badWordWhiteListURL",
            "bFilterCharacterNames",
            "bFilterChat",
            "bFilterTribeNames",
            "chatLogFileSplitIntervalSeconds",
            "chatLogFlushIntervalSeconds",
            "chatLogMaxAgeInDays",
            "dontRestoreBackup",
            "enableAFKKickPlayerCountPercent",
            "enableMeshBitingProtection",
            "freezeReaperPregnancy",
            "logChatMessages",
            "maxStructuresInSmallRadius",
            "maxStructuresToProcess",
            "preventOutOfTribePinCodeUse",
            "radiusStructuresInSmallRadius",
            "serverEnableMeshChecking",
            "tribeMergeAllowed",
            "tribeMergeCooldown",
            "updateAllowedCheatersInterval",
            "useExclusiveList"
          ]
        },
        "sessionSettings": {
          "type": "object",
          "properties": {
            "multiHome": {
              "type": "string"
            },
            "port": {
              "type": "number"
            },
            "queryPort": {
              "type": "number"
            },
            "sessionName": {
              "type": "string"
            }
          },
          "required": [
            "multiHome",
            "port",
            "queryPort",
            "sessionName"
          ]
        },
        "multiHome": {
          "type": "object",
          "properties": {
            "multiHome": {
              "type": "boolean"
            }
          },
          "required": [
            "multiHome"
          ]
        },
        "scriptEngineGameSession": {
          "type": "object",
          "properties": {
            "maxPlayers": {
              "type": "number"
            }
          },
          "required": [
            "maxPlayers"
          ]
        },
        "ragnarok": {
          "type": "object",
          "properties": {
            "allowMultipleTamedUnicorns": {
              "type": "boolean"
            },
            "enableVolcano": {
              "type": "boolean"
            },
            "unicornSpawnInterval": {
              "type": "number"
            },
            "volcanoIntensity": {
              "type": "number"
            },
            "volcanoInterval": {
              "type": "number"
            }
          },
          "required": [
            "allowMultipleTamedUnicorns",
            "enableVolcano",
            "unicornSpawnInterval",
            "volcanoIntensity",
            "volcanoInterval"
          ]
        },
        "MessageOfTheDay": {
          "type": "object",
          "properties": {
            "duration": {
              "type": "number"
            },
            "message": {
              "type": "string"
            }
          },
          "required": [
            "duration",
            "message"
          ]
        }
      },
      "required": [
        "serverSettings",
        "sessionSettings",
        "multiHome",
        "scriptEngineGameSession",
        "ragnarok",
        "MessageOfTheDay"
      ]
    },
    "game": {
      "type": "object",
      "properties": {
        "ScriptShootergameShootergamemode": {
          "type": "object",
          "properties": {
            "autoPvEStartTimeSeconds": {
              "type": "number"
            },
            "autoPvEStopTimeSeconds": {
              "type": "number"
            },
            "babyCuddleGracePeriodMultiplier": {
              "type": "number"
            },
            "babyCuddleIntervalMultiplier": {
              "type": "number"
            },
            "babyCuddleLoseImprintQualitySpeedMultiplier": {
              "type": "number"
            },
            "babyFoodConsumptionSpeedMultiplier": {
              "type": "number"
            },
            "babyImprintAmountMultiplier": {
              "type": "number"
            },
            "babyImprintingStatScaleMultiplier": {
              "type": "number"
            },
            "babyMatureSpeedMultiplier": {
              "type": "number"
            },
            "bAllowUnclaimDinos": {
              "type": "boolean"
            },
            "bAllowCustomRecipes": {
              "type": "boolean"
            },
            "bAllowFlyerSpeedLeveling": {
              "type": "boolean"
            },
            "bAllowPlatformSaddleMultiFloors": {
              "type": "boolean"
            },
            "bAllowUnlimitedRespecs": {
              "type": "boolean"
            },
            "baseTemperatureMultiplier": {
              "type": "number"
            },
            "bAutoPvETimer": {
              "type": "boolean"
            },
            "bAutoPvEUseSystemTime": {
              "type": "boolean"
            },
            "bAutoUnlockAllEngrams": {
              "type": "boolean"
            },
            "bDisableDinoBreeding": {
              "type": "boolean"
            },
            "bDisableDinoRiding": {
              "type": "boolean"
            },
            "bDisableDinoTaming": {
              "type": "boolean"
            },
            "bDisableFriendlyFire": {
              "type": "boolean"
            },
            "bDisableLootCrates": {
              "type": "boolean"
            },
            "bDisableStructurePlacementCollision": {
              "type": "boolean"
            },
            "bFlyerPlatformAllowUnalignedDinoBasing": {
              "type": "boolean"
            },
            "bIgnoreStructuresPreventionVolumes": {
              "type": "boolean"
            },
            "bIncreasePvPRespawnInterval": {
              "type": "boolean"
            },
            "bOnlyAllowSpecifiedEngrams": {
              "type": "boolean"
            },
            "bPassiveDefensesDamageRiderlessDinos": {
              "type": "boolean"
            },
            "bPvEAllowTribeWar": {
              "type": "boolean"
            },
            "bPvEAllowTribeWarCancel": {
              "type": "boolean"
            },
            "bPvEDisableFriendlyFire": {
              "type": "boolean"
            },
            "bShowCreativeMode": {
              "type": "boolean"
            },
            "bUseCorpseLocator": {
              "type": "boolean"
            },
            "bUseDinoLevelUpAnimations": {
              "type": "boolean"
            },
            "bUseSingleplayerSettings": {
              "type": "boolean"
            },
            "bUseTameLimitForStructuresOnly": {
              "type": "boolean"
            },
            "craftingSkillBonusMultiplier": {
              "type": "number"
            },
            "craftXPMultiplier": {
              "type": "number"
            },
            "cropDecaySpeedMultiplier": {
              "type": "number"
            },
            "cropGrowthSpeedMultiplier": {
              "type": "number"
            },
            "customRecipeEffectivenessMultiplier": {
              "type": "number"
            },
            "customRecipeSkillMultiplier": {
              "type": "number"
            },
            "destroyTamesOverLevelClamp": {
              "type": "number"
            },
            "dinoHarvestingDamageMultiplier": {
              "type": "number"
            },
            "dinoTurretDamageMultiplier": {
              "type": "number"
            },
            "eggHatchSpeedMultiplier": {
              "type": "number"
            },
            "fastDecayInterval": {
              "type": "number"
            },
            "fishingLootQualityMultiplier": {
              "type": "number"
            },
            "fuelConsumptionIntervalMultiplier": {
              "type": "number"
            },
            "genericXPMultiplier": {
              "type": "number"
            },
            "globalCorpseDecompositionTimeMultiplier": {
              "type": "number"
            },
            "globalItemDecompositionTimeMultiplier": {
              "type": "number"
            },
            "globalPoweredBatteryDurabilityDecreasePerSecond": {
              "type": "number"
            },
            "globalSpoilingTimeMultiplier": {
              "type": "number"
            },
            "hairGrowthSpeedMultiplier": {
              "type": "number"
            },
            "harvestXPMultiplier": {
              "type": "number"
            },
            "increasePvPRespawnIntervalBaseAmount": {
              "type": "number"
            },
            "increasePvPRespawnIntervalCheckPeriod": {
              "type": "number"
            },
            "increasePvPRespawnIntervalMultiplier": {
              "type": "number"
            },
            "killXPMultiplier": {
              "type": "number"
            },
            "layEggIntervalMultiplier": {
              "type": "number"
            },
            "limitNonPlayerDroppedItemsCount": {
              "type": "number"
            },
            "limitNonPlayerDroppedItemsRange": {
              "type": "number"
            },
            "matingIntervalMultiplier": {
              "type": "number"
            },
            "matingSpeedMultiplier": {
              "type": "number"
            },
            "MaxAlliancesPerTribe": {
              "type": "number"
            },
            "maxFallSpeedMultiplier": {
              "type": "number"
            },
            "maxNumberOfPlayersInTribe": {
              "type": "number"
            },
            "maxTribeLogs": {
              "type": "number"
            },
            "passiveTameIntervalMultiplier": {
              "type": "number"
            },
            "playerHarvestingDamageMultiplier": {
              "type": "number"
            },
            "poopIntervalMultiplier": {
              "type": "number"
            },
            "preventOfflinePvPConnectionInvincibleInterval": {
              "type": "number"
            },
            "pvPZoneStructureDamageMultiplier": {
              "type": "number"
            },
            "resourceNoReplenishRadiusPlayers": {
              "type": "number"
            },
            "resourceNoReplenishRadiusStructures": {
              "type": "number"
            },
            "specialXPMultiplier": {
              "type": "number"
            },
            "structureDamageRepairCooldown": {
              "type": "number"
            },
            "supplyCrateLootQualityMultiplier": {
              "type": "number"
            },
            "tamedDinoCharacterFoodDrainMultiplier": {
              "type": "number"
            },
            "tamedDinoTorporDrainMultiplier": {
              "type": "number"
            },
            "tribeSlotReuseCooldown": {
              "type": "number"
            },
            "useCorpseLifeSpanMultiplier": {
              "type": "number"
            },
            "wildDinoCharacterFoodDrainMultiplier": {
              "type": "number"
            },
            "WildDinoTorporDrainMultiplier": {
              "type": "number"
            },
            "bHardLimitTurretsInRange": {
              "type": "boolean"
            },
            "bLimitTurretsInRange": {
              "type": "boolean"
            },
            "limitTurretsNum": {
              "type": "number"
            },
            "limitTurretsRange": {
              "type": "number"
            },
            "adjustableMutagenSpawnDelayMultiplier": {
              "type": "number"
            },
            "baseHexagonRewardMultiplier": {
              "type": "number"
            },
            "bDisableHexagonStore": {
              "type": "boolean"
            },
            "bDisableDefaultMapItemSets": {
              "type": "boolean"
            },
            "bDisableGenesisMissions": {
              "type": "boolean"
            },
            "bDisableWorldBuffs": {
              "type": "boolean"
            },
            "bEnableWorldBuffScaling": {
              "type": "boolean"
            },
            "bGenesisUseStructuresPreventionVolumes": {
              "type": "boolean"
            },
            "bHexStoreAllowOnlyEngramTradeOption": {
              "type": "boolean"
            },
            "hexagonCostMultiplier": {
              "type": "number"
            },
            "worldBuffScalingEfficacy": {
              "type": "number"
            }
          },
          "required": [
            "autoPvEStartTimeSeconds",
            "autoPvEStopTimeSeconds",
            "babyCuddleGracePeriodMultiplier",
            "babyCuddleIntervalMultiplier",
            "babyCuddleLoseImprintQualitySpeedMultiplier",
            "babyFoodConsumptionSpeedMultiplier",
            "babyImprintAmountMultiplier",
            "babyImprintingStatScaleMultiplier",
            "babyMatureSpeedMultiplier",
            "bAllowUnclaimDinos",
            "bAllowCustomRecipes",
            "bAllowFlyerSpeedLeveling",
            "bAllowPlatformSaddleMultiFloors",
            "bAllowUnlimitedRespecs",
            "baseTemperatureMultiplier",
            "bAutoPvETimer",
            "bAutoPvEUseSystemTime",
            "bAutoUnlockAllEngrams",
            "bDisableDinoBreeding",
            "bDisableDinoRiding",
            "bDisableDinoTaming",
            "bDisableFriendlyFire",
            "bDisableLootCrates",
            "bDisableStructurePlacementCollision",
            "bFlyerPlatformAllowUnalignedDinoBasing",
            "bIgnoreStructuresPreventionVolumes",
            "bIncreasePvPRespawnInterval",
            "bOnlyAllowSpecifiedEngrams",
            "bPassiveDefensesDamageRiderlessDinos",
            "bPvEAllowTribeWar",
            "bPvEAllowTribeWarCancel",
            "bPvEDisableFriendlyFire",
            "bShowCreativeMode",
            "bUseCorpseLocator",
            "bUseDinoLevelUpAnimations",
            "bUseSingleplayerSettings",
            "bUseTameLimitForStructuresOnly",
            "craftingSkillBonusMultiplier",
            "craftXPMultiplier",
            "cropDecaySpeedMultiplier",
            "cropGrowthSpeedMultiplier",
            "customRecipeEffectivenessMultiplier",
            "customRecipeSkillMultiplier",
            "destroyTamesOverLevelClamp",
            "dinoHarvestingDamageMultiplier",
            "dinoTurretDamageMultiplier",
            "eggHatchSpeedMultiplier",
            "fastDecayInterval",
            "fishingLootQualityMultiplier",
            "fuelConsumptionIntervalMultiplier",
            "genericXPMultiplier",
            "globalCorpseDecompositionTimeMultiplier",
            "globalItemDecompositionTimeMultiplier",
            "globalPoweredBatteryDurabilityDecreasePerSecond",
            "globalSpoilingTimeMultiplier",
            "hairGrowthSpeedMultiplier",
            "harvestXPMultiplier",
            "increasePvPRespawnIntervalBaseAmount",
            "increasePvPRespawnIntervalCheckPeriod",
            "increasePvPRespawnIntervalMultiplier",
            "killXPMultiplier",
            "layEggIntervalMultiplier",
            "limitNonPlayerDroppedItemsCount",
            "limitNonPlayerDroppedItemsRange",
            "matingIntervalMultiplier",
            "matingSpeedMultiplier",
            "MaxAlliancesPerTribe",
            "maxFallSpeedMultiplier",
            "maxNumberOfPlayersInTribe",
            "maxTribeLogs",
            "passiveTameIntervalMultiplier",
            "playerHarvestingDamageMultiplier",
            "poopIntervalMultiplier",
            "preventOfflinePvPConnectionInvincibleInterval",
            "pvPZoneStructureDamageMultiplier",
            "resourceNoReplenishRadiusPlayers",
            "resourceNoReplenishRadiusStructures",
            "specialXPMultiplier",
            "structureDamageRepairCooldown",
            "supplyCrateLootQualityMultiplier",
            "tamedDinoCharacterFoodDrainMultiplier",
            "tamedDinoTorporDrainMultiplier",
            "tribeSlotReuseCooldown",
            "useCorpseLifeSpanMultiplier",
            "wildDinoCharacterFoodDrainMultiplier",
            "WildDinoTorporDrainMultiplier",
            "bHardLimitTurretsInRange",
            "bLimitTurretsInRange",
            "limitTurretsNum",
            "limitTurretsRange",
            "adjustableMutagenSpawnDelayMultiplier",
            "baseHexagonRewardMultiplier",
            "bDisableHexagonStore",
            "bDisableDefaultMapItemSets",
            "bDisableGenesisMissions",
            "bDisableWorldBuffs",
            "bEnableWorldBuffScaling",
            "bGenesisUseStructuresPreventionVolumes",
            "bHexStoreAllowOnlyEngramTradeOption",
            "hexagonCostMultiplier",
            "worldBuffScalingEfficacy"
          ]
        }
      },
      "required": [
        "ScriptShootergameShootergamemode"
      ]
    },
    "serverMap": {
      "type": "string"
    },
    "maxPlayers": {
      "type": "number"
    }
  },
  "required": [
    "disableUpdateOnStart",
    "restartOnServerQuit",
    "extraDashArgs",
    "extraQuestionmarkArguments",
    "mods",
    "id",
    "serverAlias",
    "serverPath",
    "serverName",
    "serverPassword",
    "adminPassword",
    "spectatorPassword",
    "ipAddress",
    "serverPort",
    "peerPort",
    "queryPort",
    "rconPort",
    "gameUserSettings",
    "game",
    "serverMap",
    "maxPlayers"
  ]
}```