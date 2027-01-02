import os
from cryptography.hazmat.primitives.ciphers.aead import AESGCM
from cryptography.exceptions import InvalidTag

key = AESGCM.generate_key(bit_length=256)
aes = AESGCM(key)
nonce = os.urandom(12)
aad = b"header-v1"
plaintext = b"Confidential quarterly report"

ciphertext = aes.encrypt(nonce, plaintext, aad)
print("Key size        :", len(key) * 8, "bits")
print("Ciphertext+tag  :", ciphertext.hex()[:48] + "...", f"({len(ciphertext)} bytes)")
print("Decrypted       :", aes.decrypt(nonce, ciphertext, aad).decode())

tampered = bytearray(ciphertext)
tampered[0] ^= 1                      # flip one bit
try:
    aes.decrypt(nonce, bytes(tampered), aad)
except InvalidTag:
    print("Tampered data   : REJECTED (authentication tag invalid)")
