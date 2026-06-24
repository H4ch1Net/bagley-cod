# Bagley

A Discord bot for running CTF practice labs and challenges. Built for the cybersecurity club at College of the Desert.

Spin up vulnerable lab environments on demand, solve challenges, and track scores without leaving Discord.

---

## Features

**Lab Management**
- Start isolated Docker containers (DVWA, WebGoat, Juice Shop, Metasploitable)
- Up to 3 concurrent labs per user, auto-cleaned after 4 hours
- Natural language support via OpenRouter AI ("I need a DVWA lab" just works)

**Challenge System**
- 60+ challenges across cryptography, OSINT, forensics, web, password cracking, and more
- Flag submission with point tracking
- Per-user stats and a live leaderboard

**Security**
- Role-based access (requires `@verified-member`)
- Input sanitization blocks injection attempts
- Rate limiting (10 commands/min)
- Containers run on an isolated Docker network with dropped capabilities

---

## Available Labs

| Lab | Focus | Difficulty | Port |
|-----|-------|------------|------|
| dvwa | SQL injection, XSS, command injection | Beginner | 80 |
| webgoat | OWASP Top 10 | Beginner | 8080 |
| juice-shop | Modern web vulnerabilities | Beginner | 3000 |
| metasploitable | Full pentesting environment | Intermediate | 22 |

---

## Challenge Categories

- Cryptography
- OSINT
- Password Cracking
- Forensics
- Web Exploitation
- Enumeration
- Scanning
- Network Traffic Analysis
- Log Analysis

---

## Setup

**Requirements**
- Python 3.12+
- Docker
- A Discord bot token

**Install**

```bash
git clone https://github.com/h4ch1net/bagley-cod.git
cd bagley-cod
pip3 install -r requirements.txt
```

**Configure**

```bash
cp .env.example .env
# Fill in your DISCORD_BOT_TOKEN and optionally OPENROUTER_API_KEY
```

**Docker network**

```bash
docker network create --subnet=172.20.0.0/16 ctf-isolated
```

**Pull lab images**

```bash
docker pull vulnerables/web-dvwa
docker pull webgoat/webgoat:latest
docker pull bkimminich/juice-shop
docker pull tleemcjr/metasploitable2
```

**Run**

```bash
python3 -m discord_bot.bot
```

---

## Deployment (systemd)

```bash
sudo cp bagley-bot.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now bagley-bot

# Logs
journalctl -u bagley-bot -f
```

---

## Commands

```
!start <lab>           Start a lab
!stop <lab>            Stop a running lab
!delete <lab>          Remove a lab
!status                Your active labs
!list                  All available labs

!categories            Challenge categories
!challenges <cat>      Challenges in a category
!solve <id> <flag>     Submit a flag

!leaderboard           Top players
!stats [user]          Score and solve history
!help                  This list
```

**Example session**

```
!start dvwa
  ✅ dvwa-alice-1234 started
  📍 172.20.0.2:80

!challenges cryptography
  crypto-001  Caesar's Secret     100 pts  easy
  crypto-002  Base64 Bonanza      100 pts  easy
  ...

!solve crypto-001 flag{the_quick_brown_fox_jumps_over_the_lazy_dog}
  ✅ Correct! +100 points

!leaderboard
  👑 alice  850 pts  (12 solves)
  🥈 bob    650 pts  (9 solves)
```

---

## Project Structure

```
bagley-cod/
├── config/
│   ├── settings.py          # App config, lab definitions
│   └── security.py          # Input validation, role checks
├── discord_bot/
│   ├── bot.py               # Bot entry point, command handlers
│   ├── commands.py          # Command helpers
│   └── utils.py             # Rate limiter
├── skills/
│   ├── lab_orchestrator.py  # Docker lifecycle management
│   ├── challenge_manager.py # Challenge loading and flag checking
│   ├── stats_manager.py     # Points and leaderboard
│   └── ai_integration.py    # OpenRouter natural language parsing
├── challenges/              # Challenge JSON files
├── openclaw-skill/          # OpenClaw AI assistant skill
├── .env.example
├── bagley-bot.service
└── requirements.txt
```

---

## OpenClaw Skill

Bagley also ships as an [OpenClaw](https://openclaw.dev) skill so it can be used through an AI assistant instead of Discord commands. See `openclaw-skill/SKILL.md` for details.

---

## License

MIT
