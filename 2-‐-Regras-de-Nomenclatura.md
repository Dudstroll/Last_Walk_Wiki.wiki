***
![RegrasDeNomenclatura](https://github.com/user-attachments/assets/71340601-97e5-4893-9467-7930467ded0e)

Para facilitar a organização e localização dos arquivos dentro do projeto, utilizamos as regras de convenção húngara adotadas pela própria EpicGames. Como tal, todo arquivo tem uma **TAG** antes de seu nome que é utilizada para diferenciar o arquivo pelo seu tipo de utilização, exemplo: `T_TexturaObjeto01`.
<br /><br />

Para nomeação dos componentes siga a seguinte composição: **(PREFIXO)__(NomeDoArquivo)(NumeroÍndice)(LetraVariação)__(SUFIXO)** ou **(PREFIXO)__(NomeDoArquivo)(NumeroÍndice)_(SUFIXO)(LetraVariação)__(SUFIXO)**.
* **PREFIXO:** Corresponde a uma TAG das presentes abaixo.
* **NomeDoArquivo:** Corresponde ao nome do objeto em si.
* **NumeroÍndice:** Presente quando existe mais de um tipo do objeto com mesmo nome ou correspondente ao mesmo objeto. Deve se usar numeração como: 01, 02, 15 e etc...
* **LetraVariação:** Presente quando existe variação do mesmo objeto como por exemplo um objeto em estado perfeito, danificado e destruído. Deve-se usar letras em maiúsculo como: A, B, C e etc...
* **SUFIXO:** Presente quando existe categorias do mesmo objeto como por exemplo uma textura que pode ser Albedo, Normal, ChannelPack e etc. Deve-se usar o Sufixo presenta na lista abaixo.
<br /><br />

Exemplos: 
* SM_WoodCrateSmall01
* M_BarrelLarge03_B
* T_Castle01_WallA_NM
***

## Props Models
* Static Meshes: `SM_`
* Texture: `T_`
* Virtual Texture: `VT_`
* Material: `M_`
* Material Instance: `MI_`
* Skeleton: `SK_`
* Skeletal Meshes: `SKM_`

## PBR Texture sufix:
* Albedo Map: `_AL`
* Normal Map: `_NM`
* ChannelPack Map: `_CP`
* Height Map: `_HG`
* Mask Map: `_MK`

## Objects sufix:
* Vegetation Flower: `_Flower` 
* Vegetation Stamen: `_Stamen` 
* Vegetation Leaves: `_Leaves` 
* Vegetation Trunk: `_Trunk` 

## Animation
* Animations: `AN_`
* Animation Offset: `ANO_`
* Animation Composite: `ANC_`
* Animation Layer Interface: `ANL_`
* Animation Montage: `ANM_`
* Animation Sequence: `ANS_`
* Animation Blueprint: `ABP_`
* Blend Space: `BS_`
* Pose Search Database: `PSD_`
* Pose Search Normalization Set: `PSN_`
* Pose Search Schema: `PSS_`
* Mirror Data Table: `MDT_`
* Pose Asset: `PA_`
* Animation Sharing Setup: `ASH_`
* Bone Compression Settings: `BCS_`
* Curve Compression Settings: `CCS_`
* Control Rig: `CTR_`
* Control Rig Shape Library: `CRSL_`
* IK Rig: `IK_`
* IK Retargeter: `RTG_`
* Sub UV Animation: `SUVA_`

## Materials Shaders
* Material Function: `MF_`
* Material Function Instance: `MFI_`
* Material Layer: `ML_`
* Material Layer Instance: `MLI_`
* Material Layer Bland: `MLB_`
* Material Layer Blend Instance: `MLBI_`
* Material Parameter Collection: `MPC_`
* Surface Profile: `SFP_`

## Advanced Textures
* Texture Light Profile: `TLP_`
* 2D Array Render Target: `ART_`
* Canvas Render Target: `CRT_`
* Media Texture: `MT_`
* Render Target: `RT_`
* Runtime Virtual Texture: `RVT_`
* Texture 2D Array: `T2R_`
* Texture Cube Array: `TCA_`
* Volume Render Target: `VRT_`
* Volume Texture: `VLT_`

## FX
* PostProcess LUTs: `LUT_`
* Niagara Emitter: `NE_`
* Niagara System: `NS_`
* Niagara Effect Type: `NFT_`
* Niagara Parameter Collection: `NPC_`
* Niagara Parameter Collection Instance: `NPCI_`
* Niagara Parameter Definitions: `NPD_`
* Niagara Simulation Cache: `NSC_`
* Niagara Validation Rule Set: `NVRS_`

## Media
* File Media Source: `FMS_`
* Img Media Source: `IMS_`
* Media Player: `MP_`
* Media Playlist: `MPL_`
* Platform Media Source: `PMS_`
* Stream Media Source: `SMS_`

## Physics
* Chaos Cache Collection: `CCC_`
* Chaos Solver: `CS_`
* Dataflow Graph: `DG_`
* Geometry Collection: `GC_`
* Geometry Collection Cache: `GCC_`
* Physical Material: `PM_`
* Physical Material Mask: `PMM_`
* Physics Asset: `PHA_`

## Audio
* Sound Wave: `SW_`
* MetaSound Source: `MTS_`
* Sound Cue: `SCU_`
* Synesthesia NRT: `NRT_`
* Synesthesia NRT Settings: `NTRS_`
* Synesthesia Settings: `SS_`
* Sound Class: `SC_`
* Sound Class Mix: `SCM_`
* Dialogue Voice: `DV_`
* Dialogue Wave: `DW_`
* Reverb Effect: `RE_`
* Source Effect Preset: `SEP_`
* Source Effect Preset Chain: `SEPC_`
* Submix Effect Preset: `SBEP_`
* MetaSound Patch: `MSP_`
* Audio Bus: `AUB_`
* Source Bus: `SB_`
* Endpoint Submix: `ES_`
* Sound Concurrency: `SCN_`
* Sound Submix: `SSM_`
* Soundfield Endpoint Submix: `SES_`
* Soundfield Submix: `SFS_`
* Resonance Audio Reverb Settings: `RARS_`
* Resonance Audio Spatialization Settings: `RASS_`
* Sound Attenuation: `SA_`
* Modular Synth Preset Bank: `MSPB_`
* Mono Wave Table Synth Preset Bank: `MWPB_`
* WaveTable Bank: `WB_`

## Level, Terrain and Foliage
* Level: `MAP_`
* Landscape Layer: `LL_`
* Level Variant Sets: `LVS_`
* Actor Foliage: `AF_`
* Landscape Grass Type: `LGT_`
* Static Mesh Foliage: `SMF_`

## Miscellaneous
* Composite Curve Table: `CCT_`
* Composite Data Table: `CDT_`
* Curve: `C_`
* Curve Atlas: `CA_`
* Color Curve: `CC_`
* Curve Table: `CT_`
* Chooser Table: `CHT`
* Data Asset: `DA_`
* Data Layer: `DL_`
* Data Table: `DT_`
* Haptic Feedback Buffer: `HFB_`
* Haptic Feedback Curve: `HFC_`
* Haptic Feedback Sound Wave: `HFSW_`
* HLOD Layer: `HLOD_`
* Interchange Import Test Plan: `IITP_`
* Interchange Pipeline: `IP_`
* Interchange Python Pipeline: `IPP_`
* Preview Mesh Collection: `PMC_`
* Touch Interface Setup: `TIS_`

## Input
* Input Actions: `IA_`
* Input Mapping Context: `IMC_`
* Force Feedback Attenuation `FFA_`
* Force Feedback Effect: `FFE_`

## Programming
* C++ Code: `CD_`
* C++ Interface: `ICD_`
* C++ Enum: `ECD_`
* C++ Struct: `SCD_`
* C++ GameMode: `GMCD_`
* Blueprint Class: `BP_`
* GameMode: `GM_`
* Blueprint Function Library: `FLBP_`
* Blueprint Interface: `IBP_`
* Blueprint Macro Library: `MLBP_`
* Enumeration: `EBP_`
* Interchange Blueprint Pipeline Base: `IPBBP_`
* Structure: `SBP_`
* String Table: `STBP_`
* Object Library: `OL_`
* Editor Utility Blueprint: `EUBP_`
* Behavior Tree: `BT_`
* Blackboard: `B_`
* Environment Query `EQ_`


## User Interface
* Font: `F_`
* Image: `IMG_`
* Icon: `ICON_`
* Slate Brush: `SLB_`
* Slate Vector Art Data: `SVAD_`
* Slate Widget Style: `SWS_`
* Level: `UMAP_`
* Widget Blueprint: `UI_`
***
