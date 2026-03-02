# Deploying Flappy Bird to IBM Code Engine

Your project is a static HTML game served via nginx in a Docker container on port 8080 — exactly what IBM Code Engine expects.

## Prerequisites

- [IBM Cloud CLI](https://cloud.ibm.com/docs/cli) installed
- Docker installed and running
- An IBM Cloud account with Code Engine enabled
- IBM Container Registry (ICR) namespace created

---

## Step 1 — Install required CLI plugins

```bash
ibmcloud plugin install code-engine
ibmcloud plugin install container-registry
```

---

## Step 2 — Log in to IBM Cloud

```bash
ibmcloud login --sso
```

---

## Step 3 — Set up IBM Container Registry

```bash
# Log in to ICR
ibmcloud cr login

# Create a namespace (skip if already exists)
ibmcloud cr namespace-add flappy-bird

# Set the region (us-south uses us.icr.io)
ibmcloud cr region-set us-south
```

---

## Step 4 — Build and push your Docker image

> **Important (Apple Silicon / ARM Macs):** IBM Code Engine runs on `linux/amd64`. You must build for that platform explicitly, otherwise you'll get an `exec format error` at runtime.

```bash
docker build --platform linux/amd64 -t us.icr.io/flappy-bird/flappy-bird:latest .
docker push us.icr.io/flappy-bird/flappy-bird:latest
```

---

## Step 5 — Create a Code Engine project

```bash
ibmcloud ce project create --name flappy-bird-project
ibmcloud ce project select --name flappy-bird-project
```

---

## Step 6 — Create a registry secret for ICR access

Code Engine runs in a separate context and needs its own credentials to pull images from ICR.

```bash
# Create an IAM API key
ibmcloud iam api-key-create ce-registry-key
# Note the "apikey" value from the output

# Create the registry secret in Code Engine
ibmcloud ce registry create \
  --name icr-secret \
  --server us.icr.io \
  --username iamapikey \
  --password <YOUR_API_KEY_VALUE>
```

Or as a one-liner if you have `jq` installed:

```bash
ibmcloud ce registry create \
  --name icr-secret \
  --server us.icr.io \
  --username iamapikey \
  --password $(ibmcloud iam api-key-create ce-registry-key --output json | jq -r '.apikey')
```

---

## Step 7 — Deploy the application

```bash
ibmcloud ce application create \
  --name flappy-bird \
  --image us.icr.io/flappy-bird/flappy-bird:latest \
  --port 8080 \
  --min-scale 0 \
  --max-scale 1 \
  --registry-secret icr-secret
```

---

## Step 8 — Get the public URL

```bash
ibmcloud ce application get --name flappy-bird
```

Look for the **URL** field in the output — that's your live game URL.

---

## Project Configuration Summary

| Detail | Value |
|--------|-------|
| Base image | `nginx:alpine` |
| Exposed port | `8080` (configured in Dockerfile) |
| Content | `index.html` served from nginx web root |
| Registry | `us.icr.io/flappy-bird/flappy-bird:latest` |
| Scale to zero | Supported — Code Engine spins down when idle |

> **Why the registry secret is required:** Code Engine cannot reuse your local `ibmcloud cr login` session. The `--registry-secret` flag provides Code Engine with its own credentials to pull private images from ICR.

---

## Updating the App After Changes

```bash
docker build -t us.icr.io/flappy-bird/flappy-bird:latest .
docker push us.icr.io/flappy-bird/flappy-bird:latest
ibmcloud ce application update --name flappy-bird
```

---

## Troubleshooting

| Error | Fix |
|-------|-----|
| `UNAUTHORIZED: Authorization required` | You forgot `--registry-secret`. See Step 6 & 7. |
| `Unable to fetch image` | Verify the image was pushed: `ibmcloud cr images` |
| Application stuck in `deploying` | Run `ibmcloud ce application get -n flappy-bird` and check the **Conditions** section |