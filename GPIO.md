## Service names
```
Service 10399 : Type of service = 2 name = Gbt/UMDlab/CmndGPIOOperation, format = C:128;C
Service 13020 : Type of service = 1 name = Gbt/UMDlab/SrvcGPIORead, format = I:1;C
Service 23146 : Type of service = 1 name = Gbt/UMDlab/SrvcGPIOWrite, format = I:1
```

## `CmndGPIOOperation`
The definition is in `src/GbtI2C.c`. We see that:
* Operation mode: `tmp[0]`
* GBT: `tmp[1]`
* SCA: `tmp[2]`
* Address: `tmp[3]`.

The data is always read from `&address[128]`.