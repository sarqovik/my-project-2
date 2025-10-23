# ⚙️ Base Auto-Deploy Bot (Failover Edition)

Bot Node.js yang otomatis **deploy smart contract ke jaringan Base Mainnet**:
- 20x deploy pertama (15 menit antar deploy)
- Lanjut otomatis setiap 24 jam
- Multi-RPC failover (Alchemy / Infura / Ankr / 1RPC)
- Retry system + countdown real-time
- Bisa dijalankan terus di Termux atau server

---

## 📦 Instalasi
```bash
pkg update -y && pkg upgrade -y
pkg install -y nodejs git nano
git clone https://github.com/USERNAME/base-autodeploy.git
cd base-autodeploy
npm install
```

---

## ⚙️ Konfigurasi `.env`
```bash
cp .env.example .env
nano .env
```
Isi `PRIVATE_KEY`, `RPC_BASE`, dan (opsional) `RPC_BASE_LIST`.

---

## ▶️ Jalankan Bot
```bash
node deploy-base-auto-failover.mjs
```

Agar tetap hidup walau Termux ditutup:
```bash
pkg install tmux
tmux new -s autodeploy
node deploy-base-auto-failover.mjs
# detach: CTRL+B lalu D
tmux attach -t autodeploy
```

---

## 🧱 Struktur Project
```
base-autodeploy/
├── .env.example
├── README.md
├── package.json
├── deploy-base-auto-failover.mjs
└── contracts/
    └── SimpleStorage.sol
```

---

## 🪄 GitHub Commit
```bash
git init
git add .
git commit -m "Initial commit: Base Auto-Deploy Bot (Failover)"
git branch -M main
git remote add origin https://github.com/USERNAME/base-autodeploy.git
git push -u origin main
```

💡 Uji dulu di Base Sepolia sebelum mainnet.
