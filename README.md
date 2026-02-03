# n8n local installation on Windows

This guide shows two simple ways to run n8n locally on a Windows machine.

## Option 1 (recommended): Docker Desktop

### Prerequisites
- Windows 10/11
- Docker Desktop installed with WSL2 backend enabled

### Install and run
1. Create a persistent volume for n8n data:

```
docker volume create n8n_data
```

2. Start n8n:

```
docker run -it --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n n8nio/n8n
```

3. Open the UI:

```
http://localhost:5678
```

### Stop and start later
```
docker stop n8n
docker start n8n
```

### Update the image
```
docker pull n8nio/n8n
docker stop n8n
docker rm n8n
docker run -it --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n n8nio/n8n
```

## Option 2: Node.js (npm)

### Prerequisites
- Node.js LTS (18 or 20)

Check versions:
```
node -v
npm -v
```

### Install and run
```
npm install -g n8n
n8n
```

Open:
```
http://localhost:5678
```

### Update
```
npm update -g n8n
```

### One-time run without global install
```
npx n8n
```

## Notes and troubleshooting

- Default port is 5678. If it is in use, change it:
  - Docker: add `-e N8N_PORT=5679 -p 5679:5679`
  - npm: run `set N8N_PORT=5679` then `n8n` in the same terminal
- Data location:
  - Docker: stored in the `n8n_data` volume
  - npm: stored in `%USERPROFILE%\.n8n`
- For local-only use, `http://localhost:5678` is fine. For remote access,
  configure `N8N_HOST`, `N8N_PROTOCOL`, and authentication.
