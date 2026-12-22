# lfm2.5-350M_UNSW-NB15_classifier
Link to classifier on hugging face

model and weights stored on

****************************************************************
[sguilas/unsw_nb15_classifier](https://huggingface.co/sguilas/unsw_nb15_classifier/tree/main)
****************************************************************

Local test results on 200 flows from Balanced 30k UNSW NB15:

    BINARY     (normal vs attack): acc=0.88  P=0.8841  R=0.8822  F1=0.88  (n=200)
      class            support  correct    prec     rec      f1
      attack                96       90  0.8333  0.9375  0.8824
      normal               104       86  0.9348  0.8269  0.8776

    MULTICLASS (attack type): acc=0.77  P=0.4905  R=0.5516  F1=0.5045  (n=200)
        class            support  correct    prec     rec      f1
        analysis               1        0     0.0     0.0     0.0
        backdoor               2        0     0.0     0.0     0.0
        dos                    9        0     0.0     0.0     0.0
        exploits              37       35  0.6364  0.9459  0.7609
        fuzzers               24       15  0.4545   0.625  0.5263
        generic               10        9     1.0     0.9  0.9474
        normal               104       86  0.9348  0.8269  0.8776
        reconnaissance        12        8  0.8889  0.6667  0.7619
        shellcode              1        1     0.5     1.0  0.6667
  
    [main] parse failures: 0/200
