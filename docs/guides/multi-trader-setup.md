# 🤖 Multi-Trader Setup Guide

**Language:** [English](multi-trader-setup.md) | [中文](multi-trader-setup.zh-CN.md)

Complete guide to running multiple AI trading strategies simultaneously in NOFX.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Core Concepts](#core-concepts)
- [Exchange Account Isolation](#exchange-account-isolation)
- [Prompt System Architecture](#prompt-system-architecture)
- [Configuration Methods](#configuration-methods)
- [Practical Examples](#practical-examples)
- [Best Practices](#best-practices)
- [Troubleshooting](#troubleshooting)

---

## 🎯 Overview

### What is Multi-Trader?

NOFX allows you to run **multiple independent AI traders** simultaneously, each with:
- ✅ Different AI models (DeepSeek, Qwen, Custom)
- ✅ Different exchanges/wallets (isolated balances)
- ✅ Different trading strategies (via prompts)
- ✅ Different coin selections
- ✅ Independent performance tracking

### Key Benefits

```
Portfolio Diversification
├── Strategy: Different trading approaches (Conservative/Balanced/Aggressive)
├── Risk: Isolated capital per trader
├── Performance: A/B testing AI models
└── Flexibility: Mix strategies for optimal portfolio
```

### Quick Start: Template Setup

**Before running multiple traders, set up strategy templates:**

```bash
# 1. Create template files from Prompt Guide
cd /path/to/nofx

# Copy Conservative template (lines 555-631 from docs/prompt-guide.md)
nano prompts/conservative.txt

# Copy Balanced template (lines 673-804 from docs/prompt-guide.md)
nano prompts/balanced.txt

# Copy Aggressive template (lines 836-910 from docs/prompt-guide.md)
nano prompts/aggressive.txt

# 2. Configure traders to use different templates
# Trader 1: system_prompt_template = 'conservative'
# Trader 2: system_prompt_template = 'balanced'
# Trader 3: system_prompt_template = 'aggressive'
```

**See [Prompt System Architecture](#prompt-system-architecture) for detailed setup.**

---

## 🔍 Core Concepts

### How Multiple Traders Work

```go
// Each trader runs in its own goroutine
Trader 1 (DeepSeek + Hyperliquid Wallet A)
├── Every 3 minutes: Analyze market
├── Independent AI calls
├── Independent positions
└── Independent balance tracking

Trader 2 (Qwen + Hyperliquid Wallet B)
├── Every 3 minutes: Analyze market (offset)
├── Independent AI calls
├── Independent positions
└── Independent balance tracking

→ Run CONCURRENTLY, fully ISOLATED
```

### Database Structure

```sql
-- Each trader has ONE AI model and ONE wallet
traders (
    id TEXT PRIMARY KEY,
    ai_model_id TEXT NOT NULL,        -- ONE model
    exchange_id TEXT NOT NULL,        -- ONE exchange config (wallet)
    trading_symbols TEXT DEFAULT '',  -- MULTIPLE coins (comma-separated)
    system_prompt_template TEXT,      -- Base strategy template
    custom_prompt TEXT,               -- Your customizations
    override_base_prompt BOOLEAN,     -- Replace or append?
    ...
)
```

### Important Constraints

| Aspect | Single Trader | Multiple Traders |
|--------|---------------|------------------|
| **AI Models** | ONE per trader | Different per trader |
| **Coins Traded** | MULTIPLE (up to 30) | MULTIPLE per trader |
| **Max Positions** | 3 simultaneously | 3 per trader |
| **Execution** | One goroutine | N concurrent goroutines |
| **LLM Calls** | 480/day (3min interval) | 480 × N/day |

---

## 🏦 Exchange Account Isolation

### ❌ WRONG: Shared Wallet

```
Problem: Multiple traders using SAME private key
──────────────────────────────────────────────────
Trader 1: Hyperliquid Wallet 0xABC... (Private Key X)
Trader 2: Hyperliquid Wallet 0xABC... (Private Key X - SAME!)

Issues:
❌ Balance conflicts (both think they own full balance)
❌ Position collisions (same coin, different decisions)
❌ Unclear performance attribution
❌ Risk of over-leveraging
❌ Nonce conflicts in transactions
```

### ✅ CORRECT: Isolated Wallets

```
Solution: Different Hyperliquid wallets
───────────────────────────────────────────────────
Trader 1: Wallet 0xABC... (Private Key A) → 5000 USDC
Trader 2: Wallet 0xDEF... (Private Key B) → 3000 USDC
Trader 3: Wallet 0x789... (Private Key C) → 2000 USDC

Benefits:
✅ Fully isolated balances (on-chain separation)
✅ No position conflicts (different wallet addresses)
✅ Clear performance tracking
✅ Independent risk management
✅ True decentralization (no centralized sub-accounts)
```

### Setting Up Multiple Wallet Configurations

#### Step 1: Create Hyperliquid Wallets

**Option A: Using MetaMask (Recommended)**

```
1. Install MetaMask browser extension
2. Create new wallet → Save seed phrase securely
3. Switch to Arbitrum network
4. Copy wallet address (0x...)
5. Export private key:
   - Click account → Account Details → Export Private Key
   - Enter password → Copy private key
6. Repeat for additional wallets (or use different accounts)

Tip: Use MetaMask's multiple account feature
     Account 1 → Trader 1 (Conservative)
     Account 2 → Trader 2 (Aggressive)
     Account 3 → Trader 3 (Experimental)
```

**Option B: Using Hardware Wallet (Most Secure)**

```
1. Connect Ledger/Trezor
2. Generate new Ethereum addresses
3. Use different derivation paths for isolation:
   - m/44'/60'/0'/0/0 → Trader 1
   - m/44'/60'/0'/0/1 → Trader 2
   - m/44'/60'/0'/0/2 → Trader 3
4. Export private keys (or use hardware wallet signing)
```

**Option C: Programmatic Generation**

```bash
# Generate new wallet (Node.js example)
npm install ethers

node -e "
const ethers = require('ethers');
const wallet = ethers.Wallet.createRandom();
console.log('Address:', wallet.address);
console.log('Private Key:', wallet.privateKey);
"

# Generate 3 wallets for 3 traders
for i in {1..3}; do
  echo "Trader $i:"
  node -e "const w=require('ethers').Wallet.createRandom(); console.log('Address:',w.address); console.log('Key:',w.privateKey);"
  echo ""
done
```

#### Step 2: Fund Wallets

```
1. Transfer USDC to each wallet on Arbitrum
   - Wallet A: 5000 USDC (conservative strategy)
   - Wallet B: 3000 USDC (aggressive strategy)
   - Wallet C: 2000 USDC (experimental)

2. Bridge to Hyperliquid:
   - Visit: https://app.hyperliquid.xyz
   - Connect wallet
   - Deposit → Bridge from Arbitrum
   - Confirm transaction

3. Verify balances on Hyperliquid
```

#### Step 3: Add Exchange Configurations in NOFX

**Via Database:**

```sql
-- Wallet A (Main Strategy)
INSERT INTO exchanges (
    id, user_id, name, type, enabled,
    api_key,                          -- Private key for Hyperliquid
    hyperliquid_wallet_addr,          -- Wallet address
    testnet
) VALUES (
    'hyperliquid_wallet_a',
    'user_123',
    'Hyperliquid Wallet A - Conservative',
    'dex',
    1,
    '0xYOUR_PRIVATE_KEY_A',           -- Encrypted automatically
    '0xYOUR_WALLET_ADDRESS_A',
    0                                 -- false = mainnet
);

-- Wallet B (Aggressive Strategy)
INSERT INTO exchanges VALUES (
    'hyperliquid_wallet_b',
    'user_123',
    'Hyperliquid Wallet B - Aggressive',
    'dex',
    1,
    '0xYOUR_PRIVATE_KEY_B',           -- Different private key
    '0xYOUR_WALLET_ADDRESS_B',
    0
);

-- Wallet C (Experimental)
INSERT INTO exchanges VALUES (
    'hyperliquid_wallet_c',
    'user_123',
    'Hyperliquid Wallet C - Experimental',
    'dex',
    1,
    '0xYOUR_PRIVATE_KEY_C',           -- Different private key
    '0xYOUR_WALLET_ADDRESS_C',
    0
);
```

**Via Web UI:**

```
1. Log in to http://localhost:3000
2. Navigate to Settings → Exchanges
3. Click "Add Exchange"
4. Fill form:
   - Exchange Type: [Hyperliquid ▼]
   - Name: "Conservative Wallet"
   - Wallet Address: 0xABC...
   - Private Key: 0x123... (encrypted before storage)
   - Network: [Mainnet ▼]
5. Click "Save"
6. Repeat for each wallet
```

#### Step 4: Assign Different Wallets to Traders

```sql
-- Trader 1 → Wallet A (Conservative)
INSERT INTO traders (
    id, user_id, name,
    ai_model_id, exchange_id, initial_balance
) VALUES (
    'trader_conservative',
    'user_123',
    'Conservative Core',
    'deepseek',
    'hyperliquid_wallet_a',      -- Uses Wallet A
    5000.0                        -- Matches on-chain balance
);

-- Trader 2 → Wallet B (Aggressive)
INSERT INTO traders VALUES (
    'trader_aggressive',
    'user_123',
    'Aggressive Altcoins',
    'qwen',
    'hyperliquid_wallet_b',      -- Uses Wallet B
    3000.0
);

-- Trader 3 → Wallet C (Experimental)
INSERT INTO traders VALUES (
    'trader_experimental',
    'user_123',
    'Experimental Strategy',
    'deepseek',
    'hyperliquid_wallet_c',      -- Uses Wallet C
    2000.0
);
```

### Result: Perfect Isolation (On-Chain)

```
Hyperliquid DEX (Arbitrum L2)
│
├── Wallet A (0xABC...): 5000 USDC
│   └── Trader 1: DeepSeek + BTC/ETH
│       ├── Position: BTC-PERP long (1.2 BTC)
│       └── Available: 4200 USDC
│
├── Wallet B (0xDEF...): 3000 USDC
│   └── Trader 2: Qwen + Altcoins
│       ├── Position: SOL-PERP short, AVAX-PERP long
│       └── Available: 1800 USDC
│
└── Wallet C (0x789...): 2000 USDC
    └── Trader 3: DeepSeek + Experimental
        ├── Position: PEPE-PERP long
        └── Available: 1500 USDC

→ ON-CHAIN ISOLATION (blockchain-level separation)
→ NO BALANCE CONFLICTS (different addresses)
→ NO NONCE COLLISIONS (independent transactions)
→ TRANSPARENT ACCOUNTING (view on explorer)
```

### Why Hyperliquid for Multi-Trader?

```
Advantages over CEX (Binance, etc.):
✅ Natural account isolation (wallet = account)
✅ No sub-account management needed
✅ On-chain transparency (verify balances)
✅ Non-custodial (you control private keys)
✅ No KYC per wallet
✅ Lower fees (0.02% maker, 0.05% taker)
✅ No regional restrictions

Considerations:
⚠️ Requires gas for transactions (minimal on Arbitrum)
⚠️ Need to manage multiple private keys securely
⚠️ Lower liquidity than Binance (for large positions)
⚠️ Limited to perpetual futures (no spot)
```

---

## 📝 Prompt System Architecture

### Two-Layer System

NOFX uses a **two-layer prompt system** for maximum flexibility:

```
Layer 1: Base Template Selection (Per-Trader)
├── Location: prompts/*.txt (multiple template files)
├── Selection: Via system_prompt_template database field
├── Examples: "aggressive", "conservative", "balanced", "default"
└── Purpose: Each trader can use a different base strategy

Layer 2: Custom Prompt (Per-Trader)
├── Location: Database field (custom_prompt)
├── Options: Your custom strategy text
└── Purpose: Personalized additions or complete override
```

### Layer 1: Base Templates

#### Setting Up Multiple Templates

**For multi-trader setups, create separate template files:**

```bash
prompts/
├── aggressive.txt       # Aggressive strategy (from Prompt Guide)
├── conservative.txt     # Conservative strategy (from Prompt Guide)
├── balanced.txt         # Balanced strategy (from Prompt Guide)
├── default.txt          # Fallback template
├── Hansen.txt           # Custom user template (example)
├── nof1.txt             # Custom user template (example)
└── taro_long_prompts.txt # Custom user template (example)
```

**Setup Steps:**

1. **Copy templates from Prompt Guide** (`docs/prompt-guide.md`):
```bash
# Create Conservative template
nano prompts/conservative.txt
# Paste Conservative Strategy content (lines 555-631 from prompt-guide.md)

# Create Balanced template
nano prompts/balanced.txt
# Paste Balanced Strategy content (lines 673-804 from prompt-guide.md)

# Create Aggressive template
nano prompts/aggressive.txt
# Paste Aggressive Strategy content (lines 836-910 from prompt-guide.md)
```

2. **Each trader selects a template via `system_prompt_template` field**

#### Template Selection (Per-Trader)

**Each trader can use a different template:**

```sql
-- Trader 1: Uses aggressive.txt
UPDATE traders SET system_prompt_template = 'aggressive' WHERE id = 'trader_1';

-- Trader 2: Uses conservative.txt
UPDATE traders SET system_prompt_template = 'conservative' WHERE id = 'trader_2';

-- Trader 3: Uses balanced.txt
UPDATE traders SET system_prompt_template = 'balanced' WHERE id = 'trader_3';

-- Trader 4: Uses default.txt (fallback)
UPDATE traders SET system_prompt_template = 'default' WHERE id = 'trader_4';
```

**How it works:**
- System loads `prompts/{system_prompt_template}.txt`
- If template not found, falls back to `prompts/default.txt`
- Template name is filename without `.txt` extension

#### How Templates Are Used

```go
// 1. Load base template based on trader's selection
templateName := trader.SystemPromptTemplate  // e.g., "aggressive"
baseTemplate := LoadFile("prompts/" + templateName + ".txt")

// 2. Add dynamic risk constraints
constraints := BuildRiskConstraints(
    accountEquity,
    btcEthLeverage,
    altcoinLeverage
)

// 3. Add custom prompt (if provided)
// 4. Combine all layers
finalPrompt := baseTemplate + constraints + customPrompt
```

**Code Reference:** `decision/engine.go:302-326` and `decision/prompt_manager.go:94-105`

### Layer 2: Custom Prompts

#### Three Configuration Modes

**Mode 1: Template Only (No Custom)**

```sql
UPDATE traders SET
    system_prompt_template = 'aggressive',  -- Uses prompts/aggressive.txt
    custom_prompt = '',
    override_base_prompt = 0
WHERE id = 'trader_id';

-- Result: Only aggressive.txt content + system constraints
```

**Mode 2: Template + Custom (Append) ⭐ RECOMMENDED**

```sql
UPDATE traders SET
    system_prompt_template = 'balanced',    -- Uses prompts/balanced.txt
    custom_prompt = '
## Additional Trend Following Rules
1. Only long when price > EMA20
2. MACD must confirm direction
3. Hold for minimum 2 hours
    ',
    override_base_prompt = 0        -- false = APPEND
WHERE id = 'trader_id';

-- Result: balanced.txt + system constraints + custom additions
```

**Mode 3: Custom Only (Override) ⚠️ NOT RECOMMENDED**

```sql
UPDATE traders SET
    system_prompt_template = 'balanced',  -- Ignored when override = 1
    custom_prompt = '
You are a BTC grid trading bot.
[Complete custom strategy with all risk controls...]
    ',
    override_base_prompt = 1        -- true = REPLACE
WHERE id = 'trader_id';

-- Result: ONLY custom prompt (no template, no system constraints)
-- WARNING: Loses all safety guardrails from official templates
```

#### Configuring Mode 2 Custom Prompts

**Important:** Each trader can have a **different `custom_prompt`** value. This allows running the same base template with different tweaks per trader.

**Configuration Methods:**

**Method 1: Web UI (Recommended)**

```
Dashboard → AI Traders → Edit Trader

┌─────────────────────────────────────────┐
│ Strategy Configuration                  │
├─────────────────────────────────────────┤
│ Base Template: [Balanced       ▼]      │  ← Official template
│                                         │
│ Custom Strategy Prompt:                 │  ← Your Mode 2 additions
│ ┌─────────────────────────────────────┐ │
│ │ ## My Additional Rules             │ │
│ │ 1. Only trade when RSI < 30        │ │
│ │ 2. Avoid 00:00-08:00 UTC           │ │
│ │ 3. Minimum 4-hour hold             │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ ☐ Override base prompt                  │  ← Keep OFF for Mode 2
└─────────────────────────────────────────┘

[Save]
```

**Method 2: API Endpoint**

```bash
# Create your custom additions file
cat > trader1_custom.txt <<'EOF'
## Additional Trend Following Rules
1. Only long when price > EMA20
2. MACD must confirm direction
3. Minimum hold time: 4 hours
EOF

# Send to API
CUSTOM_PROMPT=$(cat trader1_custom.txt)
curl -X PUT http://localhost:8080/api/traders/trader_1/prompt \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer ${JWT_TOKEN}" \
  -d "$(jq -n --arg cp "$CUSTOM_PROMPT" \
    '{custom_prompt: $cp, override_base_prompt: false}')"
```

**Method 3: Direct Database Update**

```sql
-- Update custom_prompt directly in database
UPDATE traders SET
    custom_prompt = '
## Additional Trend Following Rules
1. Only long when price > EMA20
2. MACD must confirm direction
3. Minimum hold time: 4 hours
    ',
    override_base_prompt = 0  -- Mode 2: Append
WHERE id = 'trader_1';
```

**Method 4: Shell Script Helper**

```bash
#!/bin/bash
# update_mode2_custom.sh - Load Mode 2 additions from file

TRADER_ID=$1
CUSTOM_FILE=$2

if [ ! -f "$CUSTOM_FILE" ]; then
    echo "Usage: $0 <trader_id> <custom_file>"
    exit 1
fi

CUSTOM_PROMPT=$(cat "$CUSTOM_FILE")

sqlite3 nofx.db <<EOF
UPDATE traders
SET custom_prompt = '${CUSTOM_PROMPT}',
    override_base_prompt = 0
WHERE id = '${TRADER_ID}';
EOF

echo "✓ Updated Mode 2 custom prompt for ${TRADER_ID}"
```

**Example: Multiple Traders, Same Template, Different Custom Prompts**

```sql
-- All use Balanced template, but with different Mode 2 additions

-- Trader 1: Balanced + Trend Following
INSERT INTO traders VALUES (
    'trader_1', 'user1', 'Balanced Trend',
    'deepseek', 'hyperliquid_wallet_a', 3000,
    3, 0, 10, 15, 'BTC-PERP,ETH-PERP', 0, 0,
    'balanced',           -- Same base template
    '## Trend Following
     1. Only long when price > EMA20
     2. MACD golden cross required
     3. Hold minimum 4 hours',
    0                     -- Mode 2: Append
);

-- Trader 2: Balanced + Mean Reversion
INSERT INTO traders VALUES (
    'trader_2', 'user1', 'Balanced Reversion',
    'qwen', 'hyperliquid_wallet_b', 3000,
    3, 0, 10, 15, 'BTC-PERP,ETH-PERP', 0, 0,
    'balanced',           -- Same base template
    '## Mean Reversion
     1. RSI < 30 → long
     2. RSI > 70 → short
     3. Target: return to EMA20',
    0                     -- Mode 2: Append
);

-- Trader 3: Balanced + Scalping
INSERT INTO traders VALUES (
    'trader_3', 'user1', 'Balanced Scalp',
    'deepseek', 'hyperliquid_wallet_c', 2000,
    3, 0, 15, 20, 'BTC-PERP,ETH-PERP', 0, 0,
    'balanced',           -- Same base template
    '## Scalping Focus
     1. Quick 1-2% moves
     2. Tight 0.5% stop loss
     3. Hold 1-2 hours max',
    0                     -- Mode 2: Append
);
```

**Result:**
```
All traders use prompts/balanced.txt (≥75 confidence, 1:3 risk-reward)
├── Trader 1: Balanced base + Trend following additions
├── Trader 2: Balanced base + Mean reversion additions
└── Trader 3: Balanced base + Scalping additions

→ Same safety guardrails, different specializations
→ Each custom_prompt is independent per trader
```

**File Organization (Optional):**

```bash
prompts/
├── conservative.txt         # Official templates
├── balanced.txt
├── aggressive.txt
└── custom_additions/       # Mode 2 additions (not auto-loaded)
    ├── trend_following.txt
    ├── mean_reversion.txt
    └── scalping.txt
```

**Note:** Files in `custom_additions/` are NOT automatically loaded. Use scripts to read and insert into database.

### Prompt Construction Flow

```go
function buildFinalPrompt(trader) {
    // Override mode: use custom only
    if (trader.override_base_prompt && trader.custom_prompt) {
        return trader.custom_prompt
    }

    // Load base template
    basePrompt = LoadTemplate(trader.system_prompt_template)

    // Add dynamic constraints
    basePrompt += BuildRiskConstraints(trader)

    // No custom: return base only
    if (!trader.custom_prompt) {
        return basePrompt
    }

    // Append mode: combine
    return basePrompt +
           "\n\n# Custom Strategy\n" +
           trader.custom_prompt
}
```

### Summary: Configuration Options Comparison

| Feature | system_prompt_template | custom_prompt (Mode 2) | custom_prompt (Mode 3) |
|---------|------------------------|------------------------|------------------------|
| **Purpose** | Base strategy template | Additions to template | Complete replacement |
| **Storage** | File path (e.g., "balanced") | Text string in database | Text string in database |
| **Location** | `prompts/*.txt` files | Database field | Database field |
| **Loading** | ✅ Auto-loaded from file | ❌ Stored as text | ❌ Stored as text |
| **Safety Guardrails** | ✅ Included in template | ✅ Inherited from template | ❌ Must add manually |
| **override_base_prompt** | N/A | `0` (false) | `1` (true) |
| **Per-Trader** | ✅ Each trader can use different template | ✅ Each trader can have different custom text | ✅ Each trader can have different custom text |
| **Version Control** | ✅ Can use git | ⚠️ Need scripts to export/import | ⚠️ Need scripts to export/import |
| **Sharing** | ✅ Easy (share .txt file) | ⚠️ Need to export from DB | ⚠️ Need to export from DB |
| **Recommended For** | Main strategy selection | Short tweaks/additions | ❌ Not recommended |

**Key Insight:**
- **Different templates** → Use `system_prompt_template` (conservative/balanced/aggressive)
- **Same template + different tweaks** → Use `custom_prompt` in Mode 2
- **Each trader** can have both a different template AND different custom prompt

### Example: Same LLM, Different Strategies

```sql
-- All use DeepSeek, but with different base templates + custom additions

-- Trader 1: Conservative Base + Trend Following Custom
INSERT INTO traders VALUES (
    'trader_conservative', 'user1', 'Conservative Trend',
    'deepseek',                  -- AI model
    'hyperliquid_wallet_a', 5000,
    3, 0, 5, 10,
    'BTC-PERP,ETH-PERP', 0, 0,
    'conservative',              -- Uses prompts/conservative.txt
    '## Additional Trend Focus
     1. Price > EMA20 → consider long only
     2. MACD golden cross required',
    0                            -- Append to conservative.txt
);

-- Trader 2: Aggressive Base + Mean Reversion Custom (SAME AI, DIFFERENT template)
INSERT INTO traders VALUES (
    'trader_aggressive', 'user1', 'Aggressive Reversal',
    'deepseek',                  -- SAME AI
    'hyperliquid_wallet_b', 3000,
    3, 0, 8, 12,
    'BTC-PERP,ETH-PERP,SOL-PERP', 0, 0,
    'aggressive',                -- Uses prompts/aggressive.txt
    '## Mean Reversion Add-on
     1. RSI < 30 → consider long
     2. RSI > 70 → consider short',
    0                            -- Append to aggressive.txt
);

-- Trader 3: Balanced Base, No Custom (SAME AI, clean template)
INSERT INTO traders VALUES (
    'trader_balanced', 'user1', 'Pure Balanced',
    'deepseek',                  -- SAME AI
    'hyperliquid_wallet_c', 4000,
    3, 0, 10, 15,
    'BTC-PERP,ETH-PERP,AVAX-PERP', 0, 0,
    'balanced',                  -- Uses prompts/balanced.txt
    '',                          -- No custom additions
    0
);
```

**Result:**
```
Same AI Model (DeepSeek)
├── Trader 1: Conservative base (≥85 confidence) + Trend following
├── Trader 2: Aggressive base (≥70 confidence) + Mean reversion
└── Trader 3: Balanced base (≥75 confidence) + Pure template

→ COMPLETELY DIFFERENT DECISIONS despite same market data
→ Different risk profiles, entry thresholds, and strategies
```

---

## ⚙️ Configuration Methods

### Method 1: Via Web UI (Recommended)

```
Dashboard → AI Traders → Create New Trader

┌─────────────────────────────────────────┐
│ Basic Configuration                     │
├─────────────────────────────────────────┤
│ Name: [BTC Trend Trader    ]           │
│ AI Model: [DeepSeek        ▼]          │
│ Exchange: [Hyperliquid Wallet A ▼]     │
│ Initial Balance: [3000        ]        │
│ Trading Symbols: [BTC-PERP,ETH-PERP]   │
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│ Strategy Configuration                  │
├─────────────────────────────────────────┤
│ Base Template:                          │
│ Uses prompts/default.txt               │
│ (Configure: Conservative/Balanced/      │
│  Aggressive from Prompt Guide)          │
│                                         │
│ Custom Strategy Prompt:                 │
│ ┌─────────────────────────────────────┐ │
│ │ ## Your custom rules               │ │
│ │ 1. Only trade BTC in uptrends      │ │
│ │ 2. MACD confirmation required      │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ ☐ Override base prompt entirely         │
│   (Advanced: Replace default.txt)       │
└─────────────────────────────────────────┘

[Cancel]  [Create Trader]
```

### Method 2: Via API

```bash
POST /api/traders
Authorization: Bearer <your_jwt_token>
Content-Type: application/json

{
  "name": "Trend Follower",
  "ai_model_id": "deepseek",
  "exchange_id": "hyperliquid_wallet_a",
  "initial_balance": 3000,
  "trading_symbols": "BTC-PERP,ETH-PERP,SOL-PERP",
  "scan_interval_minutes": 3,
  "btc_eth_leverage": 5,
  "altcoin_leverage": 10,
  "system_prompt_template": "",  // Not currently used
  "custom_prompt": "## Trend Following Rules\n1. ...",
  "override_base_prompt": false
}
```

### Method 3: Via Database

```sql
-- Create exchange configs first (wallets)
INSERT INTO exchanges VALUES
    ('hyperliquid_wallet_a', 'user1', 'Wallet A', 'dex', 1,
     '0xPRIVATE_KEY_A', '', 0, '0xWALLET_ADDR_A', '', '', ''),
    ('hyperliquid_wallet_b', 'user1', 'Wallet B', 'dex', 1,
     '0xPRIVATE_KEY_B', '', 0, '0xWALLET_ADDR_B', '', '', '');

-- Create traders
-- Note: system_prompt_template field not currently used
-- All traders use prompts/default.txt + custom_prompt

INSERT INTO traders (
    id, user_id, name, ai_model_id, exchange_id,
    initial_balance, scan_interval_minutes,
    btc_eth_leverage, altcoin_leverage,
    trading_symbols, use_coin_pool, use_oi_top,
    system_prompt_template, custom_prompt, override_base_prompt
) VALUES
    ('trader_1', 'user1', 'Conservative', 'deepseek', 'hyperliquid_wallet_a',
     5000, 3, 5, 5, 'BTC-PERP,ETH-PERP', 0, 0,
     '', '## Conservative additions\n- High certainty only', 0),

    ('trader_2', 'user1', 'Aggressive', 'qwen', 'hyperliquid_wallet_b',
     3000, 3, 10, 15, '', 1, 1,
     '', '## Aggressive additions\n- Higher risk tolerance', 0);

-- Start traders (via web UI or API)
```

---

## 🎯 Practical Examples

### Example 1: A/B Testing AI Models

**Goal:** Compare DeepSeek vs Qwen using same strategy template

```sql
-- Setup: Same balanced strategy, different AI models, different wallets
INSERT INTO traders VALUES
    ('test_deepseek', 'user1', 'DeepSeek Test',
     'deepseek', 'hyperliquid_wallet_a', 1000, 3, 5, 10,
     'BTC-PERP,ETH-PERP,SOL-PERP', 0, 0,
     'balanced',  -- Both use prompts/balanced.txt
     '',          -- No custom additions for fair comparison
     0),

    ('test_qwen', 'user1', 'Qwen Test',
     'qwen', 'hyperliquid_wallet_b', 1000, 3, 5, 10,
     'BTC-PERP,ETH-PERP,SOL-PERP', 0, 0,
     'balanced',  -- Same template
     '',          -- No custom additions
     0);

-- Monitor competition dashboard for 2-4 weeks
-- Winner = Higher Sharpe ratio
```

**Expected Results:**
```
After 4 weeks:
├── DeepSeek: +12.5% ROI, Sharpe 1.8, 58% win rate
└── Qwen:     +9.2% ROI, Sharpe 1.4, 52% win rate
    → Conclusion: DeepSeek performs better with balanced strategy
```

### Example 2: Market Segmentation by Risk Profile

**Goal:** Different risk strategies for different market segments

```sql
-- Wallet 1: Large Caps (0xABC... - 5000 USDC)
-- Wallet 2: Mid Caps (0xDEF... - 3000 USDC)
-- Wallet 3: Low Caps (0x789... - 1000 USDC)

-- Trader 1: Large Caps with Conservative Template
INSERT INTO traders VALUES (
    'trader_largecap', 'user1', 'Large Cap Core',
    'deepseek', 'hyperliquid_wallet_a', 5000, 5, 5, 5,
    'BTC-PERP,ETH-PERP', 0, 0,
    'conservative',  -- Uses prompts/conservative.txt (≥85 confidence)
    '## Large Cap Focus
     - Only BTC/ETH (highest liquidity)
     - Long-term trend following
     - Minimum hold time 12 hours',
    0  -- Append to conservative template
);

-- Trader 2: Mid Caps with Balanced Template
INSERT INTO traders VALUES (
    'trader_midcap', 'user1', 'Mid Cap Rotation',
    'qwen', 'hyperliquid_wallet_b', 3000, 3, 8, 12,
    'SOL-PERP,AVAX-PERP,ATOM-PERP,LINK-PERP', 0, 0,
    'balanced',      -- Uses prompts/balanced.txt (≥75 confidence)
    '## Mid Cap Rotation
     - Momentum tracking
     - Stop loss 1.5%, take profit 4%
     - Hold time 4-8 hours',
    0  -- Append to balanced template
);

-- Trader 3: Low Caps with Aggressive Template
INSERT INTO traders VALUES (
    'trader_lowcap', 'user1', 'Low Cap Speculation',
    'deepseek', 'hyperliquid_wallet_c', 1000, 3, 15, 20,
    'PEPE-PERP,WIF-PERP,DOGE-PERP', 0, 0,
    'aggressive',    -- Uses prompts/aggressive.txt (≥70 confidence)
    '## High Volatility Focus
     - Fast entries/exits
     - Stop loss 0.8%, take profit 2%
     - Hold time 1-3 hours',
    0  -- Append to aggressive template
);
```

**Result:**
```
Portfolio: $9,000 total (on-chain verified)
├── Large Caps (55%): 5000 USDC - Conservative template (≥85 conf) - Stable
├── Mid Caps (33%):   3000 USDC - Balanced template (≥75 conf) - Growth
└── Low Caps (11%):   1000 USDC - Aggressive template (≥70 conf) - High risk

Strategy Differentiation:
├── Conservative: High certainty, max 2 positions, small size
├── Balanced: Moderate certainty, max 3 positions, medium size
└── Aggressive: Lower certainty, max 3 positions, large size

All balances verifiable on Arbitrum block explorer
```

### Example 3: Time-Based Diversification

**Goal:** Different scan intervals + templates for different timeframes

```sql
-- Fast Scalping (Wallet A: 0xABC...)
INSERT INTO traders VALUES (
    'trader_scalp', 'user1', 'Scalper',
    'deepseek', 'hyperliquid_wallet_a', 2000,
    3,                          -- 3-minute scan (fast)
    10, 15, 'BTC-PERP,ETH-PERP', 0, 0,
    'aggressive',               -- Aggressive template for quick trades
    '## Scalping Focus
     - Capture short-term moves (1-2 hours)
     - Quick entries on momentum
     - Tight stop losses (0.5%)
     - Target 1-2% profits',
    0  -- Append to aggressive.txt
);

-- Swing Trading (Wallet B: 0xDEF...)
INSERT INTO traders VALUES (
    'trader_swing', 'user1', 'Swing Trader',
    'qwen', 'hyperliquid_wallet_b', 3000,
    10,                         -- 10-minute scan (medium)
    8, 12, 'BTC-PERP,ETH-PERP,SOL-PERP', 0, 0,
    'balanced',                 -- Balanced template for swing
    '## Swing Trading Focus
     - Hold time 4-24 hours
     - Enter after trend confirmation
     - Normal stop/take profit ranges',
    0  -- Append to balanced.txt
);

-- Position Trading (Wallet C: 0x789...)
INSERT INTO traders VALUES (
    'trader_position', 'user1', 'Position Trader',
    'deepseek', 'hyperliquid_wallet_c', 5000,
    30,                         -- 30-minute scan (slow)
    5, 5, 'BTC-PERP,ETH-PERP', 0, 0,
    'conservative',             -- Conservative template for long holds
    '## Position Trading Focus
     - Hold time > 24 hours
     - Only strong established trends
     - Wider stop losses (3-5%)
     - Larger profit targets',
    0  -- Append to conservative.txt
);
```

### Example 4: Strategy Template Comparison

**Goal:** Test all three official templates simultaneously

```sql
-- Conservative Template Trader
INSERT INTO traders VALUES (
    'trader_conservative_test', 'user1', 'Conservative Test',
    'deepseek', 'hyperliquid_wallet_a', 3000, 3, 10, 15,
    'BTC-PERP,ETH-PERP', 0, 0,
    'conservative',  -- ≥85 confidence, max 2 positions, 0.5x equity
    '',              -- No custom additions
    0
);

-- Balanced Template Trader
INSERT INTO traders VALUES (
    'trader_balanced_test', 'user1', 'Balanced Test',
    'deepseek', 'hyperliquid_wallet_b', 3000, 3, 10, 15,
    'BTC-PERP,ETH-PERP', 0, 0,
    'balanced',      -- ≥75 confidence, max 3 positions, 0.8-1.5x equity
    '',              -- No custom additions
    0
);

-- Aggressive Template Trader
INSERT INTO traders VALUES (
    'trader_aggressive_test', 'user1', 'Aggressive Test',
    'deepseek', 'hyperliquid_wallet_c', 3000, 3, 10, 15,
    'BTC-PERP,ETH-PERP', 0, 0,
    'aggressive',    -- ≥70 confidence, max 3 positions, 1.2-1.5x equity
    '',              -- No custom additions
    0
);
```

**Expected Results After 2 Weeks:**
```
Conservative: +8%, Sharpe 2.1, 72% win rate, 12 trades
Balanced:     +15%, Sharpe 1.6, 65% win rate, 28 trades
Aggressive:   +22%, Sharpe 1.2, 54% win rate, 48 trades

Observations:
├── Conservative: Highest Sharpe, best risk-adjusted returns
├── Balanced: Best all-around, moderate risk/reward
└── Aggressive: Highest returns, but higher volatility

→ Choose template based on your risk tolerance
```

---

## ✅ Best Practices

### 1. Wallet Security

```
✅ DO:
- Use hardware wallets for large amounts (>$10k)
- Store private keys in encrypted password manager
- Never share private keys across traders
- Enable 2FA on MetaMask/wallet apps
- Keep backup seed phrases offline
- Use different wallets per strategy

❌ DON'T:
- Store private keys in plain text
- Reuse the same wallet for multiple traders
- Share wallets between different strategies
- Use testnet and mainnet with same keys
- Commit private keys to GitHub
```

### 2. Capital Allocation

```
Conservative Portfolio ($10,000):
├── 50% ($5,000): Wallet A - BTC/ETH only, 5x leverage
├── 30% ($3,000): Wallet B - Large cap altcoins, 10x leverage
├── 15% ($1,500): Wallet C - Mid cap rotation, 12x leverage
└── 5%  ($500):   Wallet D - Experimental/low caps, 15x leverage

Aggressive Portfolio ($10,000):
├── 30% ($3,000): Wallet A - BTC/ETH, 10x leverage
├── 40% ($4,000): Wallet B - Altcoins, 15x leverage
├── 20% ($2,000): Wallet C - Momentum trading, 20x leverage
└── 10% ($1,000): Wallet D - High-risk speculation, 25x leverage

All balances on-chain verifiable!
```

### 3. Scan Interval Optimization

```
# Prevent simultaneous API calls

Trader 1: scan_interval_minutes = 3
Trader 2: scan_interval_minutes = 4
Trader 3: scan_interval_minutes = 5

Benefits:
✅ Reduced rate limit conflicts
✅ Staggered decision cycles
✅ Better API quota utilization
✅ Lower Hyperliquid node load
```

### 4. Gas Management (Hyperliquid-Specific)

```
# Keep small ETH balance for gas in each wallet

Wallet A: 0.01 ETH (conservative, low frequency)
Wallet B: 0.02 ETH (aggressive, high frequency)
Wallet C: 0.015 ETH (medium frequency)

# Monitor gas balances
SELECT
    e.name,
    e.hyperliquid_wallet_addr,
    -- Check on-chain ETH balance
FROM exchanges e
WHERE e.type = 'dex';

# Auto-alerts when gas < 0.005 ETH (implement monitoring)
```

### 5. Starting Small

```
Phase 1 (Week 1): Single wallet, $100-500
├── Learn Hyperliquid interface
├── Understand perp mechanics
├── Monitor AI decisions
└── Verify on-chain transactions

Phase 2 (Week 2-4): Add second wallet, $500-1000
├── A/B test AI models
├── Compare strategies
└── Analyze competition data

Phase 3 (Month 2+): Full portfolio, $1000+
├── 3-5 wallets
├── Diversified strategies
└── Scale successful approaches
```

### 6. Performance Monitoring

```bash
# Daily checks
- Review equity curves (dashboard)
- Check Sharpe ratios (>1.0 target)
- Monitor win rates (>50% target)
- Verify transactions on Arbiscan
- Check gas consumption

# Weekly analysis
- Review decision logs
- Analyze CoT (Chain of Thought)
- Identify best/worst performers
- Verify on-chain PnL matches internal tracking
- Adjust prompts if needed

# Monthly review
- Calculate total portfolio return
- Verify all wallet balances on-chain
- Rebalance capital allocation
- Sunset underperforming traders
- Scale up winners
- Consolidate small wallets if needed
```

### 7. On-Chain Transparency

```
Verify Everything On-Chain:
├── Wallet balances: https://arbiscan.io/address/0xYOUR_WALLET
├── Transaction history: Filter by address
├── Position sizes: Check Hyperliquid UI
└── PnL verification: Compare NOFX vs on-chain

Benefits:
✅ Trustless verification
✅ Audit trail
✅ Tax reporting (export transactions)
✅ Dispute resolution
```

---

## 🐛 Troubleshooting

### Issue: Traders Not Starting

**Symptoms:**
```
Trader status shows "stopped"
No decision logs generated
No API calls in logs
```

**Solutions:**
```bash
# 1. Check database configuration
SELECT id, name, is_running, ai_model_id, exchange_id
FROM traders
WHERE id = 'your_trader_id';

# 2. Verify wallet configuration
SELECT id, name, enabled, hyperliquid_wallet_addr
FROM exchanges
WHERE id = 'your_exchange_id';

# 3. Verify wallet has funds
# Visit: https://app.hyperliquid.xyz
# Connect wallet → Check balance

# 4. Check private key is valid
# Try signing a message with the key

# 5. Restart via API
POST /api/traders/your_trader_id/stop
POST /api/traders/your_trader_id/start
```

### Issue: Transaction Failures

**Symptoms:**
```
Orders not executing
"Insufficient balance" errors
Nonce errors in logs
```

**Solutions:**
```sql
-- 1. Check wallet balance on-chain
-- Visit: https://arbiscan.io/address/0xYOUR_WALLET

-- 2. Verify USDC balance on Hyperliquid
-- Visit: https://app.hyperliquid.xyz

-- 3. Check gas (ETH) balance
-- Each wallet needs ~0.01 ETH for gas

-- 4. Verify private key matches wallet address
SELECT
    hyperliquid_wallet_addr,
    api_key  -- Should derive to same address
FROM exchanges
WHERE id = 'your_exchange_id';

-- 5. Check for nonce conflicts
-- If multiple traders use same wallet (WRONG):
SELECT t.name, t.exchange_id, e.hyperliquid_wallet_addr
FROM traders t
JOIN exchanges e ON t.exchange_id = e.id
GROUP BY e.hyperliquid_wallet_addr
HAVING COUNT(*) > 1;
-- ↑ If any results, you have multiple traders sharing a wallet!
```

### Issue: Balance Conflicts

**Symptoms:**
```
Multiple traders reporting same total equity
Position opening fails with insufficient margin
Confusing performance metrics
```

**Solutions:**
```sql
-- Check if traders share wallet address
SELECT
    t.id, t.name, t.exchange_id,
    e.hyperliquid_wallet_addr
FROM traders t
JOIN exchanges e ON t.exchange_id = e.id
WHERE t.user_id = 'your_user_id'
ORDER BY e.hyperliquid_wallet_addr;

-- If same wallet_addr appears multiple times:
-- 1. Create new wallet
-- 2. Add as new exchange config
-- 3. Transfer funds to new wallet
-- 4. Update trader to use new wallet

UPDATE traders
SET exchange_id = 'new_wallet_config_id'
WHERE id = 'trader_id';

-- 5. Restart affected traders
```

### Issue: Prompt Not Applied

**Symptoms:**
```
AI decisions don't reflect custom strategy
Custom rules seem ignored
Same behavior as default template
```

**Solutions:**
```sql
-- 1. Verify prompt configuration
SELECT
    id, name,
    system_prompt_template,
    LENGTH(custom_prompt) as custom_length,
    override_base_prompt
FROM traders
WHERE id = 'your_trader_id';

-- 2. Check decision logs for actual prompt sent
-- File: decision_logs/your_trader_id/latest.json
-- Look for: "system_prompt" field

-- 3. If override=1 but custom_prompt is empty:
UPDATE traders
SET override_base_prompt = 0
WHERE id = 'your_trader_id' AND custom_prompt = '';

-- 4. Restart trader to apply changes
```

### Issue: High Gas Costs (Hyperliquid-Specific)

**Symptoms:**
```
ETH balance depleting quickly
High transaction fees
Too many position updates
```

**Solutions:**
```sql
-- 1. Check scan intervals (more frequent = more gas)
SELECT id, name, scan_interval_minutes,
       (24 * 60 / scan_interval_minutes) as daily_cycles
FROM traders
WHERE is_running = 1;

-- 2. Increase intervals if too frequent
UPDATE traders
SET scan_interval_minutes = 5  -- From 3 to 5
WHERE scan_interval_minutes < 5;

-- 3. Reduce position churn
UPDATE traders
SET custom_prompt = custom_prompt || '
## Gas Optimization
- Avoid frequent position updates
- Minimum hold time: 1 hour
- Combine multiple actions when possible
'
WHERE exchange_id LIKE 'hyperliquid%';

-- 4. Monitor gas usage
-- Track ETH spent: https://arbiscan.io/address/0xYOUR_WALLET
```

### Issue: Wallet Compromised

**Symptoms:**
```
Unexpected transactions
Balance disappearing
Unauthorized position changes
```

**Immediate Actions:**
```bash
# 1. STOP ALL TRADERS IMMEDIATELY
POST /api/traders/trader_id/stop  # For each trader

# 2. Transfer remaining funds to new wallet
# Use Hyperliquid UI or direct transfer

# 3. Revoke compromised wallet
UPDATE exchanges
SET enabled = 0,
    api_key = ''  -- Clear private key
WHERE hyperliquid_wallet_addr = '0xCOMPROMISED_WALLET';

# 4. Create new wallet
# Generate fresh private key
# Never reuse compromised wallet

# 5. Update traders to use new wallet
UPDATE traders
SET exchange_id = 'new_secure_wallet'
WHERE exchange_id = 'compromised_wallet_id';

# 6. Review security practices
# - How was key leaked?
# - Improve key storage
# - Consider hardware wallet
```

### Issue: Traders Making Similar Decisions

**Symptoms:**
```
All traders opening same positions
No diversification benefit
Custom prompts seem ineffective
```

**Solutions:**
```sql
-- 1. Verify different prompts are configured
SELECT
    id, name,
    system_prompt_template,
    SUBSTR(custom_prompt, 1, 50) as prompt_preview
FROM traders;

-- 2. Use different custom prompts (same base template)
-- All traders share prompts/default.txt, but add custom strategies
UPDATE traders SET custom_prompt = '
## Conservative Additions
- Only high certainty setups (confidence > 85)
- Prefer BTC/ETH over altcoins
' WHERE id = 'trader_1';

UPDATE traders SET custom_prompt = '
## Aggressive Additions
- Trade high momentum coins
- Accept confidence > 70
- Faster entries and exits
' WHERE id = 'trader_2';

-- 3. Add more specific custom prompts
UPDATE traders
SET custom_prompt = '
## Trend Following (Long Only)
- Only trade uptrends
- Never open shorts
- MACD > 0 required
'
WHERE id = 'trader_trend';

UPDATE traders
SET custom_prompt = '
## Range Trading (Mean Reversion)
- Trade range-bound markets
- RSI < 30 → long, > 70 → short
- Avoid trending markets
'
WHERE id = 'trader_range';

-- 4. Restart all traders to apply changes
```

---

## 📊 Performance Comparison

### Viewing Multi-Trader Dashboard

```
http://localhost:3000/competition

Features:
├── Real-time equity curves (all traders)
├── Leaderboard (sorted by Sharpe ratio)
├── Win rate comparison
├── Profit factor metrics
├── Position count tracking
└── Wallet address display (verify on-chain)
```

### Competition Metrics

```json
{
  "traders": [
    {
      "id": "trader_conservative",
      "name": "Conservative Core",
      "ai_model": "deepseek",
      "wallet_address": "0xABC...123",
      "initial_balance": 5000,
      "current_equity": 5638.50,
      "total_pnl_pct": 12.77,
      "sharpe_ratio": 1.85,
      "win_rate": 62.5,
      "total_trades": 48,
      "rank": 1
    },
    {
      "id": "trader_aggressive",
      "name": "Aggressive Altcoins",
      "ai_model": "qwen",
      "wallet_address": "0xDEF...456",
      "initial_balance": 3000,
      "current_equity": 3267.30,
      "total_pnl_pct": 8.91,
      "sharpe_ratio": 1.23,
      "win_rate": 54.2,
      "total_trades": 83,
      "rank": 2
    }
  ]
}
```

### On-Chain Verification

```bash
# Verify trader balances on Arbitrum
curl https://api.arbiscan.io/api \
  ?module=account \
  &action=balance \
  &address=0xYOUR_WALLET \
  &tag=latest

# Verify transactions
https://arbiscan.io/address/0xYOUR_WALLET

# Export for tax reporting
# Arbiscan → Export → CSV
```

### Exporting Data

```bash
# Export equity history for analysis
GET /api/equity-history?trader_id=trader_conservative

# Batch export all traders
POST /api/equity-history-batch
{
  "trader_ids": ["trader_1", "trader_2", "trader_3"]
}

# Download decision logs
# Location: decision_logs/{trader_id}/*.json

# Export on-chain transactions
# Visit: https://arbiscan.io/exportData
# Select: Address → Your wallet → Export Txns
```

---

## 🔐 Security Best Practices

### Private Key Management

```
Tier 1: Small Amounts (<$1,000)
├── MetaMask browser extension
├── Password-protected
└── Backup seed phrase offline

Tier 2: Medium Amounts ($1,000-$10,000)
├── Hardware wallet (Ledger/Trezor)
├── PIN protection
└── Multiple backup seed phrases

Tier 3: Large Amounts (>$10,000)
├── Multi-sig wallet (e.g., Gnosis Safe)
├── 2-of-3 or 3-of-5 signatures
├── Separate signers (different devices)
└── Cold storage for majority of funds
```

### Operational Security

```
✅ DO:
- Use separate wallets per strategy
- Keep private keys in hardware wallet
- Test with small amounts first
- Monitor transactions daily
- Set up alerts for large movements
- Regular security audits

❌ DON'T:
- Store keys in browser localStorage
- Share screens with keys visible
- Use public WiFi for trading
- Keep all funds in one wallet
- Ignore transaction confirmations
- Skip 2FA on accounts
```

---

## 🔗 Related Documentation

- [Prompt Guide](../prompt-guide.md) - Detailed prompt engineering
- [Architecture](../architecture/README.md) - System design overview
- [FAQ](faq.en.md) - Common questions
- [Troubleshooting](TROUBLESHOOTING.md) - Detailed debugging
- [Hyperliquid Docs](https://hyperliquid.gitbook.io/) - Official DEX documentation

---

## 🆘 Need Help?

**Questions or Issues?**

- 💬 [Telegram Community](https://t.me/nofx_dev_community)
- 🐛 [GitHub Issues](https://github.com/tinkle-community/nofx/issues)
- 📧 Email: support@nofx.trading
- 🐦 Twitter: [@nofx_official](https://x.com/nofx_official)
- 📚 [Hyperliquid Discord](https://discord.gg/hyperliquid) - DEX-specific help

---

**Last Updated:** 2025-01-19
**Version:** 3.0.0 (Hyperliquid Edition)
**Maintained By:** NOFX Development Team

[← Back to Guides Home](README.md)
