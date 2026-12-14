lr=0.0005  batch=7   R²_train=0.966  R²_val=0.803 ± 0.058
lr=0.0005  batch=13  R²_train=0.965  R²_val=0.811 ± 0.063
lr=0.001   batch=7   R²_train=0.970  R²_val=0.765 ± 0.118
lr=0.001   batch=13  R²_train=0.968  R²_val=0.828 ± 0.035
lr=0.002   batch=7   R²_train=0.969  R²_val=0.761 ± 0.124
lr=0.002   batch=13  R²_train=0.968  R²_val=0.805 ± 0.094

Top (choix sur la validation) :
    lr  batch  r2_train  r2_val  r2_val_std  mse_val
0.0010     13    0.9685  0.8285      0.0348  11.2895
0.0005     13    0.9645  0.8111      0.0627  12.3887
0.0020     13    0.9677  0.8047      0.0937  12.6414
0.0005      7    0.9658  0.8030      0.0582  12.9261
0.0010      7    0.9697  0.7650      0.1183  15.2520

Meilleurs : lr=0.001, batch=13
R² (test):   0.8565613559564061
MAE (test):  2.313903106566398
RMSE (test): 3.01921791778683