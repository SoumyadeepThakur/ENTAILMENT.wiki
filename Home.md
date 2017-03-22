# Welcome to the ENTAILMENT wiki!

## Step 1:
Download SNLI:  
https://nlp.stanford.edu/projects/snli
Download the zip folder. Unzip it to the location /ENTAILMENT/snli_1.0/

## Step 2:
Run parse_preprocessor.py in /ENTAILMENT/code:
python parse_preprocessor -h, --help for help
python parse_preprocessor -j JSON_DIR, --json JSON_DIR: Root directory path od json splits
python parse_preprocessor -s, --split: Preprocessor split options: train, dev, test
Run this code for all 3 cases with -s, i.e:
python parse_preprocessor -s dev
python parse_preprocessor -s train
python parse_preprocessor -s test

## Step 3:
Run vocabulary.py in /ENTAILMENT/code