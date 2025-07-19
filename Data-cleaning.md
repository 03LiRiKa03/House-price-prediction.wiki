

## Missing values in train data:
* PoolQC          1453
* MiscFeature     1406
* Alley           1369
* Fence           1179
* MasVnrType       872
* FireplaceQu      690
* LotFrontage      259
* GarageType        81
* GarageYrBlt       81
* GarageFinish      81
* GarageQual        81
* GarageCond        81
* BsmtExposure      38
* BsmtFinType2      38
* BsmtQual          37
* BsmtCond          37
* BsmtFinType1      37
* MasVnrArea         8
* Electrical         1


## Missing values in test data:
* PoolQC          1456
* MiscFeature     1408
* Alley           1352
* Fence           1169
* MasVnrType       894
* FireplaceQu      730
* LotFrontage      227
* GarageQual        78
* GarageCond        78
* GarageYrBlt       78
* GarageFinish      78
* GarageType        76
* BsmtCond          45
* BsmtQual          44
* BsmtExposure      44
* BsmtFinType1      42
* BsmtFinType2      42
* MasVnrArea        15
* MSZoning           4
* Functional         2
* BsmtFullBath       2
* Utilities          2
* BsmtHalfBath       2
* Exterior1st        1
* Exterior2nd        1
* TotalBsmtSF        1
* BsmtUnfSF          1
* BsmtFinSF2         1
* BsmtFinSF1         1
* KitchenQual        1
* GarageArea         1
* GarageCars         1
* SaleType           1

Drop these columns completely, because there’s too little information to use: _PoolQC, MiscFeature, Alley, Fence_



