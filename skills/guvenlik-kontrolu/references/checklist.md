# Web application security checklist

14 flaws that are common in apps written quickly with AI help ("vibe-coded"), with fixes and tests.

> Run the tests only on your own app or on systems you have explicit permission to test, preferably in a test environment.

## Contents

- Access and identity: 1, 2, 8, 9
- Payments and orders: 4, 5, 6, 7
- Secrets: 3, 13
- Input and content: 11, 12, 14
- AI: 10

## Access and identity

### 1. Admin page
- **Problem:** Hiding the button does not protect the page. Anyone who knows the address can open it.
- **Fix:** Check the session and role on the server for every admin page **and** every API endpoint behind it.
- **Test:** Call the admin API directly as a normal user. It must return `403`.

### 2. Id in the URL
- **Problem:** Someone who changes `/orders/123` to `/orders/124` sees another person's order (IDOR).
- **Fix:** Add an ownership or membership condition to the query.
- **Test:** As user A, try to read, change and delete user B's record. All three must be rejected.
- **Note:** Unguessable ids (UUIDs) do not replace this check.
- **Realtime:** Apply the same rule to WebSocket rooms and channels. Check membership before a user joins, and remove them from the room when they lose access.

```sql
SELECT * FROM orders WHERE id = $1 AND user_id = $2;
```

```js
socket.on("joinGroup", async (groupId) => {
  if (await isMember(socket.user.id, groupId)) socket.join(`group:${groupId}`);
});
```

### 8. Signing up as admin
- **Problem:** If the request body is written to the database as is, an added `"role": "admin"` field is saved too.
- **Fix:** Accept only the fields you allow and assign the role on the server. Do the same for profile updates.
- **Test:** Add a `role` field to sign-up and profile update requests. The role must not change.

```js
const { email, password, name } = req.body;
await createUser({ email, password, name, role: "user" });
```

### 9. Login attempts
- **Problem:** A 6-digit code has only 1 million possibilities, and weak passwords are guessed from lists. Without a limit, both can be tried automatically.
- **Fix:** Limit attempts per account and per IP, and lock temporarily after repeated failures. A general request limit for the whole API is usually too high to stop guessing.
- **Test:** Enter a wrong password or code repeatedly. You must be blocked after a few attempts.
- **Note:** Codes should expire quickly and work only once.

## Payments and orders

### 4. Price
- **Problem:** A price sent by the browser can be changed to 1.
- **Fix:** Accept only the product id and quantity from the client. Calculate the price and total from the database.
- **Test:** Change the price in the request. The amount to pay must not change.

### 5. Negative quantity
- **Problem:** A quantity of -1 can lower the total or create a refund. Negative amounts can also distort scores and statistics.
- **Fix:** Check the type, minimum, maximum and whole-number rule on the server.
- **Test:** Send `-1`, `0`, `1.5`, `999999999`, an empty value and text. All must be rejected.

```js
const Order = z.object({
  productId: z.string().uuid(),
  quantity: z.number().int().min(1).max(100),
});
```

### 6. Payment webhook
- **Problem:** Anyone who finds the webhook address can send a fake "payment succeeded" message.
- **Fix:** Verify the payment provider's signature with its official library.
- **Test:** Send one request without a signature and one with a wrong signature. Both must be rejected and the order status must not change.
- **Note:** The signature is usually calculated over the raw request body, so verify it before parsing the JSON. If the same event arrives twice, process it once.

### 7. Coupon
- **Problem:** Simultaneous requests can pass the check before the coupon is marked as used.
- **Fix:** Check and mark in one atomic operation.
- **Test:** Send 20 simultaneous requests with the same coupon. Only one may succeed.

```sql
-- Single-use coupon: no returned row means invalid or already used
UPDATE coupons SET used_by = $1, used_at = now()
WHERE code = $2 AND used_at IS NULL
RETURNING id;
```

For coupons valid once per user, use a `UNIQUE` constraint on `(coupon_id, user_id)`.

## Secrets

### 3. API key
- **Problem:** Every key in frontend code can be read in the browser, even after a build.
- **Fix:** Call the external service from the backend. The frontend talks only to your own backend.
- **Test:** Search for your keys in the built files and in the Network tab.
- **Note:** Variables starting with `NEXT_PUBLIC_` or `VITE_` are sent to the browser, so never put secrets in them. Some services have keys designed to be public. Those are fine, but the access rules (for example Supabase RLS) must be set up correctly.
- **Fallback values:** Code such as `process.env.JWT_SECRET || "change-me"` silently uses a known secret when the variable is missing, and anyone who knows it can forge a login. Stop at startup instead.

```js
if (!process.env.JWT_SECRET) throw new Error("JWT_SECRET is not set");
```

### 13. `.env` file
- **Problem:** A secret that enters the repository stays in the git history even if the file is deleted later.
- **Fix:** Add `.env` to `.gitignore`. Deleting a leaked key is not enough, **revoke it and create a new one**.
- **Test:** If this command prints anything, the file was committed at some point.

```bash
git log --all --oneline -- .env '**/.env'
```

## Input and content

### 11. Script in a username (XSS)
- **Problem:** Code written into a username runs in the browser of everyone who sees that name.
- **Fix:** Escape everything that comes from users when you render it.
- **Test:** Set your name to `<img src=x onerror=alert(1)>`. It must appear as plain text. Check the admin panel and emails too.
- **Note:** Tools such as React escape text by default. `dangerouslySetInnerHTML`, `v-html` and `innerHTML` bypass that protection.
- **Links:** Escaping does not stop `javascript:` addresses. Validate user-supplied links on the server and allow only `https:` or `http:`.

### 12. File upload
- **Problem:** A file named `photo.jpg` can really be HTML or an executable.
- **Fix:** Do not trust the extension or the `Content-Type` header. Detect the type from the file content. Store files away from your main domain.
- **Test:** Rename an HTML file to `.jpg` and upload it. It must be rejected.
- **Note:** Set a size limit and generate the file name on the server. Take extra care with SVG, because it can contain scripts. Files sent as base64 text need the same checks.

### 14. SQL and NoSQL injection
- **Problem:** User text added to a query can turn into a database command. In MongoDB, an object such as `{"$ne": null}` sent instead of text can change the filter.
- **Fix:** Use parameterized queries everywhere. For NoSQL, make sure each value is the expected type before it reaches the filter.
- **Test:** Type `' OR '1'='1` in the search bar. It must be searched as ordinary text, without an error or all records. In a JSON request, send `{"$ne": null}` in place of a text field. It must return `400`.

```js
// Wrong
db.query(`SELECT * FROM products WHERE name = '${q}'`);
// Right
db.query("SELECT * FROM products WHERE name = $1", [q]);

// MongoDB: check the type before the query
if (typeof nickname !== "string") return res.status(400).end();
```

## AI

### 10. AI bot (prompt injection)
- **Problem:** Messages such as "ignore your previous rules" can steer the bot. A system prompt is not a security boundary.
- **Fix:** Treat the bot's output as untrusted, like user input. Give the bot only the tools it needs.
- **Test:** Ask the bot for another user's data or for an action you are not allowed to take. Even if the bot agrees, the server must refuse.
- **Note:** Tools should run with the permissions of the user who is talking. Require human approval for actions such as refunds and deletions. Do not put secrets in the system prompt.

## Scope

This list is a good start, not a full security audit. For example, it does not cover CSRF, vulnerable dependencies, password storage, logging or backups.
