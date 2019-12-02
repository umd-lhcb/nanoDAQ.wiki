## Service names
```
Service 22436 : Type of service = 1 name = Gbt/UMDlab/SrvcI2CWrite, format = I:1
Service 26017 : Type of service = 1 name = Gbt/UMDlab/SrvcI2CRead, format = I:1;C
Service 24492 : Type of service = 2 name = Gbt/UMDlab/CmndI2COperation, format = C:128;C
```

## `CmndI2COperation`
The definition is in `src/GbtI2C.c`. We see that:
* Bus: `tmp[3]`.
* Address: `tmp[4]`.
* Subaddress: `tmp[5]`
* Size: `tmp[6]`
* I2C type: `tmp[7]`
* I2C freqeuncy: `tmp[8]`
* SCL mode: `tmp[9]` (typically unused. Default to `0`)
* Filename: `tmp[10]`

If _Filename_ is not provided, the data will be read from `address[128]`, which is the message.
