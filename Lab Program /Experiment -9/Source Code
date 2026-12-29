import hashlib, os, tempfile

def sha256_file(path):
    h = hashlib.sha256()
    with open(path, "rb") as f:
        for chunk in iter(lambda: f.read(4096), b""):
            h.update(chunk)
    return h.hexdigest()

def scan(folder):
    return {n: sha256_file(os.path.join(folder, n)) for n in sorted(os.listdir(folder))}

folder = tempfile.mkdtemp()
def write(name, text):
    with open(os.path.join(folder, name), "w") as f:
        f.write(text)

write("sshd.conf", "PermitRootLogin no")
write("hosts.txt", "127.0.0.1 localhost")
write("app.ini", "debug=false")
baseline = scan(folder)

# Simulated attack
write("sshd.conf", "PermitRootLogin yes")      # modified
os.remove(os.path.join(folder, "hosts.txt"))    # deleted
write("backdoor.sh", "nc -l 4444")              # new file

current = scan(folder)
for name in sorted(set(baseline) | set(current)):
    if name not in current:
        status = "MISSING"
    elif name not in baseline:
        status = "NEW"
    elif baseline[name] != current[name]:
        status = "MODIFIED"
    else:
        status = "OK"
    print(f"{name:<14}{status}")
