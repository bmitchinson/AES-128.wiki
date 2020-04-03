The following report documents the object oriented structure for the implementation of AES-128 to fulfill [FIPS197](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.197.pdf)

[Demos are explained here](https://github.com/bmitchinson/AES-128#-demos-7-of-them)

**A Reminder that all of these files can be viewed or edited with no setup in [an online ide available here](https://repl.it/@bmitchinson/AES-128) or run in [this online terminal](https://aes-128.bmitchinson.repl.run/).**

## AES Overview
AES is a 128 bit block size symmetric cipher that may also be implemented in sizes of 192 and 256. It is the first public encryption scheme used by the US Government to protect both "SECRET" and "TOP-SECRET" documents within the NSA, and is a stable of encryption to this day, due to Gigabit/sec speeds of decryption with select processors. AES128 involves a preliminary round or the "key whitening" round, followed by 9 "core" rounds of additional encryption, and a closing round, for a total of 11 rounds. 

### How it works

The preliminary round initializes a list of 44 "words" in a process called key expansion, where out of the 16 byte key alone, 176 bytes total are created, to be XOR'd with the encryption state once per round to implement confusion into the algorithm, in-between other operations that implement diffusion. Part of this process involves looking up bytes in a mathematically engineered lookup table, called the sBox.

With the words created, we can begin encryption by XORing our first sequence of 4 words with the current state, this is the entirety of round 0, the prelim round. In every round there after, the state is 

1.) "confused" further with an additional s_box lookup at the byte level called "subByte"

2.) "shifted" in a linear cyclic pattern called "shiftRows"

3.) "mixed" with a complex process of diffusion utilizing Galois or "Finite" Fields in 
combination called "mixColumns".

4.) "added" (XORd) again with another sequence of 4 words.

Each one of these operations is explained in further detail down below.

The final round consists of the previous methods, with the exception of an additional "mixColumns" call.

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
  - The process of key expansion is described above in great length. The funciton is used by both the Encrypt and Decrypt class to generate a group of 44 words, which are then used in the addKeyRound step once per round, by XORing a sequence of 4 words with the current encryption state. This happens a total of 11 times.
- [`mixColumns.py`](https://github.com/bmitchinson/AES-128/blob/master/mixColumns.py)
  - mixColumns uses Field multiplication to multiply the following arrangement of state on a column per column basis, utilizing a GF(2^8) field, arranged as shown:
<p align="center">
  <a href="/"><img align="center" width="200" src="https://i.imgur.com/FeX56Dq.png"></a>
</p>

  - it's inverse `invMixColumns.py` does the same multiplication process on a column basis, but using a different polynomial, shown here:
<p align="center">
  <a href="/"><img align="center" width="200" src="https://i.imgur.com/XHJl7TN.png"></a>
</p>

- [`sBox.py`](https://github.com/bmitchinson/AES-128/blob/master/sBox.py)
  - Although it's been mathematically engineered to have a complex set of combinations of arithmetic sBox is merely a lookup table that is referred to byte by byte in the above described process.
- [`shiftRows.py`](https://github.com/bmitchinson/AES-128/blob/master/shiftRows.py)
  - Shift rows is described above
- [`util.py`](https://github.com/bmitchinson/AES-128/blob/master/util.py)
  - Random utilities used in various parts of the application to represent data. Mostly types and type conversions.

## Results of secret message demo (decryptMessage.py):
```
    _    _____ ____        _ ____  ___
   / \  | ____/ ___|      / |___ \( _ )
  / _ \ |  _| \___ \ _____| | __) / _ \
 / ___ \| |___ ___) |_____| |/ __/ (_) |
/_/   \_\_____|____/      |_|_____\___/

- By Ben Mitchinson

GitHub: bmitchinson
Web:    https://mitchinson.dev

***********************************************
Using Decrypt.py to decrypt the your input
***********************************************
Enter Ciphertext:F4351503AA781C520267D690C42D1F43
       Enter Key:303132333435363738393A3B3C3D3E3F
***********************************************
Decrypting: F4351503AA781C520267D690C42D1F43
Using Key : 303132333435363738393A3B3C3D3E3F
***********************************************
round[0].iinput:     F4351503AA781C520267D690C42D1F43
round[0].ik_sch:     0eb7752fcbc9e7539e538d7c5e8167e2
round[1].istart:     fa82602c61b1fb019c345bec9aac78a1
round[1].is_row:     faac5b01618278ec9cb160a19a34fb2c
round[1].is_box:     14aa5709d811c1831c5690f137286342
round[1].ik_sch:     8d307e95c57e927c559a6a2fc0d2ea9e
round[1].ik_add:     999a299c1d6f53ff49ccfadef7fa89dc
round[2].istart:     188edfffae1547227c36967da02a6ebc
round[2].is_row:     182a9622ae8e6e7d7c15dfbca03647ff
round[2].is_box:     34953594bee64513012fef784724167d
round[2].ik_sch:     c4fdb6bf484eece990e4f853954880b1
round[2].ik_add:     f068832bf6a8a9fa91cb172bd26c96cc
round[3].istart:     a719b43a489c0dd470be3a923bb0acc3
round[3].is_row:     a7b03ad44819ac92709cb4c33bbe0d3a
round[3].is_box:     89fca219d48eaa74d01cc633495af3a2
round[3].ik_sch:     d5412ed48cb35a56d8aa14ba05ac78e2
round[3].ik_add:     5cbd8ccd583df02208b6d2894cf68b40
round[4].istart:     3fd3b4f87cb8a1d2a60eade0c636e362
round[4].is_row:     3f36add27cd3e3e0a6b8b462c60ea1f8
round[4].is_box:     2524187f01a94da0c59ac6abc7d7f1e1
round[4].ik_sch:     fa11441559f2748254194eecdd066c58
round[4].ik_add:     df355c6a585b3922918388471ad19db9
round[5].istart:     4ce66c1a19b848f1bec706a26b242989
round[5].is_row:     4c2406f119e629a2beb86c896bc7481a
round[5].is_box:     5da6a52b8ef54c1a5a9ab8f20531d443
round[5].ik_sch:     1a82c9b2a3e330970deb3a6e891f22b4
round[5].ik_add:     47246c992d167c8d5771829c8c2ef6f7
round[6].istart:     673c7bb6c4581a4c81f6246bec00cb84
round[6].is_row:     6700244cc43ccb6b81587b84ecf61ab6
round[6].is_box:     0a52a65d886d5905915e034f83d64379
round[6].ik_sch:     b52f9eedb961f925ae080af984f418da
round[6].ik_add:     bf7d38b0310ca0203f5609b607225ba3
round[7].istart:     26c2359b1bddeb900979882e498db4ad
round[7].is_row:     268d88901bc2b42e09dd35ad4979eb9b
round[7].is_box:     23b4979644a8c6c340c9d918a4af3ce8
round[7].ik_sch:     0de6b8080c4e67c81769f3dc2afc1223
round[7].ik_add:     2e522f9e48e6a10b57a02ac48e532ecb
round[8].istart:     2d4aad07a2d543309cf5d3a37a1caaf4
round[8].is_row:     2d1cd330a24aaaa39cd5adf47af54307
round[8].is_box:     fac4a9081a5c62711cb518babd776438
round[8].ik_sch:     231eae2f01a8dfc01b2794143d95e1ff
round[8].ik_add:     d9da07271bf4bdb107928cae80e285c7
round[9].istart:     aa823239cad3b14b5426aa6f6b832ee6
round[9].is_row:     aa83aa4bca822e6f54d332e66b26b139
round[9].is_box:     624162cc1011c306fda9a1f50523565b
round[9].ik_sch:     168347d822b671ef1a8f4bd426b275eb
round[9].ik_add:     74c2251432a7b2e9e726ea21239123b0
round[10].istart:    8fb1cb72d14ad68310e309f06e582c3b
round[10].is_row:    8f580983d1b12cf0104acb3b6ee3d672
round[10].is_box:    735e4041515642177c5c5949454d4a1e
round[10].ik_sch:    303132333435363738393A3B3C3D3E3F
round[10].ioutput:   436f7272656374204465637279707421
***********************************************
Result: 436f7272656374204465637279707421
***********************************************
```

### Sources:
All information was gathered from chapter four of [Understanding Cryptography by Christof Parr](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/ffe8b7c3-eca2-4037-869a-b731ca28ccb8/Understanding_Cryptography_by_Christof_Paar_.pdf?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20200403%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20200403T075917Z&X-Amz-Expires=86400&X-Amz-Signature=c6aec59a9ecf072970dcef928ec9160264061947d73c53aea9b4a3cc8df0eedb&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Understanding%2520Cryptography%2520by%2520Christof%2520Paar%2520.pdf%22) and [FIPS 197](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.197.pdf)