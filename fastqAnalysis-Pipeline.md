# fastqAnalysis Program

The fastqAnalysis script is a simple Seq data analysis pipeline written in Python3. It will map fastq files to the user-specified genome using Bowtie2 and output both sorted .bam files and normalized wiggle files that can be visualized in MochiView. 

Pipeline:
1) Users should normalize all fastq file names. The script will be expecting paired-end reads with format:
      <sampleName1>_R1.fq
      <sampleName1>_R2.fq
      <sampleName2>_R1.fq
      <sampleName2>_R2.fq
      <i>Place all files in a folder named "fastq" in the same directory as the fastqAnalysis.py script.</i>
2) If needed, create a genome for your model organism:
      - Use bowtie2-build <fasta_file_path> <chosen_genome_name>
      - place the resulting files into the folder named genomefiles
      - Create a .saf file for your genome by opening an existing .saf file and saving it as <chosen_genome_name>.saf
      - Download a features file from NCBI genome (example using bacteria):
             - https://www.ncbi.nlm.nih.gov/genome/browse#!/overview/
             - Enter your species name and click enter
             - Click "prokaryotes", NOT the species name link
             - Find your species and under the Accession tab, click the link formatted like "GCA_ ..."
             - Click the link for the FTP Directory for Genbank on the right
             - Click the link that ends with "_feature_table.txt.gz"
             - After downloading, open the file in excel
             - Copy/Paste the coordinates, systematic gene name, and strand information columns into the .saf file.
             - Make sure the new .saf file is in the genomefiles folder
      - Create .mochi formatted gene coordinates files for later use:
             - Copy an existing .mochi file as <chosen_genome_name>.mochi
             - Copy/Paste feature information from your features file into the .mochi file and save.
3) Execute the mapping program:
      <i>python fastqAnalysis_v8.py</i>

      

