# Architecture

## Components

- Microsoft Entra ID
- Microsoft Intune
- Microsoft Defender for Endpoint
- Windows 11
- macOS

## Security Flow

```text
Device
  ↓
Intune
  ↓
Defender Risk
  ↓
Compliance
  ↓
Conditional Access
  ↓
Microsoft 365
```

## Initial Scope

- macOS Intune enrollment
- Defender for Endpoint onboarding
- Device compliance
- Conditional Access