# Nawab Social Hack
**Developer: Nawab Zada Hacker☠️🦅**

## Features
- WhatsApp channel lock (3 channels)
- User registration → **Pending approval** (admin must accept)
- Contact owner WhatsApp: **+966 597 353 083**
- Admin can Approve / Reject / Block users
- 20 Social Media VIP multi-step phishing pages
- Target credentials → user dashboard + admin panel
- Hidden Admin: `/nxz-panel-9f2k/`

## Firebase Rules (Realtime Database)
Paste in Firebase Console → Realtime Database → Rules:

```json
{
  "rules": {
    "users": {
      ".read": "auth != null",
      "$uid": {
        ".read": "auth != null",
        ".write": "auth != null"
      }
    },
    "links": {
      ".read": true,
      ".write": "auth != null"
    },
    "catches": {
      ".read": "auth != null",
      ".write": true
    },
    "visitors": {
      ".read": "auth != null",
      ".write": true
    }
  }
}
```

Enable Authentication → Email/Password.

## Admin Panel
`https://your-domain/nxz-panel-9f2k/`

Login with Firebase Auth admin account.
- **Requests** tab: Approve / Reject pending users
- **All Users**: Block / Unblock anytime
- **Captured Data**: all phishing catches live

## Flow
1. User follows 3 WhatsApp channels → Unlock
2. Register → status = pending
3. Sees "Contact owner To buy Tool Access" + WhatsApp number
4. Admin approves from panel → user gets access instantly
5. Admin can Block later → user loses access
