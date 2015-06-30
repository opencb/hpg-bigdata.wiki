The 'sequence' command allows you to process FastQ sequence files both in a local scenario or in a Hadoop cluster.

Assuming you are in the _hpg-bigdata_ folder, type the following command to see the available _sequence_ sub-commands for the Hadoop scenario:

    $ build/bin/hpg-bigdata.sh sequence

    Usage:   hpg-bigdata.sh sequence <subcommand> [options]

    Subcommands:
         convert  Converts FastQ files to different big data formats such as Avro
         stats    Calculates different stats from sequencing data

For a local scenario, use the script _hpg-bigdata-local.sh_:

    $ build/bin/hpg-bigdata-local.sh sequence
    
    Usage:   hpg-bigdata-local.sh sequence <subcommand> [options]
    
    Subcommands:
         convert  Converts FastQ files to different big data formats such as Avro


##### Sub-command: _convert_

Converts FastQ files to different big data formats such as Avro and Parquet according to the GA4GH schema models. In the local scenario, only Avro is available.

Hadoop scenario:

    $ build/bin/hpg-bigdata.sh sequence convert -h
    
    Usage:   hpg-bigdata.sh sequence convert [options]
    
    Options:
          -x, --compression    STRING     Accepted values: snappy, deflate, bzip2, xz, null. Default: snappy [snappy]
          -L, --log-level      STRING     Set the level log, values: debug, info, warning, error, fatal [info]
          -h, --help                      This parameter prints this help [false]
              --conf           STRING     Set the configuration file [null]
          -v, --verbose        BOOLEAN    This parameter set the level of the logging [false]
        * -i, --input          STRING     HDFS input file in FastQ format [null]
        * -o, --output         STRING     HDFS output file to store the FastQ sequences according to the GA4GH/Avro model [null]

Example:

    $ hadoop fs -mkdir /test
    $ hadoop fs -copyFromLocal build/data/test.fq /test
    $ hadoop fs -ls /test
    Found 1 items
    -rw-r--r--   1 jtarraga supergroup      29290 2015-06-30 15:52 /test/test.fq
    $ hadoop fs -mkdir /out
    $ build/bin/hpg-bigdata.sh sequence convert -i /test/test.fq -o /out/test.fq.avro
    ...
    ...
            WRONG_REDUCE=0
    File Input Format Counters 
            Bytes Read=29290
    File Output Format Counters 
            Bytes Written=9912
    $ hadoop fs -ls /out/test.fq.avro
    Found 2 items
    -rw-r--r--   1 jtarraga supergroup          0 2015-06-30 15:54 /out/test.fq.avro/_SUCCESS
    -rw-r--r--   1 jtarraga supergroup       9912 2015-06-30 15:54 /out/test.fq.avro/part-r-00000.avro



The command **sequence** allows you to process FastQ sequences.save Fastq, SAM, BAM, VCF,... files as Avro files according to the GA4GH models. You can specify a compression method, e.g., deflate, snappy, bzip2.
The source files (Fastq, SAM, BAM...) have to be located in the local file system, on the other hand, destination files can be saved both in the local file system and in the Hadoop file system (HDFS), in the latter case, you must use the notation **hdfs://**
  
  Some examples using the test files in the folder data:
   
    $ ./hpg-bigdata-local.sh convert -c fastq2avro -i ../data/test.fq -o ../data/test.fq.avro -x snappy
    $ ./hpg-bigdata.sh convert -c fastq2avro -i hdfs://../data/test.fq -o hdfs://test.fq.hdfs.avro -x snappy
    
    $ ./hpg-bigdata-local.sh convert -c sam2avro -i ../data/test.sam -o ../data/test.sam.avro -x bzip2
    $ ./hpg-bigdata.sh convert -c sam2avro -i hdfs://../data/test.sam -o hdfs://test.sam.hdfs.avro -x bzip2
    
    $ ./hpg-bigdata-local.sh convert -c bam2avro -i ../data/test.bam -o ../data/test.bam.avro -x deflate
    $ ./hpg-bigdata.sh convert -c bam2avro -i hdfs://../data/test.bam -o hdfs://test.bam.hdfs.avro -x deflate

    $ ./hpg-bigdata-local.sh convert -c vcf2avro -i ../data/test.vcf -o test.vcf.avro -x snappy
    $ ./hpg-bigdata.sh convert -c vcf2avro -i hdfs://../data/test.vcf -o hdfs://test.vcf.gz.hdfs.avro -x snappy

  In addition, by using the command **convert**, you can save the Avro files as the original formats (Fastq, SAM, BAM...). In this case, the Avro files can be located both in the local file system and in the HDFS. 
  
  Some examples:
   
    $ ./hpg-bigdata-local.sh convert -c avro2fastq -i ../data/test.fq.avro -o ../data/test.fq.avro.fq
    $ ./hpg-bigdata.sh convert -c avro2fastq -i hdfs://../datat/est.fq.hdfs.avro -o ../data/test.fq.hdfs.avro.fq
    
    $ ./hpg-bigdata-local.sh convert -c avro2sam -i ../data/test.sam.avro -o ../data/test.sam.avro.sam
    $ ./hpg-bigdata.sh convert -c avro2sam -i hdfs://../data/test.sam.hdfs.avro -o ../data/test.sam.hdfs.avro.sam
    
    $ ./hpg-bigdata-local.sh convert -c avro2bam -i ../data/test.bam.avro -o ../data/test.sam.avro.bam
    $ ./hpg-bigdata.sh convert -c avro2bam -i hdfs://../data/test.bam.hdfs.avro -o ../data/test.bam.hdfs.avro.bam
   

##### _fastq_ command
  The command **fastq** allows you to compute some statistical values for a given Fastq file that must be stored in the Haddop/HDFS environment, and according to the GA4GH Avro models (Check the command **convert**)
  
  Some examples:
   
    $ ./hpg-bigdata.sh fastq --stats -i hdfs://test.fq.ga -o /tmp/stats-test.fq
    $ ./hpg-bigdata.sh fastq --kmers 7 -i hdfs://test.fq.ga -o /tmp/kmers-test.fq
    $ ./hpg-bigdata.sh fastq --stats --kmers 7 -i hdfs://test.fq.ga -o /tmp/stats-kmers-test.fq

##### _bam_ command
  The command **bam** allows you to compute some statistical values and the coverage or depth for a given BAM file that must be stored in the Haddop/HDFS environment, and according to the GA4GH Avro models (Check the command **convert**).

  Some examples:

    $ ./hpg-bigdata.sh bam --command stats -i hdfs:///test.bam.avro/part-r-00000.avro -o /tmp/bam-stats
    $ ./hpg-bigdata.sh bam --command depth -i hdfs:///test.bam.avro/part-r-00000.avro -o /tmp/bam-stats
