## Introduction ##

To run AltAnalyze from command-line, you will need to have installed AltAnalyze and make sure the source code is in the AltAnalyze program main directory. If you have downloaded the python-source code or Linux version, this will be the case, otherwise, you will need to copy the contents of the folder "Source\_code" to the parent AltAnalyze directory. Before supplying the command-line argument to this program, you will need to open a command prompt and change to the directory with the AltAnalyze source code. The below instructions are designed for an LSF cluster.

_**Generate BAM files from FASTQ files using STAR - ideally with strand predictions**_

Run the below or similar (for i in *_read1_*.fastq.gz; do ./STARhg38.sh $i | bsub; done)

```javascript
FASTQ1=$1
FASTQ2=${FASTQ1/_read1/_read2}
SAMPLE=$(basename $FASTQ1 .fastq.gz)

DIR=$(pwd)

cat <<EOF
#BSUB -L /bin/bash
#BSUB -W 10:00
#BSUB -n 4
#BSUB -R "span[ptile=4]"
#BSUB -M 98000
#BSUB -J $SAMPLE

cd $DIR
module load STAR/2.6.1

STAR --genomeDir /data/Hs/Grch38-STAR-index --readFilesIn $FASTQ1 $FASTQ2 --readFilesCommand gunzip -c --outFileNamePrefix $DIR/$SAMPLE --runThreadN 4 --outSAMstrandField intronMotif --outSAMtype BAM SortedByCoordinate --sjdbGTFfile /data/Hs/Star-Index-GRCH38/Homo_sapiens.GRCh38.85.gtf --limitBAMsortRAM 97417671648
EOF
```

_**Downloading and installing a species specific database (human)**_

```javascript
module load python/2.7.5
python AltAnalyze.py --species Hs --update Official --version EnsMart100 
--additional all
```


_**Exporting a Junction and Intron BED reference file for BedTools**_

_**Analyzing  BED files – RNASeq Junction Bed files using default options**_

```javascript
python AltAnalyze.py --species Hs --platform RNASeq --bedDir "C:/BEDFiles"
  --groupdir "C:/BEDFiles/groups.hESC_differentiation.txt"
  --compdir "C:/BEDFiles/comps.hESC_differentiation.txt" --output "C:/BEDFiles"
  --expname "hESC_differentiation"
```

_**Analyzing  BED files – RNASeq Junction Bed files using custom options**_

_Note: before running the below command, you will need to have created and saved the groups and comps files to the ExpressionInput directory. See [here](ManualGroupsCompsCreation) for instructions._

```javascript
python AltAnalyze.py --species Hs --platform RNASeq --bedDir "C:/BEDFiles"
  --groupdir "C:/BEDFiles/ExpressionInput/groups.hESC_differentiation.txt"
  --compdir "C:/BEDFiles/ExpressionInput/comps.hESC_differentiation.txt"
  --output "C:/BEDFiles" --expname "hESC_differentiation"
```

For details on how to format generate and format the input text files, go [here](ObtainingRNASeqInputs).
