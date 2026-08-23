# Quick Start Guide — 2BASED

Get up and running in 5 minutes.

## 1️⃣ Install

```bash
git clone https://github.com/unpopularmaxine-bit/2BASED.git
cd 2BASED
chmod +x install.sh
./install.sh
```

## 2️⃣ Configure

Edit `.env` and add at least one LLM provider key:

```bash
# Get your keys:
# DeepSeek: https://platform.deepseek.com
# Groq: https://console.groq.com
# Cerebras: https://www.cerebras.ai
# OpenRouter: https://openrouter.ai

nano .env
```

Example `.env`:
```env
DEEPSEEK_API_KEY=sk-xxx
GROQ_API_KEY=gsk_xxx
DEFAULT_PROVIDER=auto
PORT=3001
NODE_ENV=development
```

## 3️⃣ Run

**Development (with hot reload):**
```bash
./run.sh dev
```

**Production:**
```bash
./run.sh prod
```

**Standalone server:**
```bash
./run.sh server
```

## 4️⃣ Test

```bash
# Make a request to the local server
curl -X POST http://localhost:3001/api/chat \
  -H "Content-Type: application/json" \
  -d '{
    "messages": [{"role": "user", "content": "Hello!"}],
    "provider": "auto"
  }'
```

## 5️⃣ Integrate with Jarvis Flash

Add the 2BASED URL to your Jarvis environment:

```env
# In jarvis-flash-minimal/.env
VITE_2BASED_URL=http://localhost:3001
```

Then restart Jarvis:
```bash
cd ../jarvis-flash-minimal
./run.sh dev
```

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| `No API key found` | Add at least one provider key to `.env` |
| `Port already in use` | Change `PORT` in `.env` or kill process: `lsof -i :3001` |
| `Module not found` | Run `./install.sh` again |
| `Provider timeout` | Increase `REQUEST_TIMEOUT_MS` in `.env` |

---

## Next Steps

- 📖 Read [README.md](./README.md) for full documentation
- 🔧 See [API Reference](./README.md#api-reference) for endpoint details
- 🛠️ Explore [src/](./src/) for provider implementations
- 🧪 Run tests: `./run.sh test`

---

**Need help?** Open an issue or check the main README.
