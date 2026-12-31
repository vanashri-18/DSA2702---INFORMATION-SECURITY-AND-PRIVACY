def caesar(text, shift):
    out = []
    for ch in text:
        if ch.isalpha():
            base = ord("A") if ch.isupper() else ord("a")
            out.append(chr((ord(ch) - base + shift) % 26 + base))
        else:
            out.append(ch)
    return "".join(out)

plain = "Attack at Dawn!"
cipher = caesar(plain, 3)
print("Plaintext :", plain)
print("Ciphertext:", cipher)
print("Decrypted :", caesar(cipher, -3))

print("\nBrute-force attack (first five keys shown):")
for k in range(1, 26):
    guess = caesar(cipher, -k)
    if k <= 5:
        print(f"  key {k:>2}: {guess}")
    if "attack" in guess.lower():
        print(f"  --> readable text found with key {k}: {guess}")
