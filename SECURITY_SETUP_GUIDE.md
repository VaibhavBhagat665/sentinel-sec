# Security Setup Guide

## 🔐 PyPI 2FA Setup (After Account Recovery)

### Step 1: Install Authenticator App
Choose one:
- **Google Authenticator** (Android/iOS)
- **Microsoft Authenticator** (Android/iOS) ⭐ Recommended
- **Authy** (Multi-device support)

### Step 2: Enable 2FA on PyPI
1. Login to PyPI: https://pypi.org/account/login/
2. Go to Account Settings: https://pypi.org/manage/account/
3. Click **"Add 2FA with authentication application"**
4. Scan QR code with your authenticator app
5. **IMPORTANT:** Download and save the 8 recovery codes!
6. Store recovery codes in:
   - Password manager
   - Secure note in phone
   - Encrypted file backup

### Step 3: Create API Token
1. Go to: https://pypi.org/manage/account/token/
2. Click **"Add API token"**
3. Token name: `sentinel-sec-upload`
4. Scope: **"Entire account"** or **"Project: sentinel-sec"**
5. Copy the token (starts with `pypi-`)
6. Save it securely (you'll only see it once!)

### Step 4: Save Token Locally (Optional)

#### Option A: .pypirc file (Convenient but less secure)
```bash
# Create file: ~/.pypirc (or %USERPROFILE%\.pypirc on Windows)
[pypi]
username = __token__
password = pypi-your-token-here
```

#### Option B: Environment Variable (More secure)
**PowerShell:**
```powershell
# Temporary (current session)
$env:PYPI_TOKEN = "pypi-your-token-here"

# Permanent (add to PowerShell profile)
[System.Environment]::SetEnvironmentVariable('PYPI_TOKEN', 'pypi-your-token-here', 'User')
```

**Use in upload:**
```powershell
python -m twine upload dist/* -u __token__ -p $env:PYPI_TOKEN
```

---

## 🔑 GitHub Security Setup

### SSH Keys (For Git Operations)

1. **Generate SSH key:**
```powershell
ssh-keygen -t ed25519 -C "vaibhavbhagat7461@gmail.com"
# Save to: C:\Users\DELL\.ssh\id_ed25519
```

2. **Add to SSH agent:**
```powershell
Get-Service ssh-agent | Set-Service -StartupType Automatic
Start-Service ssh-agent
ssh-add C:\Users\DELL\.ssh\id_ed25519
```

3. **Copy public key:**
```powershell
cat C:\Users\DELL\.ssh\id_ed25519.pub | clip
```

4. **Add to GitHub:**
   - Go to: https://github.com/settings/keys
   - Click "New SSH key"
   - Paste the key
   - Title: "Dell Laptop"

### Personal Access Token (PAT)

1. Go to: https://github.com/settings/tokens
2. Click "Generate new token (classic)"
3. Scopes needed:
   - ✅ `repo` (Full control of private repositories)
   - ✅ `workflow` (Update GitHub Action workflows)
4. Copy and save the token
5. Use instead of password when pushing:
   ```powershell
   git remote set-url origin https://VaibhavBhagat665:YOUR_TOKEN@github.com/VaibhavBhagat665/sentinel-sec.git
   ```

---

## 🛡️ Project API Keys

### For Users of sentinel-sec:

#### Groq API (Cloud, Fast)
1. Get key: https://console.groq.com/keys
2. Set environment variable:
```powershell
$env:GROQ_API_KEY = "gsk_your_key_here"
```

#### Ollama (Local, Private)
1. Install: https://ollama.ai/download
2. Pull model:
```bash
ollama pull llama3
ollama serve
```

---

## 📝 Security Best Practices

### ✅ DO:
- Use password manager (Bitwarden, 1Password, LastPass)
- Save recovery codes in multiple secure locations
- Use different passwords for different services
- Enable 2FA everywhere possible
- Rotate API tokens every 6 months

### ❌ DON'T:
- Share API tokens in code/commits
- Store passwords in plain text files
- Use same password everywhere
- Ignore 2FA
- Skip saving recovery codes

---

## 🆘 Emergency Recovery

### PyPI:
- Recovery codes (8 codes)
- Email: admin@pypi.org

### GitHub:
- Recovery codes
- SSH key access
- Support: https://support.github.com/

### Lost Everything?
- Email verification
- Proof of ownership (commits, emails, etc.)
- Contact platform support

---

**Remember:** Security > Convenience

Always save backup codes and use a password manager!
