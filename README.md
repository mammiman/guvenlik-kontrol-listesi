# Web app security checklist

14 security checks to go through before you launch your web app. Made especially for projects written quickly with AI help ("vibe-coded").

**[Open the checklist in English →](skills/guvenlik-kontrolu/references/checklist.md)** · [Türkçe](guvenlik-kontrol-listesi.md)

## What does it cover?

| Area | Checks |
|---|---|
| Access and identity | Admin page, id in the URL, signing up as admin, login attempts |
| Payments and orders | Price, negative quantity, payment webhook, coupon |
| Secrets | API key, `.env` file |
| Input and content | XSS, file upload, SQL and NoSQL injection |
| AI | Prompt injection |

Each check explains the problem, the fix and a test you can try on your own app. Some also include a short code example.

## How to use it

**By hand:** Go through the 14 checks one by one. The Turkish version ends with a list you can tick off, with the critical items first.

**With a coding assistant:** Copy the checklist into your project and ask your assistant to review the code against it. The Turkish version includes a ready-made prompt.

**As a Claude Code skill:** Copy the [skills/guvenlik-kontrolu](skills/guvenlik-kontrolu) folder into your personal skills folder.

macOS, Linux or Git Bash:

```bash
git clone https://github.com/mammiman/guvenlik-kontrol-listesi.git
mkdir -p ~/.claude/skills
cp -r guvenlik-kontrol-listesi/skills/guvenlik-kontrolu ~/.claude/skills/
```

Windows PowerShell:

```powershell
git clone https://github.com/mammiman/guvenlik-kontrol-listesi.git
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse -Force guvenlik-kontrol-listesi\skills\guvenlik-kontrolu "$HOME\.claude\skills\"
```

Then type `/guvenlik-kontrolu` in your project ("güvenlik kontrolü" is Turkish for "security check"). The skill can also start on its own while related code is being written. It writes its report in your language.

Run the tests only on your own app or on systems you have explicit permission to test.

## Limits

This list is a starting point and does not replace a full security audit. The code examples are for guidance, so adapt them to your project and test them.
