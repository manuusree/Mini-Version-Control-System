# Mini-Version-Control-System
import os
import hashlib
import shutil

VCS_DIR = ".myvcs"

def init():
    if not os.path.exists(VCS_DIR):
        os.mkdir(VCS_DIR)
        os.mkdir(os.path.join(VCS_DIR, "commits"))
        print("Repository initialized.")
    else:
        print("Repository already exists.")

def hash_file(filepath):
    with open(filepath, "rb") as f:
        return hashlib.sha1(f.read()).hexdigest()

def commit(message):
    commit_id = hashlib.sha1(message.encode()).hexdigest()
    commit_path = os.path.join(VCS_DIR, "commits", commit_id)

    os.mkdir(commit_path)

    for file in os.listdir():
        if file != VCS_DIR and os.path.isfile(file):
            shutil.copy(file, commit_path)

    print(f"Committed as {commit_id}")

def log():
    commits_path = os.path.join(VCS_DIR, "commits")
    for commit_id in os.listdir(commits_path):
        print("Commit:", commit_id)

if __name__ == "__main__":
    while True:
        cmd = input("Enter command (init/commit/log/exit): ")

        if cmd == "init":
            init()
        elif cmd == "commit":
            msg = input("Enter commit message: ")
            commit(msg)
        elif cmd == "log":
            log()
        elif cmd == "exit":
            break
