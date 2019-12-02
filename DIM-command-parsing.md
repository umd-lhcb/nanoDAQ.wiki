All the parsers are defined in `src/GbtCommon.c`.

## Constants
* `MAX_SETTINGS`: 16
* `MAX_PARAMETER_SIZE`: 100

## `parseOpPars`
Observations:
* `address` is the actual command message sent by the GBT client.
* Each field in the command is separated by `,` of end of string.
* According to the DIM specification, at the end of each string, manual
  termination is needed with `\0`. Here it's not needed because the parser
  automatically append that.
* The two-dimensional parsed command array `tmp` starts with 0.
* The GBT ID is in `tmp[1]`.
* The SCA ID is in `tmp[2]`.

```c
int parseOpPars(REGISTER_SETTINGS_STRUCT *reg, char *address, U8 (*tmp)[MAX_PARAMETER_SIZE])
{
  int i, j, k, id;

  for(i = 0, j = 0, k = 0; i < (int) strlen(address) + 1 && j < MAX_SETTINGS; i++)
  {
    if(address[i] == ',' || i == (int) strlen(address))
    {
      tmp[j][k] = '\0';
      k = 0;
      j++;
    }
    else
    {
      if (k < MAX_PARAMETER_SIZE)
      {
        tmp[j][k] = address[i];
        k++;
      }
    }
  }
  reg->connection = 0;
  //  reg->gbtID = atoi(tmp[1]);
  configGetRealMasterId(atoi(tmp[1]), &id);
  reg->gbtID = id;
  reg->scaID = atoi(tmp[2]);
  reg->scaVer = 1;
  return j;
}
```
