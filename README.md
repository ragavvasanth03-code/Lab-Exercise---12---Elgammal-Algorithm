# Lab-Exercise---12---Elgammal-Algorithm

## AIM:
To Implement ELGAMAL ALGORITHM

## ALGORITHM:
1. ElGamal Algorithm is a public-key cryptosystem based on the Diffie-Hellman key exchange and relies on the difficulty of
solving the discrete logarithm problem.

2. Initialization:
  o Select a large prime (p) and a primitive root (g) modulo (p) (these are public values).
  o The receiver chooses a private key (x) (a random integer), and computes the corresponding public key (y = g^x \mod
p).

3. Key Generation:
  o The public key is ( (p, g, y) ), and the private key is (x).

4. Encryption:
  o The sender picks a random integer (k), computes (c_1 = g^k \mod p ), and (c_2 = m \times y^k \mod p ), where ( m)
is the message.
  o The ciphertext is the pair ((c_1, c_2)).

5. Decryption:
  o The receiver computes (s = c_1^x\mod p ), and then calculates the plaintext message (m = c_2 \times s^{-1} \mod p),
where (s^{-1}) is the modular inverse of (s).

6. Security: The security of the ElGamal algorithm relies on the difficulty of solving the discrete logarithm problem in a large
prime field, making it secure for encryption.

## PROGRAM:
```
# Step 1: Select prime number and generator
p = 23
g = 5

# Step 2: Select private key
x = 6

# Step 3: Calculate public key
y = pow(g, x, p)

print("Public Key:", (p, g, y))
print("Private Key:", x)

# Step 4: Read plaintext message
m = int(input("Enter message (number): "))

# Step 5: Select random integer k
k = 3

# Step 6: Encryption
c1 = pow(g, k, p)

s = pow(y, k, p)

c2 = (m * s) % p

print("Encrypted Message:", (c1, c2))

# Step 7: Decryption
s = pow(c1, x, p)

s_inverse = pow(s, -1, p)

decrypted = (c2 * s_inverse) % p

print("Decrypted Message:", decrypted)
```

Output :
<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/ef892a5e-d720-44a9-8f06-32d2ee307107" />

Result :

The program is executed successfully.
