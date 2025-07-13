Options for Managing TLS Secret in Kubernetes (for GitHub Project)
✅ Option 1: Keep Secret Local (Best Practice)
Generate tls.crt and tls.key

Create secret with kubectl create secret tls ...

Do NOT commit the secret YAML or cert files

Add to .gitignore

✅ Option 2: Commit a Placeholder YAML
Create devdishes-tls-secret.yaml with dummy base64 values

Add a note in README: "Replace with your real base64 values before applying"

❌ Option 3: Commit Real Base64 TLS Secret
Not safe — base64 is not encrypted

Anyone can decode your private key

Never commit real keys to public repos

