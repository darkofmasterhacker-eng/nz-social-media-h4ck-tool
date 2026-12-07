# Nawab Social Hack
Developer: Nawab Zada Hacker☠️🦅

## IMPORTANT — Database Type
This tool uses **Realtime Database ONLY**.
It does NOT use Firestore.

- Firestore rules do NOT matter for this tool.
- Only **Realtime Database** rules matter.

## Realtime Database Rules (must Publish)
Firebase Console → Build → Realtime Database → Rules:

```json
{
  "rules": {
    ".read": true,
    ".write": true
  }
}
```

Click **Publish**.

Also confirm:
- Realtime Database is **created** (not only Firestore)
- Database URL matches: `https://nz-rat-default-rtdb.firebaseio.com`

## If captures still empty
1. Open target login page
2. Press F12 → Console
3. Submit form
4. Look for:
   - `Firebase RTDB ready`
   - `Saving catch...`
   - `Catch saved OK: -Nxxxx`
5. Then open Firebase Console → Realtime Database → **Data** tab
   - You should see `catches` node

If Console shows error in red — copy that error.

## Admin Panel
/nxz-panel-9f2k/

## WhatsApp Owner
+966 597 353 083
