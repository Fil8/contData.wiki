```
contData
 |  
 └── Core
 |      |
 |      | ... labels: Tot, Beam, Out
 |      | ... aut: Orig, OrigNo1030, ALall, Syn, SynNo1030
 |      | ... synMod: CI, CIOFF
 |      |
 |      └── inIms
 |      |      |  Input `.fits` files 
 |      |      └── CONVL 
 |      |              | regridded input files (for aut=Syn,SynNo1030)
 |      |              | CONVL_tel_freq.fits (input for analysis)
 |      └── tabIn
 |      |      | CoreFileNames+aut+.tbl
 |      |      | maps_filenames.def
 |      |
 |      └── tabOut
 |      |      | Flux density output tables
 |      |      | coreTotFlux+aut+.tbl
 |      |      | coreBeamFluxes+aut+.tbl
 |      |      | CoreOutFluxes+aut+.tbl
 |      |      | synageFlCoreBeam+aut+.tbl
 |      |      | synageFlCoreOut+aut+.tbl
 |      |
 |      └── synIn
 |      |      | SYNAGE input flux density tables 
 |      |      | synageFlux+label+aut+.tbl
 |      |      | synageFlux+label+aut+.tbl
 |      |
 |      └── synOut
 |      |      | SYNAGE output tables 
 |      |      | core+label+aut+synMod.tbl
 |      |
 |      └── synScripts
 |      |      | SYNAGE scripts for analysis
 |      |      | synCore+label+aut+.script
 |      |
 |      └── coreFigs
 |      |      | coreJets+aut.png
 |      |      | coreJetsMod+aut.png
 |      |      | coreMod+aut.png
 |      |      | jetsMod+aut.png
 |      |      | coreIms.png
 |      |     
 |      └── tmpS
 |             | fileID+_mask.fits
 |
 └── Lobes
 |      └── inIms
 |      |      |  Input `.fits` files 
 |      |      └── CONVL 
 |      |             | regridded input files
 |      |             | CONVL_tel_freq.fits 
 |      |             | FINAL_tel_freq.fits (input for analysis)
 |      |
 |      └── tabIn
 |      |      |  OutputTables 
 |      |
 |      └── tabOut
 |      |      |  inTables 
 |      | 
 |      └── synScripts
 |      |      |  synage scripts for analysis 
 |      |      
 |      └── ToT
 |      |      └── synOut
 |      |              | ToTCI_stats/fit
 |      |              | ToTCIOFF_stats/fit
 |      └── ELobe
 |      |      └── synOut
 |      |              | ELobeCI_stats/fit
 |      |              | ELobeCIOFF_stats/fit
 |      └── WLobe
 |      |      └── synOut
 |      |              | WLobeCI_stats/fit
 |      |              | WLobeCIOFF_stats/fit
 |      |
 |      └── sedFigs
 |      |      | .png of SED of each component
 |      |      | .png of SED of all components together
 |      |      └── pixFigs
 |      |              | images of SED for chosen pixels
              


```
