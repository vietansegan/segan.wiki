### 1. Model Description
TBD

### 2. Implementation
`sampler.supervised.regression.SNLDA`

### 3. Input Data
#### Text data with continuous responses
TBD
#### Text data with binary responses
TBD

### 4. Train
> java -Xmx10000M -Xms10000M -cp "dist/segan.jar:lib/*" sampler.supervised.regression.SNLDA --dataset amazon-data --word-voc-file demo/amazon-data/format-binary/amazon-data.wvoc --word-file demo/amazon-data/format-binary/amazon-data.dat --info-file demo/amazon-data/format-binary/amazon-data.docinfo --output-folder demo/amazon-data/model-binary --Ks 15,3 --burnIn 50 --maxIter 100 --sampleLag 10 --report 5 --init random --alphas 0.1,0.1 --betas 1.0,0.5,0.1 --pis 0.2,0.2 --gammas 100,10 --mu 0.0 --sigmas 0.01,2.5,5.0 -v -d -binary -train

Notes:
- For continuous response variable, do not include `-binary`

### 5. Test
> java -Xmx10000M -Xms10000M -cp "dist/segan.jar:lib/*" sampler.supervised.regression.SNLDA --dataset amazon-data --word-voc-file demo/amazon-data/format-binary/amazon-data.wvoc --word-file demo/amazon-data/format-binary/amazon-data.dat --output-folder demo/amazon-data/model-binary --Ks 15,3 --burnIn 50 --maxIter 100 --sampleLag 10 --report 5 --init random --alphas 0.1,0.1 --betas 1.0,0.5,0.1 --pis 0.2,0.2 --gammas 100,10 --mu 0.0 --sigmas 0.01,2.5,5.0 -v -d -binary -test

### 6. Output
The topic hierarchy is outputed to 'top-words.txt'. In this file, each line correponds to a node in the tree, with the following format:
`<node_id> (<iteration_created>; <number_of_tokens_assigned>; <regression_parameter_learned>) <list_of_top_words>`

For example, `0:0 (-1; 26431; 1.972) camera len pictur canon shot remot lens photo filter set shoot monitor flash qualiti`

- '0:0': the node id
- '-1': the iteration that this node is created (used mainly for the non-parametric version where nodes can be created/deleted during the sampling process)
- '26431': number of tokens assigned to this node when the tree is outputed
- '1.972': the regression parameter learned at this node

