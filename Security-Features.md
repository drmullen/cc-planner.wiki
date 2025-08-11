Encryption Implementation

Algorithm: AES-256-GCM
Key Derivation: PBKDF2, 100,000 iterations
Salt: Static (for simplicity)
IV: Random 12 bytes per encryption

Auto-Lock

Tracks user activity (mouse, keyboard, touch)
Locks after 5 minutes inactivity
Requires password to unlock
Lock screen prevents all access

Browser Compatibility

Chrome 90+
Firefox 88+
Safari 14+
Edge 90+
Requires HTTPS for PWA features

Performance

Initial load: ~200KB
Offline capable after first visit
No external dependencies
Icons generated on-demand