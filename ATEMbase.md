ATEMbase Arduino library

Here you can find documentation for features added to this repo's version of SKAARHOJ's ATEMbase library. Documentation for the original library by SKAARHOJ can be found [here](https://www.skaarhoj.com/fileadmin/BMDPROTOCOL.html).

## Is rejected
Originally this attribute is ignored when received from the ATEM, but in My version I added it to be able to signal rejection as a separate state.

### bool ATEMbase::isRejected()
If true, the connection was rejected in the first responce from the ATEM, mening no empty spot.
