## Supervised Nested Latent Dirichlet Allocation (SNLDA)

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
> java -Xmx10000M -Xms10000M -cp "dist/segan.jar:lib/*" sampler.supervised.regression.SNLDA --dataset amazon-data --word-voc-file demo/amazon-data/format-binary/amazon-data.wvoc --word-file demo/amazon-data/format-binary/amazon-data.dat --info-file demo/amazon-data/format-binary/amazon-data.docinfo --output-folder demo/amazon-data/model-binary --Ks 10,3 --burnIn 500 --maxIter 1000 --sampleLag 50 --report 25 --init random --alphas 0.1,0.1 --betas 1.0,0.5,0.1 --gamma-means 0.2,0.2 --gamma-scales 100,10 --mu 0.0 --sigmas 0.5,2.5 -v -d -binary -train

### 5. Test
> java -Xmx10000M -Xms10000M -cp "dist/segan.jar:lib/*" sampler.supervised.regression.SNLDA --dataset amazon-data --word-voc-file demo/amazon-data/format-binary/amazon-data.wvoc --word-file demo/amazon-data/format-binary/amazon-data.dat --output-folder demo/amazon-data/model-binary --Ks 10,3 --burnIn 500 --maxIter 1000 --sampleLag 50 --report 25 --init random --alphas 0.1,0.1 --betas 1.0,0.5,0.1 --gamma-means 0.2,0.2 --gamma-scales 100,10 --mu 0.0 --sigmas 0.5,2.5 -v -d -binary -test
