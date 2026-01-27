# Connecting 1kb.howapped.com (GoDaddy) to GitHub Pages

This guide configures your GoDaddy domain to serve a static site at `1kb.howapped.com`, with redirects from the apex and www domains.

**Goal:**
- `https://1kb.howapped.com` → serves your GitHub Pages site
- `https://howapped.com` → redirects to `https://1kb.howapped.com`
- `https://www.howapped.com` → redirects to `https://1kb.howapped.com`

This highlights the [1kb.club](https://1kb.club) project.

---

## What You Need To Do

### 1. Set Custom Domain in GitHub Pages (github.com)

1. Go to [github.com/jonwhittlestone/1kb.howapped.com/settings/pages](https://github.com/jonwhittlestone/1kb.howapped.com/settings/pages)
2. Under **Custom domain**, enter: `1kb.howapped.com`
3. Click **Save**

GitHub will automatically update the CNAME file on the `gh-pages` branch.

---

### 2. Configure GoDaddy DNS (godaddy.com)

1. Log in to [godaddy.com](https://godaddy.com)
2. Go to **My Products** > Find `howapped.com` > Click **DNS** or **Manage DNS**

**Add this CNAME record** (for `1kb.howapped.com`):

| Type | Name | Value | TTL |
|------|------|-------|-----|
| CNAME | 1kb | jonwhittlestone.github.io | 600 |

**IMPORTANT: Do NOT touch these records (they control your Google Workspace email):**
- MX records (mail routing)
- TXT records (SPF/DKIM authentication)
- Any CNAME records for Google services (mail, calendar, etc.)

If you accidentally delete email records, restore them using:
- [Google Workspace MX record values](https://support.google.com/a/answer/174125)
- [Set up MX records for Google Workspace](https://support.google.com/a/answer/16004259)

---

### 3. Set Up Redirects for Apex and WWW (godaddy.com)

To redirect `howapped.com` and `www.howapped.com` to `1kb.howapped.com`:

1. In GoDaddy, go to **My Products** > Find `howapped.com`
2. Click **Manage** (not DNS)
3. Scroll down to **Forwarding** section
4. Click **Add** next to "Domain"
5. Configure:
   - **Forward to:** `https://1kb.howapped.com`
   - **Redirect type:** `Permanent (301)`
   - **Forward settings:** `Forward only`
6. Click **Save**

This will redirect both `howapped.com` and `www.howapped.com` to your 1kb subdomain.

**Note:** If GoDaddy's forwarding doesn't support HTTPS on the source, the redirect will only work for HTTP requests to the apex domain. Users typing `howapped.com` in browsers will still be redirected correctly.

---

### 4. Wait for DNS Propagation

DNS changes typically take 10-30 minutes but can take up to 48 hours.

Check status at [whatsmydns.net](https://www.whatsmydns.net/) - search for `1kb.howapped.com`.

**CLI alternatives:**

```bash
# Check CNAME record for 1kb subdomain
dig 1kb.howapped.com CNAME +short

# Query specific DNS servers to compare propagation
dig @8.8.8.8 1kb.howapped.com CNAME +short      # Google DNS
dig @1.1.1.1 1kb.howapped.com CNAME +short      # Cloudflare DNS
dig @9.9.9.9 1kb.howapped.com CNAME +short      # Quad9 DNS
```

Expected result when propagated:
- CNAME should return `jonwhittlestone.github.io.`

**Flush local DNS cache (if results seem stale):**

```bash
# Flush systemd-resolved cache (Ubuntu/Debian)
sudo resolvectl flush-caches

# Verify it cleared
resolvectl statistics
```

Also flush browser DNS cache:
- **Chrome:** `chrome://net-internals/#dns` → "Clear host cache"
- **Firefox:** Restart browser

**Bypass local cache entirely:**

```bash
# Query Google's DNS directly
dig @8.8.8.8 1kb.howapped.com CNAME +short
```

If this returns `jonwhittlestone.github.io.` but regular `dig` doesn't, your ISP's DNS is still caching old records - just wait for TTL to expire.

---

### 5. Enable HTTPS (github.com)

Once GitHub verifies your DNS (green checkmark on Pages settings):

1. Go to [github.com/jonwhittlestone/1kb.howapped.com/settings/pages](https://github.com/jonwhittlestone/1kb.howapped.com/settings/pages)
2. Check **Enforce HTTPS**

---

## Checklist

- [ ] Set custom domain to `1kb.howapped.com` in GitHub Pages settings
- [ ] Add CNAME record in GoDaddy (`1kb` → `jonwhittlestone.github.io`)
- [ ] Set up domain forwarding in GoDaddy (apex/www → `https://1kb.howapped.com`)
- [ ] Wait for DNS propagation
- [ ] Enable "Enforce HTTPS" in GitHub Pages

---

## Verify It Works

Test all URLs:
- `https://1kb.howapped.com` → should show your site
- `http://howapped.com` → should redirect to `https://1kb.howapped.com`
- `http://www.howapped.com` → should redirect to `https://1kb.howapped.com`

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| "Domain not properly configured" | Check CNAME record in GoDaddy, wait for propagation |
| HTTPS checkbox unavailable | Wait up to 24 hours for GitHub to verify DNS |
| Redirect not working | Check GoDaddy forwarding settings, may take time to activate |

### "Domain is not eligible for HTTPS at this time"

This means GitHub can't verify DNS or provision the SSL certificate yet.

**First, verify DNS is correct:**
```bash
dig @8.8.8.8 1kb.howapped.com CNAME +short
```

If DNS looks correct (shows `jonwhittlestone.github.io.`), try:

1. Remove the custom domain in GitHub Pages settings, click **Save**
2. Re-add `1kb.howapped.com`, click **Save**
3. Wait a few minutes, click **Check again**

If still not working, wait. GitHub's SSL provisioning via Let's Encrypt can take up to 24 hours.
