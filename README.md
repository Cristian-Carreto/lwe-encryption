# Learning With Errors (LWE) Encryption in Python

A small public-key encryption system based on Learning With Errors, the math problem behind several post-quantum encryption methods. It encrypts and decrypts text one bit at a time using NumPy.

## How it works

1. **Key generation:** The private key is a random vector `s`. The public key is a random matrix `A` and a vector `b = A @ s + e (mod 97)`, where `e` is small random noise.
2. **Encryption:** The sender adds up a random selection of the public equations. To send a 1, they also add 48, which is about half of 97.
3. **Decryption:** The receiver uses `s` to remove everything except the noise and the hidden bit. A result between 24 and 73 is read as a 1. Anything else is read as a 0.

## Design questions

**Why is noise needed?**
Without noise, anyone could solve for the private key using standard linear algebra. The noise makes every equation slightly inaccurate, so solving them directly gives the wrong key.

**Why is a 1 shifted by 48?**
The noise already moves the result by a small amount. If a 1 were shifted by only 1, it could not be told apart from the noise. A shift of 48 places it as far from 0 as possible.

**Why does decryption always succeed?**
Each message combines at most 20 equations, and each one has an error of at most 1, so the total noise never exceeds 20. The cutoffs are at least 24 away from both 0 and 48, so the noise cannot change a bit.

## Results

The system decrypted 1,000 random bits with 0 errors.

![Histogram of decrypted values for 0s and 1s](graph.png)

Encrypted 1s fall near 48. Encrypted 0s fall near 0 and 97, which are the same point mod 97. The dashed lines mark the cutoffs.

## How to run it

1. Install the requirements: `pip install numpy matplotlib jupyter`
2. Open `lwe-encryption.ipynb` in Jupyter.
3. Run all cells in order.

## Limitations

This project was built for learning and is not secure. The private key has only 4 numbers, while real systems use hundreds.

## Author

Cristian Carreto, Mathematics, Montgomery College
