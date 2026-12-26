# Learning With Errors (LWE) Encryption in Python

A small public-key encryption system based on Learning With Errors, the math problem behind several post-quantum encryption methods, and a brute-force attack that breaks it.

- **Part 1, `lwe-encryption.ipynb`:** encrypts and decrypts text one bit at a time using NumPy.
- **Part 2, `lwe-attack.ipynb`:** recovers the private key from the public key and measures how long it takes.

## Part 1: Encryption

### How it works

1. **Key generation:** The private key is a random vector `s`. The public key is a random matrix `A` and a vector `b = A @ s + e (mod 97)`, where `e` is small random noise.
2. **Encryption:** The sender adds up a random selection of the public equations. To send a 1, they also add 48, which is about half of 97.
3. **Decryption:** The receiver uses `s` to remove everything except the noise and the hidden bit. A result between 24 and 73 is read as a 1. Anything else is read as a 0.

### Design questions

**Why is noise needed?**
Without noise, anyone could solve for the private key using standard linear algebra. The noise makes every equation slightly inaccurate, so solving them directly gives the wrong key.

**Why is a 1 shifted by 48?**
The noise already moves the result by a small amount. If a 1 were shifted by only 1, it could not be told apart from the noise. A shift of 48 places it as far from 0 as possible.

**Why does decryption always succeed?**
Each message combines at most 20 equations, and each one has an error of at most 1, so the total noise never exceeds 20. The cutoffs are at least 24 away from both 0 and 48, so the noise cannot change a bit.

### Results

The system decrypted 1,000 random bits with 0 errors.

![Histogram of decrypted values for 0s and 1s](graph.png)

Encrypted 1s fall near 48. Encrypted 0s fall near 0 and 97, which are the same point mod 97. The dashed lines mark the cutoffs.

## Part 2: Brute-force attack

The attacker has only the public key, `A` and `b`. The attack tries every possible private key until one fits.

### How it works

**How does the attack know when a guess is right?**
It checks how far off each of the 20 equations would be if the guess were the private key. If the secret is 20 and the guess is 20, the errors are all -1, 0 or 1, which is the expected noise. If the guess is 12, the errors are values like 18, 45 and 21, which are far too large to be noise.

**Why does each extra secret number take 97 times longer?**
Every secret number has 97 possible values. For every combination of the other numbers, the attack has to try all 97 values of the new one, so each added number multiplies the work by 97.

### Results

| Secret numbers | Guesses | Time |
|---|---|---|
| 1 | 97 | 0.004 seconds |
| 2 | 9,409 | 0.2 seconds |
| 3 | 912,673 | 20 seconds |
| 4 | about 88 million | about 34 minutes (predicted) |
| 5 | about 8.6 billion | about 2 days (predicted) |
| 6 | about 833 billion | about 7 months (predicted) |
| 7 | about 81 trillion | about 57 years (predicted) |

The times for 1 to 3 were measured on a laptop. The rest are predicted by multiplying by 97 for each added number.

![Time to crack the key by number of secret numbers](attack.png)

### Is a 7-number key safe?

No. The 57 years applies only to brute force. The noise has just 3 possible values, so an attacker could guess the noise on 7 equations, remove it, and solve for the key with linear algebra. That takes at most 3^7 = 2,187 guesses. This faster attack is not built here, but it shows that a system is only as strong as the best attack against it.

## How to run it

1. Install the requirements: `pip install numpy matplotlib jupyter`
2. Open either notebook in Jupyter.
3. Run all cells in order. The attack notebook takes about 40 seconds or more.

## Limitations

This project was built for learning and is not secure. The private key in Part 1 has only 4 numbers, while real systems use hundreds and choose the noise carefully to resist much stronger attacks.

## Author

Cristian Carreto, Mathematics, Montgomery College
