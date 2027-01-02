import hashlib

def sha256_hex(text):
    return hashlib.sha256(text.encode()).hexdigest()

m1 = "hello world"
m2 = "hello worle"          # one character changed
h1, h2 = sha256_hex(m1), sha256_hex(m2)

print("Message 1:", m1)
print("SHA-256  :", h1)
print("Message 2:", m2)
print("SHA-256  :", h2)

diff = bin(int(h1, 16) ^ int(h2, 16)).count("1")
print(f"\nDigest length : {len(h1) * 4} bits")
print(f"Bits changed  : {diff} of 256 ({diff / 256 * 100:.1f}%)")
print("Same input twice gives same hash:", sha256_hex(m1) == h1)
