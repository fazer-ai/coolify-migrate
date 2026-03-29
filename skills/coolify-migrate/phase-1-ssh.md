# Phase 1: Configure SSH Access to Destination VPS

Goal: Access the destination VPS via SSH without a password from this machine.

## Steps

### 1.1 Generate SSH key

Always generate a new key for the migration:

```bash
ssh-keygen -t ed25519 -C "migracao-coolify" -N "" -f ~/.ssh/id_ed25519 <<< y
```

### 1.2 Show the public key

```bash
cat ~/.ssh/id_ed25519.pub
```

Show the key to the user and generate a one-line command for them to paste in the Hostinger web console (VPS > Overview > Browser terminal):

```bash
mkdir -p ~/.ssh && echo 'PUBLIC_KEY_HERE' >> ~/.ssh/authorized_keys && chmod 700 ~/.ssh && chmod 600 ~/.ssh/authorized_keys
```

Replace `PUBLIC_KEY_HERE` with the actual public key content.

**Alternative:** On Hostinger, the user can also paste the key via the panel at VPS > Settings > SSH Keys.

### 1.3 Test the connection

```bash
ssh -o ConnectTimeout=10 -o StrictHostKeyChecking=accept-new root@DEST_IP "echo 'Connection OK'"
```

Only proceed when the connection works without asking for a password.
