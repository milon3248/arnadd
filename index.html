require('dotenv').config();
const express = require('express');
const mysql = require('mysql2/promise');
const bcrypt = require('bcryptjs');
const jwt = require('jsonwebtoken');
const crypto = require('crypto');

const app = express();
app.use(express.json());

// কনফিগারেশন (.env না থাকলে নিচের ডিফল্টগুলো ব্যবহার করবে)
const PORT = process.env.PORT || 3000;
const JWT_SECRET = process.env.JWT_SECRET || 'change_this_secret_key_123';
const CPX_SECURE_HASH = process.env.CPX_SECURE_HASH || 'your_cpx_secret';
const COINS_PER_USD = Number(process.env.COINS_PER_USD || 1000);
const MIN_WITHDRAW_COINS = Number(process.env.MIN_WITHDRAW_COINS || 1000);
const REF_RATE = Number(process.env.REFERRAL_COMMISSION_RATE || 0.05);

const pool = mysql.createPool({
  host: process.env.DB_HOST || '127.0.0.1',
  user: process.env.DB_USER || 'root',
  password: process.env.DB_PASSWORD || '',
  database: process.env.DB_NAME || 'gpt_core',
  waitForConnections: true,
  connectionLimit: 10
});

// ১. সার্ভার চালু হওয়ার সময় অটোমেটিক ডেটাবেস টেবিল তৈরি
async function initDB() {
  const conn = await pool.getConnection();
  try {
    await conn.query(`
      CREATE TABLE IF NOT EXISTS users (
        id INT AUTO_INCREMENT PRIMARY KEY,
        username VARCHAR(50) UNIQUE NOT NULL,
        email VARCHAR(100) UNIQUE NOT NULL,
        password_hash VARCHAR(255) NOT NULL,
        role ENUM('user', 'admin') DEFAULT 'user',
        coin_balance DECIMAL(12, 2) DEFAULT 0.00,
        referral_code VARCHAR(20) UNIQUE NOT NULL,
        referred_by INT DEFAULT NULL,
        last_ip VARCHAR(45),
        is_banned BOOLEAN DEFAULT FALSE,
        created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
      );
    `);
    await conn.query(`
      CREATE TABLE IF NOT EXISTS ptc_ads (
        id INT AUTO_INCREMENT PRIMARY KEY,
        title VARCHAR(120) NOT NULL,
        target_url TEXT NOT NULL,
        duration_seconds INT NOT NULL DEFAULT 10,
        reward_coins DECIMAL(10, 2) NOT NULL,
        is_active BOOLEAN DEFAULT TRUE
      );
    `);
    await conn.query(`
      CREATE TABLE IF NOT EXISTS ptc_logs (
        id INT AUTO_INCREMENT PRIMARY KEY,
        user_id INT NOT NULL,
        ad_id INT NOT NULL,
        started_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
        completed_at TIMESTAMP NULL,
        status ENUM('started', 'completed') DEFAULT 'started'
      );
    `);
    await conn.query(`
      CREATE TABLE IF NOT EXISTS offer_transactions (
        id INT AUTO_INCREMENT PRIMARY KEY,
        user_id INT NOT NULL,
        provider VARCHAR(50) NOT NULL,
        tx_id VARCHAR(120) UNIQUE NOT NULL,
        reward_coins DECIMAL(12, 2) NOT NULL,
        status ENUM('credited', 'reversed') DEFAULT 'credited',
        created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
      );
    `);
    await conn.query(`
      CREATE TABLE IF NOT EXISTS withdrawals (
        id INT AUTO_INCREMENT PRIMARY KEY,
        user_id INT NOT NULL,
        method VARCHAR(50) NOT NULL,
        account_details VARCHAR(255) NOT NULL,
        amount_coins DECIMAL(12, 2) NOT NULL,
        amount_usd DECIMAL(10, 2) NOT NULL,
        status ENUM('pending', 'approved', 'rejected') DEFAULT 'pending',
        admin_note VARCHAR(255) DEFAULT NULL,
        created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
      );
    `);

    // টেস্টিংয়ের জন্য ১টি ডেমো অ্যাড (যদি কোনো অ্যাড না থাকে)
    const [ads] = await conn.query('SELECT COUNT(*) as c FROM ptc_ads');
    if (ads[0].c === 0) {
      await conn.query(
        'INSERT INTO ptc_ads (title, target_url, duration_seconds, reward_coins) VALUES (?, ?, ?, ?)',
        ['Visit Example Site', 'https://example.com', 10, 5.00]
      );
    }
    console.log('✅ Database tables ready!');
  } finally {
    conn.release();
  }
}

// হেল্পার ফাংশন
function getClientIp(req) {
  return (req.headers['x-forwarded-for'] || req.socket.remoteAddress || '').split(',')[0].trim();
}

function auth(req, res, next) {
  const header = req.headers.authorization || '';
  const token = header.startsWith('Bearer ') ? header.slice(7) : null;
  if (!token) return res.status(401).json({ error: 'Unauthorized' });
  try {
    req.user = jwt.verify(token, JWT_SECRET);
    next();
  } catch {
    res.status(401).json({ error: 'Invalid token' });
  }
}

function adminOnly(req, res, next) {
  if (req.user.role !== 'admin') return res.status(403).json({ error: 'Admin only' });
  next();
}

async function creditCoinsWithReferral(conn, userId, amountCoins) {
  const baseCoins = Number(amountCoins);
  if (baseCoins <= 0) return;
  await conn.execute('UPDATE users SET coin_balance = coin_balance + ? WHERE id = ?', [baseCoins, userId]);
  const [rows] = await conn.execute('SELECT referred_by FROM users WHERE id = ?', [userId]);
  if (rows[0]?.referred_by) {
    const comm = Number((baseCoins * REF_RATE).toFixed(2));
    if (comm > 0) {
      await conn.execute(
        'UPDATE users SET coin_balance = coin_balance + ? WHERE id = ? AND is_banned = FALSE',
        [comm, rows[0].referred_by]
      );
    }
  }
}

// ২. ফ্রন্টএন্ড (একই ফাইলের ভেতরেই HTML/CSS/JS)
app.get('/', (req, res) => {
  res.send(`<!DOCTYPE html>
<html lang="bn">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>GPT Earning Platform</title>
<style>
  body { font-family: Arial, sans-serif; max-width: 720px; margin: 20px auto; padding: 0 16px; background: #f4f6f9; color: #222; }
  .card { background: #fff; padding: 18px; border-radius: 10px; box-shadow: 0 2px 6px rgba(0,0,0,0.08); margin-bottom: 16px; }
  input, select, button { width: 100%; padding: 10px; margin: 6px 0; border-radius: 6px; border: 1px solid #ccc; box-sizing: border-box; }
  button { background: #0d6efd; color: #fff; border: none; cursor: pointer; font-weight: bold; }
  button.secondary { background: #6c757d; }
  .hidden { display: none; }
  .ad-item { border: 1px solid #e0e0e0; padding: 10px; border-radius: 6px; margin: 8px 0; }
</style>
</head>
<body>
  <h2>GPT Micro-Task Platform</h2>

  <div id="authBox" class="card">
    <h3>Login / Register</h3>
    <input id="username" placeholder="Username (Register করার সময়)" />
    <input id="email" type="email" placeholder="Email" />
    <input id="password" type="password" placeholder="Password" />
    <input id="refCode" placeholder="Referral Code (Optional)" />
    <button onclick="register()">Register</button>
    <button class="secondary" onclick="login()">Login</button>
    <p id="authMsg"></p>
  </div>

  <div id="dashBox" class="hidden">
    <div class="card">
      <h3>Dashboard</h3>
      <p><b>User:</b> <span id="uName"></span> | <b>Coins:</b> <span id="uBal">0</span></p>
      <p><b>Referral Code:</b> <span id="uRef"></span></p>
      <button class="secondary" onclick="logout()">Logout</button>
    </div>

    <div class="card">
      <h3>PTC Ads (Watch & Earn)</h3>
      <div id="adsList">Loading...</div>
    </div>

    <div class="card">
      <h3>Withdraw Request</h3>
      <select id="wMethod">
        <option value="usdt_trc20">USDT (TRC20)</option>
        <option value="bkash">bKash</option>
        <option value="nagad">Nagad</option>
      </select>
      <input id="wAcc" placeholder="Wallet / Phone Number" />
      <input id="wCoins" type="number" placeholder="Coins (Min 1000)" />
      <button onclick="withdraw()">Request Withdraw</button>
      <p id="wMsg"></p>
    </div>
  </div>

<script>
  let token = localStorage.getItem('gpt_token');

  async function api(path, method='GET', body=null) {
    const res = await fetch(path, {
      method,
      headers: {
        'Content-Type': 'application/json',
        ...(token ? { Authorization: 'Bearer ' + token } : {})
      },
      body: body ? JSON.stringify(body) : null
    });
    return { ok: res.ok, data: await res.json() };
  }

  async function register() {
    const r = await api('/api/auth/register', 'POST', {
      username: username.value, email: email.value, password: password.value, refCode: refCode.value
    });
    authMsg.innerText = r.ok ? 'Account created! Now click Login.' : (r.data.error || 'Error');
  }

  async function login() {
    const r = await api('/api/auth/login', 'POST', { email: email.value, password: password.value });
    if (!r.ok) return authMsg.innerText = r.data.error || 'Login failed';
    token = r.data.token;
    localStorage.setItem('gpt_token', token);
    loadDash();
  }

  function logout() {
    localStorage.removeItem('gpt_token');
    token = null;
    authBox.classList.remove('hidden');
    dashBox.classList.add('hidden');
  }

  async function loadDash() {
    const me = await api('/api/me');
    if (!me.ok) return logout();
    authBox.classList.add('hidden');
    dashBox.classList.remove('hidden');
    uName.innerText = me.data.username;
    uBal.innerText = me.data.coin_balance;
    uRef.innerText = me.data.referral_code;

    const ads = await api('/api/ptc/ads');
    adsList.innerHTML = ads.data.map(a => \`
      <div class="ad-item">
        <b>\${a.title}</b> — \${a.duration_seconds}s — <b>\${a.reward_coins} coins</b>
        <button onclick="startAd(\${a.id}, '\${a.target_url}', \${a.duration_seconds}, this)">Start Ad</button>
      </div>\`).join('') || 'No ads available';
  }

  async function startAd(adId, url, secs, btn) {
    const r = await api('/api/ptc/start/' + adId, 'POST');
    if (!r.ok) return alert(r.data.error);
    window.open(url, '_blank');
    btn.disabled = true;
    let left = secs;
    const t = setInterval(async () => {
      btn.innerText = 'Wait ' + left + 's...';
      if (left-- <= 0) {
        clearInterval(t);
        const c = await api('/api/ptc/claim', 'POST', { logId: r.data.logId });
        alert(c.ok ? 'Earned ' + c.data.credited + ' coins!' : c.data.error);
        loadDash();
      }
    }, 1000);
  }

  async function withdraw() {
    const r = await api('/api/withdraw', 'POST', {
      method: wMethod.value, accountDetails: wAcc.value, amountCoins: Number(wCoins.value)
    });
    wMsg.innerText = r.ok ? 'Submitted! USD: $' + r.data.amountUsd : (r.data.error || 'Error');
    if (r.ok) loadDash();
  }

  if (token) loadDash();
</script>
</body>
</html>`);
});

// ৩. API রাউটসমূহ
app.post('/api/auth/register', async (req, res) => {
  const { username, email, password, refCode } = req.body;
  if (!username || !email || !password) return res.status(400).json({ error: 'Missing fields' });
  const hash = await bcrypt.hash(password, 10);
  const myRef = crypto.randomBytes(4).toString('hex');
  let referredBy = null;
  if (refCode) {
    const [r] = await pool.execute('SELECT id FROM users WHERE referral_code = ?', [refCode]);
    referredBy = r[0]?.id || null;
  }
  try {
    const [result] = await pool.execute(
      'INSERT INTO users (username, email, password_hash, referral_code, referred_by, last_ip) VALUES (?, ?, ?, ?, ?, ?)',
      [username, email, hash, myRef, referredBy, getClientIp(req)]
    );
    res.status(201).json({ userId: result.insertId, referralCode: myRef });
  } catch (err) {
    if (err.code === 'ER_DUP_ENTRY') return res.status(409).json({ error: 'User already exists' });
    res.status(500).json({ error: 'Registration failed' });
  }
});

app.post('/api/auth/login', async (req, res) => {
  const { email, password } = req.body;
  const [rows] = await pool.execute('SELECT * FROM users WHERE email = ?', [email]);
  const user = rows[0];
  if (!user || !(await bcrypt.compare(password, user.password_hash))) {
    return res.status(401).json({ error: 'Invalid credentials' });
  }
  if (user.is_banned) return res.status(403).json({ error: 'Account suspended' });
  await pool.execute('UPDATE users SET last_ip = ? WHERE id = ?', [getClientIp(req), user.id]);
  const token = jwt.sign({ id: user.id, role: user.role }, JWT_SECRET, { expiresIn: '7d' });
  res.json({ token, balance: user.coin_balance, referralCode: user.referral_code });
});

app.get('/api/me', auth, async (req, res) => {
  const [rows] = await pool.execute(
    'SELECT id, username, email, role, coin_balance, referral_code FROM users WHERE id = ?',
    [req.user.id]
  );
  res.json(rows[0]);
});

app.get('/api/ptc/ads', auth, async (req, res) => {
  const [ads] = await pool.execute('SELECT id, title, target_url, duration_seconds, reward_coins FROM ptc_ads WHERE is_active = TRUE');
  res.json(ads);
});

app.post('/api/ptc/start/:adId', auth, async (req, res) => {
  const [ads] = await pool.execute('SELECT * FROM ptc_ads WHERE id = ? AND is_active = TRUE', [req.params.adId]);
  if (!ads.length) return res.status(404).json({ error: 'Ad not found' });
  const [log] = await pool.execute('INSERT INTO ptc_logs (user_id, ad_id, status) VALUES (?, ?, "started")', [req.user.id, ads[0].id]);
  res.json({ logId: log.insertId, targetUrl: ads[0].target_url, durationSeconds: ads[0].duration_seconds });
});

app.post('/api/ptc/claim', auth, async (req, res) => {
  const conn = await pool.getConnection();
  try {
    await conn.beginTransaction();
    const [rows] = await conn.execute(
      `SELECT l.id, l.started_at, a.duration_seconds, a.reward_coins
       FROM ptc_logs l JOIN ptc_ads a ON l.ad_id = a.id
       WHERE l.id = ? AND l.user_id = ? AND l.status = 'started' FOR UPDATE`,
      [req.body.logId, req.user.id]
    );
    if (!rows.length) {
      await conn.rollback();
      return res.status(400).json({ error: 'Invalid or already claimed' });
    }
    const elapsed = (Date.now() - new Date(rows[0].started_at).getTime()) / 1000;
    if (elapsed < rows[0].duration_seconds) {
      await conn.rollback();
      return res.status(400).json({ error: 'Timer incomplete' });
    }
    await conn.execute('UPDATE ptc_logs SET status = "completed", completed_at = NOW() WHERE id = ?', [req.body.logId]);
    await creditCoinsWithReferral(conn, req.user.id, rows[0].reward_coins);
    await conn.commit();
    res.json({ credited: rows[0].reward_coins });
  } catch {
    await conn.rollback();
    res.status(500).json({ error: 'Claim failed' });
  } finally {
    conn.release();
  }
});

app.get('/api/postback/cpx', async (req, res) => {
  const { user_id, amount, tx_id, hash } = req.query;
  if (!user_id || !amount || !tx_id || !hash) return res.status(400).send('Missing params');
  const expected = crypto.createHash('md5').update(`${tx_id}-${CPX_SECURE_HASH}`).digest('hex');
  if (hash !== expected) return res.status(403).send('Invalid hash');

  const conn = await pool.getConnection();
  try {
    await conn.beginTransaction();
    await conn.execute(
      'INSERT INTO offer_transactions (user_id, provider, tx_id, reward_coins) VALUES (?, "cpx", ?, ?)',
      [Number(user_id), String(tx_id), Number(amount)]
    );
    await creditCoinsWithReferral(conn, Number(user_id), Number(amount));
    await conn.commit();
    res.status(200).send('OK');
  } catch (err) {
    await conn.rollback();
    if (err.code === 'ER_DUP_ENTRY') return res.status(200).send('DUPLICATE_IGNORED');
    res.status(500).send('ERROR');
  } finally {
    conn.release();
  }
});

app.post('/api/withdraw', auth, async (req, res) => {
  const { method, accountDetails, amountCoins } = req.body;
  const coins = Number(amountCoins);
  if (!method || !accountDetails || coins < MIN_WITHDRAW_COINS) {
    return res.status(400).json({ error: `Minimum withdraw is ${MIN_WITHDRAW_COINS} coins` });
  }
  const conn = await pool.getConnection();
  try {
    await conn.beginTransaction();
    const [rows] = await conn.execute('SELECT coin_balance FROM users WHERE id = ? FOR UPDATE', [req.user.id]);
    if (Number(rows[0]?.coin_balance || 0) < coins) {
      await conn.rollback();
      return res.status(400).json({ error: 'Insufficient balance' });
    }
    const usd = Number((coins / COINS_PER_USD).toFixed(2));
    await conn.execute('UPDATE users SET coin_balance = coin_balance - ? WHERE id = ?', [coins, req.user.id]);
    const [w] = await conn.execute(
      'INSERT INTO withdrawals (user_id, method, account_details, amount_coins, amount_usd) VALUES (?, ?, ?, ?, ?)',
      [req.user.id, method, accountDetails, coins, usd]
    );
    await conn.commit();
    res.status(201).json({ withdrawalId: w.insertId, amountUsd: usd, status: 'pending' });
  } catch {
    await conn.rollback();
    res.status(500).json({ error: 'Withdraw failed' });
  } finally {
    conn.release();
  }
});

app.post('/api/admin/withdrawals/:id/decision', auth, adminOnly, async (req, res) => {
  const { decision, note } = req.body;
  if (!['approved', 'rejected'].includes(decision)) return res.status(400).json({ error: 'Invalid decision' });
  const conn = await pool.getConnection();
  try {
    await conn.beginTransaction();
    const [rows] = await conn.execute('SELECT * FROM withdrawals WHERE id = ? AND status = "pending" FOR UPDATE', [req.params.id]);
    const w = rows[0];
    if (!w) {
      await conn.rollback();
      return res.status(404).json({ error: 'Not found' });
    }
    await conn.execute('UPDATE withdrawals SET status = ?, admin_note = ? WHERE id = ?', [decision, note || null, w.id]);
    if (decision === 'rejected') {
      await conn.execute('UPDATE users SET coin_balance = coin_balance + ? WHERE id = ?', [w.amount_coins, w.user_id]);
    }
    await conn.commit();
    res.json({ id: w.id, status: decision });
  } catch {
    await conn.rollback();
    res.status(500).json({ error: 'Decision failed' });
  } finally {
    conn.release();
  }
});

initDB().then(() => {
  app.listen(PORT, () => console.log(`🚀 Server running on http://localhost:${PORT}`));
}).catch(err => {
  console.error('❌ Database init failed:', err.message);
});
