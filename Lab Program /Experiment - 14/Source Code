import hmac, hashlib

def make_tag(key, msg):
    return hmac.new(key, msg, hashlib.sha256).hexdigest()

def verify(key, msg, tag):
    return hmac.compare_digest(make_tag(key, msg), tag)

key = b"shared-secret-key"
msg = b"Transfer 1000 to account 42"
tag = make_tag(key, msg)
print("HMAC tag:", tag)

print("Genuine message  :", verify(key, msg, tag))
print("Tampered message :", verify(key, b"Transfer 9000 to account 42", tag))
print("Wrong key        :", verify(b"attacker-key", msg, tag))
