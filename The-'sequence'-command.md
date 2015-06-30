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
    $ hadoop fs -ls /out/test.fq.avro
    Found 2 items
    -rw-r--r--   1 jtarraga supergroup          0 2015-06-30 15:54 /out/test.fq.avro/_SUCCESS
    -rw-r--r--   1 jtarraga supergroup       9912 2015-06-30 15:54 /out/test.fq.avro/part-r-00000.avro


Local scenario:

    $ build/bin/hpg-bigdata-local.sh sequence convert -h
    
    Usage:   hpg-bigdata-local.sh sequence convert [options]
    
    Options:
          --conf           STRING     Set the configuration file [null]
      -x, --compression    STRING     Accepted values: snappy, deflate, bzip2, xz, null. Default: snappy [snappy]
      -v, --verbose        BOOLEAN    This parameter set the level of the logging [false]
      -h, --help                      This parameter prints this help [false]
    * -i, --input          STRING     Local input file in FastQ format [null]
      -L, --log-level      STRING     Set the level log, values: debug, info, warning, error, fatal [info]
    * -o, --output         STRING     Local output file to store the FastQ sequences according to the GA4GH/Avro model [null]

Example:

    $ mkdir /tmp/out
    $ build/bin/hpg-bigdata-local.sh sequence convert -i build/data/test.fq -o /tmp/out/test.fq.avro
    $ ls -ltr /tmp/out/test.fq.avro 
    -rw-rw-r-- 1 jtarraga jtarraga 9924 jun 30 16:00 /tmp/out/test.fq.avro



##### Sub-command: _stats_

Hadoop scenario:

    $ build/bin/hpg-bigdata.sh sequence stats -h

    Usage:   hpg-bigdata.sh sequence stats [options]
    
    Options:
        * -o, --output         STRING     Local output directory to save stats results in JSON format  [null]
        * -i, --input          STRING     HDFS input file containing the FastQ sequences stored according to the GA4GH/Avro model) [null]
          -L, --log-level      STRING     Set the level log, values: debug, info, warning, error, fatal [info]
          -h, --help                      This parameter prints this help [false]
              --conf           STRING     Set the configuration file [null]
          -k, --kmers          INTEGER    Compute k-mers (according to the indicated length) [0]
          -v, --verbose        BOOLEAN    This parameter set the level of the logging [false]

Example:

    $ mkdir /tmp/out-fastq-stats]
    $ build/bin/hpg-bigdata.sh sequence stats -i /out/test.fq.avro/part-r-00000.avro -o /tmp/out-fastq-stats/ --kmers 7
    ...
    ...
    $ ls -ltr /tmp/out-fastq-stats/
    total 8
    -rw-r--r-- 1 jtarraga jtarraga 5813 jun 30 16:07 stats.json
    $ cat /tmp/out-fastq-stats/stats.json 
    {"num_reads": 100, "num_A": 3662, "num_T": 3756, "num_G": 2567, "num_C": 2515, "num_N": 0, "min_length": 125, "mean_length": 125, "max_length": 125, "mean_qual": 63, "length_map_size": 1, "length_map_values": [[125, 100]], "info_map_size": 125, "info_map_values": [[0, 31, 28, 18, 23, 0, 63.0], [1, 26, 36, 16, 22, 0, 63.0], [2, 34, 33, 14, 19, 0, 63.0], [3, 23, 33, 24, 20, 0, 63.0], [4, 27, 29, 19, 25, 0, 63.0], [5, 28, 25, 25, 22, 0, 63.0], [6, 29, 32, 22, 17, 0, 63.0], [7, 30, 27, 26, 17, 0, 63.0], [8, 30, 34, 21, 15, 0, 63.0], [9, 34, 33, 11, 22, 0, 63.0], [10, 30, 27, 25, 18, 0, 63.0], [11, 35, 2
....
0, 63.0], [123, 29, 26, 30, 15, 0, 63.0], [124, 30, 32, 18, 20, 0, 63.0]], "kmers": {"kvalue": 7, "kmers_values": [["AAAAAAA", 76], ["TTTTTTT", 32], ["ATATATA", 14], ["TAAAAAA", 14], ["AAGAAAA", 13], ["GTTTTTT", 12], ["TTTTTTG", 12], ["AAAGAAA", 12], ["TATATAT", 12], ["AAAAGAA", 11], ["TTGTTTT", 11], ["TTATTTT", 11], ["TTTGTTT", 11], ["CACTGCA", 10], ["TTTATTT", 10], ["TTTTTGT", 9], ["ACACACA", 9], ["ATT
...
], ["TTTTAAC", 5], ["CAAAAAT", 5], ["ATTTTTT", 5], ["TTCCTCT", 5], ["ATTTTGA", 5], ["ACATTTA", 5]]}}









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
