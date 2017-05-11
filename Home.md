# Welcome to the ENTAILMENT wiki!

## Step 1:
Download SNLI:  
https://nlp.stanford.edu/projects/snli
Download the zip folder. Unzip it to the location /ENTAILMENT/snli_1.0/

## Step 2:
Run parse_preprocessor.py in /ENTAILMENT/code:
python parse_preprocessor -h, --help for help
python parse_preprocessor -j JSON_DIR, --json JSON_DIR: Root directory path of json splits
python parse_preprocessor -s, --split: Preprocessor split options: train, dev, test
Run this code for all 3 cases with -s, i.e:
python parse_preprocessor -s train
python parse_preprocessor -s dev
python parse_preprocessor -s test

This step creates 3 files in /ENTAILMENT/code/data directory, namely snli_processed_dev.txt, snli_processed_dev.txt, snli_processed_test.txt.

## Step 3:
Run vocabulary.py in /ENTAILMENT/code. This creates 3 "mapped" files corresponding to each of the above 3 files.

## Step 4:
Run model.py as-
python model.py config.ini <train/test> <name of mapped file>
The models are stored in /ENTAILMENT/code/dumps folder provided in the path of the config file.

E.g:
python model.py config.ini train ./data/snli_mapped_train.txt or
python model.py config.ini test ./data/snli_mapped_test.txt

Resource used from: Stanford Natural Language Processing Group https://nlp.stanford.edu/projects/snli