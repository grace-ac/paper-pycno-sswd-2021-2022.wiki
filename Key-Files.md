This wiki contains links to the key data files for this project. 

# Genomic Files
## _P. helianthoides_ genome page from NCBI: [here](https://www.ncbi.nlm.nih.gov/datasets/taxonomy/7614/)  
The downloaded genome from the dataset lives on Raven in:   
`/home/shared/8TB_HDD_02/graceac9/GitHub/paper-pycno-sswd-2021-2022/data/ncbi_dataset/data/GCA_032158295.1/GCA_032158295.1_ASM3215829v1_genomic.fna` and the head of the file looks like this:   
```
>CM063243.1 Pycnopodia helianthoides isolate M0D057908R chromosome 1, whole genome shotgun sequence
gttaaaataatttgaatattgGATTAGTTTCAAACCCTCCCAGATCCTTCTAGATCCTCTTTGTTGAAATacaggattca
gaaggactgagggctgtaggcccaaatgacagttgcttatcactgggtcaggcatacagTAGGGCAGatgggtgatggga
```


## _P. helianthoides_ genome gene predictions from Dryad: [here](https://datadryad.org/stash/dataset/doi:10.5061/dryad.51c59zwfd)
Scheibelhut et. al 2023   
though all of these files appear to be transcripts as each gene ends in a ".t#'. 
### augustus.hints.aa   
```
>g3450.t1
MNYRTDDEIYEDEVDEETKLHHRIDERGVNGTDSRDEPTRVPPAKQLKIQAPVLASRLQL
EAVRRPHPPPLHPPQIHLYLEPHLEALQQRCDSYKGIVG*
```
### augustus.hints.codingseq 
```
>g3450.t1
ATGAACTACCGGACTGATGATGAAATATATGAAGATGAGGTGGACGAGGAGACAAAACTG
CATCACAGAATTGATGAGCGTGGAGTGAACGGAACTGATTCTCGAGATGAACCAACAAGA
```

### augustus.hints.gtf 
```
pycn_heli.0392	AUGUSTUS	gene	1	4781	0.95	+	.	g1
pycn_heli.0392	AUGUSTUS	transcript	1	4781	0.95	+	g1.t1
pycn_heli.0392	AUGUSTUS	intron	1	4506	0.95	+	.	transcript_id "g1.t1"; gene_id "g1";
```

### interproscan.gff3
```
##gff-version 3
##feature-ontology http://song.cvs.sourceforge.net/viewvc/song/ontology/sofa.obo?revision=1.269
##interproscan-version 5.61-93.0
```

### interproscan.tsv
```
g3531.t1	e585d160537c159881dfb8cf27e10150	635	CDD	cd13970ABC1_ADCK3	288	537	2.58694E-146	T	19-04-2023	IPR034646	ADCK3-like domain	-
g3531.t1	e585d160537c159881dfb8cf27e10150	635	PANTHER	PTHR43851	-	6	633	8.3E-243	T	19-04-2023	-	-
g3531.t1	e585d160537c159881dfb8cf27e10150	635	MobiDBLite	mobidb-lite	consensus disorder prediction	151	176	-	T	19-04-2023	-	-
```

# Project Sequence trimmed reads:    
Summer 2021 trimmed RNAseq reads (Raven):     
`/home/shared/8TB_HDD_02/graceac9/data/pycno2021`   

Summer 2022 trimmed RNAseq reads (Raven):      
`/home/shared/8TB_HDD_02/graceac9/data/pycno2022`

