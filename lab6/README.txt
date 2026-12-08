Lab 6 - submission files (report not included)
Student: Vladislav Cuibari, FAF-243, k = 10
Task 2 (RSA):     hash SHA-512  (i = 11 in the Task 2 list)
Task 3 (ElGamal): hash SHA-384  (i = 11 in the Task 3 list)
Message m: decrypted plaintext of Lab 2 (Variant 10), as one line.

FILES
- task2_RSA_signature.wl   RSA key generation (n >= 3072 bits), hash, signature, verification
- task3_ElGamal_signature.wl  ElGamal with the 2048-bit p and g = 2, hash, signature, verification
- README.txt               this file

HOW TO RUN (Wolfram Cloud, free: wolframcloud.com; or Mathematica)
1. Create a new notebook.
2. Paste the whole task2_RSA_signature.wl into one cell (Input cell).
3. Evaluation > Evaluate Notebook. Check:
     hash name = SHA-512, bit length of n >= 3072, valid: True, modified message accepted: False
4. Save the notebook as Lab6_Task2_RSA.nb
5. In a new notebook, do the same with task3_ElGamal_signature.wl.
     Check: PrimeQ[p] True, IntegerLength[p, 2] = 2048, valid: True
6. Save as Lab6_Task3_ElGamal.nb
7. Compare the hex hash printed by Mathematica with:
     SHA-512: 018e889a735e1607aac2254969f610af99f908075a0343b5c8e075f11dd2ed9545ec1c4456824ead10d900c8924e896f52d988821170e293a2b4dfbe59d26fdc
     SHA-384: 606c289b9d68e650a5357bf9995fd542c7bda21a428db210e610770a000b9f676324a225fa24ad3c38e2af33f1d7a46b
   Cross-check in WSL: printf '%s' "$(cat message.txt)" | sha512sum

NOTES
- If Mathematica reports an unknown hash method, run ?Hash to see the exact names.
- Results are reproducible: SeedRandom[k] is used for the RSA and ElGamal keys.
