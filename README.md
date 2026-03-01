D1  
Train: 3698 sentences | 77918 tokens  
Val  : 462 sentences | 10264 tokens  
Test : 463 sentences | 9656 tokens  
vocab_size: 5353  

D2  
min_freq: 2  
vocab_size: 5353  
Top 20 tokens (train):  
         the  5072  
         bos  3698  
         eos  3698  
          of  2321  
         and  1740  
           a  1710  
          to  1649  
          in  1592  
         for  787  
        that  644  
          is  575  
         was  566  
          on  538  
          at  531  
          he  509  
          be  455  
        with  432  
          by  398  
          as  395  
        said  373  

B2  
Total number of model parameters: 2159721  
Chosen Hyperparameters  
embedding dimension: 128  
hidden dimension: 256  
number of layers: 1  
learning rate: 1e-3  
sequence length: 30  

B4  
Final Perplexity: 1.032035881330183  
It is lower than the n-gram model and it is because the RNN model usually better captures long-term dependency with a longer sequence length.  
