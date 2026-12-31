def vigenere(text, key, decrypt=False):
    out, j = [], 0
    for ch in text:
        if ch.isalpha():
            shift = ord(key[j % len(key)].upper()) - 65
            if decrypt:
                shift = -shift
            base = 65 if ch.isupper() else 97
            out.append(chr((ord(ch) - base + shift) % 26 + base))
            j += 1
        else:
            out.append(ch)
    return "".join(out)

key = "LEMON"
plain = "ATTACKATDAWN"
cipher = vigenere(plain, key)
print("Key       :", key)
print("Plaintext :", plain)
print("Ciphertext:", cipher)
print("Decrypted :", vigenere(cipher, key, decrypt=True))
print("Mixed text:", vigenere("Meet me at 9 PM, Gate-2", key))
