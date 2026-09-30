# Error Message Template

Use this template to write clear, actionable error messages that help users recover.

## Structure

```
[What failed] [Why it might have failed, if known] [What to do next]
```

## Pick the Error Type First

The type decides the wording pattern, when the message appears, and where it sits.

| Type | Pattern | Timing | Location |
|---|---|---|---|
| **Validation** (inline) | `[Field] [specific requirement]` | Real-time or on field exit | Below or beside the field |
| **System** (modal/banner) | `[Action failed]. [Likely cause]. [Recovery step].` | Immediately after failure | Modal dialog or prominent banner |
| **Blocking** (full-screen) | `[What's blocked]. [Why]. [Specific action needed].` | On app launch or feature access | Full screen or large modal |
| **Permission** | `[User benefit]. [Permission needed].` | When the feature is first used | In context of the feature |

**Validation examples**: "Email must include @" / "Password must be at least 8 characters" / "Choose a date in the future"

**System examples**: "Payment failed. Your card was declined. Try a different payment method." / "Couldn't save changes. Connection lost. Reconnect and try again." / "Upload failed. File is too large. Choose a file under 10MB."

**Blocking examples**: "Update required. This version is no longer supported. Update now to continue." / "Subscription expired. Your account is paused. Renew subscription to restore access." / "Verification needed. Confirm your email to access features. Check your inbox."

**Permission examples**: "Get notified when orders ship. Enable notifications." / "Find nearby stores. Allow location access." / "Back up your photos. Grant storage permission."

## Template

### Inline Error (Form Validation)
**Format**: Brief, immediate correction guidance

```
[Field requirement or constraint]
```

**Examples:**
- Email must include @
- Password needs 8+ characters
- Card number is incomplete
- Choose a future date

---

### Detour Error (Recoverable Problem)
**Format**: Problem + Solution

```
**Title**: [Action that failed]
**Body**: [Brief explanation]. [Recovery instruction].
**Button**: [Specific recovery action]
```

**Example:**
```
**Title**: Can't save changes
**Body**: Check your internet connection and try again.
**Button**: Retry
```

---

### Blocking Error (System Issue)
**Format**: Clear explanation + Timeline + Reassurance

```
**Title**: [What's unavailable]
**Body**: [Why it's unavailable]. [When it will be available]. [Reassurance about user data].
**Button**: [Status check or alternative action]
```

**Example:**
```
**Title**: Service temporarily unavailable  
**Body**: We're updating our systems and will be back in about 15 minutes. Your data is safe.
**Button**: Check status
```

---

## Error Message Checklist

Before finalizing an error message, verify:

- [ ] **Avoids blame** — No "invalid," "illegal," "wrong," "error"
- [ ] **Empathetic tone** — Acknowledge user frustration
- [ ] **Specific problem** — Not generic "something went wrong"
- [ ] **Clear recovery** — Tell user exactly what to do
- [ ] **Front-loaded** — Most important info first
- [ ] **Active voice** — "We couldn't save" not "changes could not be saved"
- [ ] **Human language** — Not system codes or technical jargon

## Voice Variations by Context

### High-Stakes Error (Payment, Security, Data Loss)
**Tone**: Serious, clear, reassuring

```
We couldn't process your payment. Your card wasn't charged. Check your card details and try again.
```

### Low-Stakes Error (Optional Feature, Nice-to-Have)
**Tone**: Light, helpful, not dramatic

```
Couldn't load preview. Refresh to try again.
```

### First-Time User Error
**Tone**: Educational, patient

```
Profile photo must be under 5MB. Try a smaller file or compress your image.
```

## Common Mistakes to Avoid

❌ **Vague**: "An error occurred"
✅ **Specific**: "We couldn't save your changes"

❌ **Blaming**: "Invalid email address"
✅ **Guiding**: "Email must include @"

❌ **Technical**: "ERR_CONNECTION_TIMEOUT"
✅ **Human**: "Connection timed out. Check your internet and try again."

❌ **No solution**: "Upload failed"
✅ **Actionable**: "Upload failed. Check your file size and try again."

❌ **Passive**: "Your request could not be processed"
✅ **Active**: "We couldn't process your request"

## Quick Fill Template

Use this for rapid error message drafting:

**What failed:**
**Why (if known):**
**What user should do:**

**Draft:**
[What failed]. [Why, if known]. [Next action].

**Example filled:**
- What failed: Couldn't send invite
- Why: Email bounced
- What to do: Check spelling

Draft: "Couldn't send invite. Check the email address and try again."
