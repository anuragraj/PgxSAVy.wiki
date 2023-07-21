```
        ============================================================
                 ____             ____    ___     __
                |  _ \ __ ___  __/ ___|  / \ \   / /   _
                | |_) / _` \ \/ /\___ \ / _ \ \ / / | | |
                |  __/ (_| |>  <  ___) / ___ \ V /| |_| |
                |_|   \__, /_/\_\|____/_/   \_\_/  \__, |
                      |___/                        |___/
                           Variant Peptides Scoring
          (Annotating the variant peptides using VAS scoring)
                                Version: 1.0
        ============================================================
-------------------------------------------------------------------------------------
Program:    PgxSAVy.pl (1.0)
Purpose:    Annotating the variant peptides using VAS scoring.
            Specify a path for file containing variant peptides details and spectra file.

Usage:      PgxSAVy.pl [options] <variant_search_file> <MGF_file>

Options:
            -s <int>        : Search result type (default: 1)
            -e <int>        : Search engine count (default: 1)
            -t <float>      : Fragment tolerance in Da (default: 0.5)
            -f <int>        : Fixed modification (default: 3)
            -v <int>        : Variable modification (default: 1)
            -i <int>        : Instrument type (default: 6)
            -p <int>        : Peak threshold (default: 0)
            -m <int>        : Minimum peak (default: 7)
            -b <True|False> : BioAnnotation check (default: TRUE)
            -a <Filename>   : BioAnnotation database file name (default: homo_sapiens_variation.txt)
            -d <True|False> : Keep duplicates (default: FALSE)
            -o <Filename>   : Output file name (default: InputFile_VAS_score_jobtime.tsv)
            -h              : print this usage statement
-------------------------------------------------------------------------------------
