The following report documents the object oriented structure for the implementation of AES-128 to fulfill [FIPS197](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.197.pdf)

## AES Overview
AES is a 128 bit block size symmetric cipher that may also be implemented in sizes of 192 and 256. It is the first used by the US Government to protect even 

## Code Overview
All demos utilize the same 3 basic classes for reusability. 
- [`Encrypt.py`](https://github.com/bmitchinson/AES-128/blob/master/Encrypt.py)
- [`Decrypt.py`](https://github.com/bmitchinson/AES-128/blob/master/Decrypt.py)
  - Both Decrypt and Encrypt are a direct translation of the Psuedo Code provided in FIPS197. The methods they call have in depth details below, but there sequence is nothing unique outside of the recommended order listed in the report.
  - They are structured as classes so that each Demo may provide them with unique keys, without cluttering the demo file with any additional parameters.
- [`FField.py`](https://github.com/bmitchinson/AES-128/blob/master/FField.py)
  - The FField class is a structure used by both Encrypt and Decrypt which represents a snapshot of the datapath. Data is stored internally as a 2D array of hex characters, and methods are provided for representing the internal data as either a visualized 4x4 square, or a string, in the sequence of:

<p align="center">
  <a href="/"><img align="center" width="200" src="https://i.imgur.com/n4sx1qW.png"></a>
</p>

By representing this state in its own instance, almost every function in the project can manipulate the state using simple methods, and verification / testing can be easily completed.

All other files are grouped collections of functions.
- [`keyExpansion.py`](https://github.com/bmitchinson/AES-128/blob/master/keyExpansion.py)
  - keyExpansion is used by both the Encrypt and Decrypt class to generate a group of 44 "words" (a word = 4 bytes of hex data). This sequence of words is pulled in once during every round. 
- [`mixColumns.py`](https://github.com/bmitchinson/AES-128/blob/master/mixColumns.py)
- [`sBox.py`](https://github.com/bmitchinson/AES-128/blob/master/sBox.py)
- [`shiftRows.py`](https://github.com/bmitchinson/AES-128/blob/master/shiftRows.py)
- [`util.py`](https://github.com/bmitchinson/AES-128/blob/master/util.py)

[Demos are already explained here](https://github.com/bmitchinson/AES-128#-demos-7-of-them)

** A Reminder that all of these files can be viewed or edited with no setup in [an online ide available here](https://repl.it/@bmitchinson/AES-128) or run in [this online terminal](https://aes-128.bmitchinson.repl.run/).**

### Sources:
All information was gathered from chapter four of [Understanding Cryptography by Christof Parr](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/ffe8b7c3-eca2-4037-869a-b731ca28ccb8/Understanding_Cryptography_by_Christof_Paar_.pdf?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20200403%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20200403T075917Z&X-Amz-Expires=86400&X-Amz-Signature=c6aec59a9ecf072970dcef928ec9160264061947d73c53aea9b4a3cc8df0eedb&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Understanding%2520Cryptography%2520by%2520Christof%2520Paar%2520.pdf%22) and [FIPS 197](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.197.pdf)