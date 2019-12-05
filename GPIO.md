## Service names
```
Service 10399 : Type of service = 2 name = Gbt/UMDlab/CmndGPIOOperation, format = C:128;C
Service 13020 : Type of service = 1 name = Gbt/UMDlab/SrvcGPIORead, format = I:1;C
Service 23146 : Type of service = 1 name = Gbt/UMDlab/SrvcGPIOWrite, format = I:1
```

## GPIO operation modes
* 0: `OPERATION_WRITE`
* 1: `OPERATION_READ`
* 2: `OPERATION_WRITE_READ`
* 3: `OPERATION_ACTIVATE_CH`
* 4: `OPERATION_DEACTIVATE_CH`

## `CmndI2COperation`
The definition is in `src/GbtI2C.c`. We see that:
* Operation mode: `tmp[0]`
* GBT: `tmp[1]`
* SCA: `tmp[2]`
* Bus: `tmp[3]`.
* Address: `tmp[4]`.
* Subaddress: `tmp[5]`
* Size: `tmp[6]`
* I2C type: `tmp[7]`
* I2C freqeuncy: `tmp[8]`
* SCL mode: `tmp[9]` (typically unused. Default to `0`)
* Filename: `tmp[10]`

If _Filename_ is not provided, the data will be read from `&address[128]`. Recall that the input format is `C:128;C`, so the first char array will be exactly 128 bit long, and the second char array is the actual data. The `address` parameter is the concatenation of the two.
