# PulseLink - Personal Safety App

![PulseLink Logo](https://raw.githubusercontent.com/DamienLove/pulselink/main/branding/pulselink_logo.png)

## Overview

PulseLink Suite is a personal safety messaging app that listens for discreet trigger phrases and instantly escalates alerts to trusted contacts with location context. The app provides peace of mind through continuous background monitoring while maintaining user privacy and data security. The Suite consists of Pulselink and Pulselink Pro with Beacon as an extension to both applications and Premium as a monthly subscription add on.

**Current Status:** Alpha Release - Fresh rebuild completed November 2, 2025

**Download:** [PulseLink Alpha APK](https://github.com/DamienLove/pulselink/releases/download/Alpha/androidApp-free-debug.apk)

---

## Core Features

### 🎤 Voice-Activated Safety
- on-device speech recognition
- Customizable trigger phrases ("PulseLink phrases") for different alert levels
- Works even when screen is off or app is in background
- On-device processing - no voice data sent to cloud

### 📱 Multi-Channel Alerting
- **SMS messaging** with high-visibility language to emergency contacts
- **Critical notifications** that override Do Not Disturb settings
- **Location sharing** - both last-known and live location updates
- **Optional phone call prompts** for immediate voice contact
- **Quick, single button or voice assist request** to trusted contacts
- **Urgent/lower volume notification** tones for non-emergency messages 
- **Multi-Connection** for emergencies and urgent messages 
- **Email fallback** for when SMS is not active

### 👥 Contact Management
- Separate escalation profiles per tier:
  - **Emergency contacts** - Full alert with location and calls
  - **Check-in contacts** - Lighter notifications for wellness checks
- Link contacts with two-way messaging capability
- Remote actions - contacts can trigger alerts back to you

### 🔕 Silent SOS Mode
- Suppresses local UI feedback while signaling contacts
- Discreet alert activation without drawing attention
- Critical for situations requiring stealth
- Crash detection

### Beacon
- Included with Pulselink and Pulselink Pro
- Default SMS app loaded with featured
- customizable
- caller ID/spam block
- Auto deletes OTP's

### Premium
- monthly subscription added to pro or free
- AI integration and can send alerts
- Caller ID


---

## User Interface

### Main Screens

The app features a modern, intuitive interface built with Jetpack Compose:

![UI Mockup 1](https://raw.githubusercontent.com/DamienLove/pulselink/main/PulseLink-ui-mockup/1.png)
![UI Mockup 2](https://raw.githubusercontent.com/DamienLove/pulselink/main/PulseLink-ui-mockup/2.png)
![UI Mockup 3](https://raw.githubusercontent.com/DamienLove/pulselink/main/PulseLink-ui-mockup/3.png)

#### Home Screen
- Service status indicator
- Quick emergency trigger button
- Recent alerts timeline
- Battery optimization status

#### Contacts Screen
- Add/edit emergency contacts
- Configure alert tiers
- Test alert delivery
- Link contacts for two-way communication

#### Settings Screen
- Customize trigger phrases
- Configure alert channels (SMS, notification, call)
- Location sharing preferences
- Silent mode options
- Biometric security settings

#### Onboarding Flow
- Permission requests (microphone, location, SMS, notifications)
- Battery optimization setup
- Initial contact configuration
- Drag-and-drop messaging setup

---

## Technical Architecture

### Android App (androidApp module)
- **UI:** Jetpack Compose with Material 3 design
- **Architecture:** MVVM with clean architecture principles
- **Background Services:** WorkManager + ForegroundService for reliability
- **Speech Recognition:** On-device Android Speech Recognition API
- **Dependency Injection:** Hilt
- **Local Storage:** Room database for persistence
- **Language:** 100% Kotlin
- **Target:** Android API 35 (Android 15)
- **Minimum:** API 26 (Android 8.0)

### Key Technologies
- Android Foreground Service for continuous operation
- SMS Manager for direct message delivery
- Notification Channels with critical priority
- Location Services (FusedLocationProviderClient)
- Biometric Authentication for settings protection
- WorkManager for scheduled tasks and retry logic

---

## Privacy & Security

### Data Protection
- **Data minimization:** Store only hashed phrases and encrypted contact details
- **On-device processing:** Voice recognition happens locally, no cloud uploads
- **Encrypted storage:** Contact information and settings encrypted at rest
- **No tracking:** No analytics, no user tracking, no data selling
- **Transparent audit log:** View all alert history, clearable by user

### Security Features
- **Biometric or PIN protection** required to alter critical settings
- **Permission-based access:** Granular control over app capabilities
- **No remote disable:** Only user can deactivate safety features
- **Open source:** Code available for security audits
- **Acknowledgement Handshake** with trusted contact devices

### Data Handling
**What we collect:**
- Contact phone numbers (encrypted, local only)
- Custom trigger phrases (hashed, local only)
- Alert history timestamps (local only, user-deletable)
- Location data (only when alert triggered, sent to emergency contacts)

**What we DON'T collect:**
- Voice recordings
- Continuous location tracking
- Personal conversations
- Any data sent to external servers
- Usage analytics
- Advertising identifiers

---

## Development Timeline

### Project History

PulseLink has been in development since **February 2025**, with a major milestone reached in November:

**February - October 2025:**
- Initial concept and prototyping
- Feature research and safety requirements analysis
- Privacy-first architecture design
- Original codebase development

**November 2, 2025:**
- **Fresh rebuild initiated** - complete code restructure
- Modern Android architecture implementation
- Enhanced UI/UX with Compose
- Improved background service reliability

**November 2-6, 2025 (Recent Activity):**
- SMS-based contact linking and remote actions implemented
- Onboarding flow redesign with drag-and-drop messaging
- Call handshake features added
- Contact link actions exposed
- Manual messaging delivery feedback improvements
- Alpha release preparation
- Bug fixing and workflow automation
- ChromeOS compatibility fixes
- API 35 (Android 15) target release

**Current Status (November 6, 2025):**
- Alpha release available for testing
- Core functionality complete and tested
- Automated build and release workflows active
- 89+ commits with continuous improvements
- Active issue tracking (8 open issues)

---

## Installation & Setup

### Download
1. Download the [Alpha APK](https://github.com/DamienLove/pulselink/releases/download/Alpha/androidApp-free-debug.apk)
2. Enable "Install from Unknown Sources" in Android settings
3. Install the APK

### Initial Setup
1. **Grant Permissions:** The app will request:
   - Microphone (for voice detection)
   - Location (for emergency location sharing)
   - SMS (for sending alerts)
   - Notifications (for alert delivery)
   - Phone (for optional call features)

2. **Configure Trigger Phrases:**
   - Set custom phrases that will activate alerts
   - Choose phrases that are uncommon in daily conversation
   - Test phrases to ensure recognition

3. **Add Emergency Contacts:**
   - Add at least one emergency contact
   - Configure alert tiers (Emergency vs Check-in)
   - Test alert delivery

4. **Battery Optimization:**
   - Disable battery optimization for PulseLink
   - Essential for background operation
   - App will guide you through this process

### Developer Setup
For developers who want to build from source:

```bash
# Requirements
# - JDK 17 (Temurin recommended)
# - Android SDK with API 35

# Clone repository
git clone https://github.com/DamienLove/pulselink.git
cd pulselink

# Generate Gradle wrapper (one-time)
gradle wrapper --gradle-version 8.6

# Build debug APK
./gradlew androidApp:assembleDebug

# Install on connected device
./gradlew androidApp:installDebug
```

---

## Functionality Deep Dive

### Alert Flow
1. **Trigger Detection:** User speaks configured phrase
2. **Phrase Verification:** On-device speech recognition confirms match
3. **Alert Preparation:** Gather location, prepare messages
4. **Multi-Channel Dispatch:**
   - Send SMS to emergency contacts
   - Fire critical notification (overrides DND)
   - Share location (if permission granted)
   - Prompt for follow-up call (optional)
5. **Confirmation:** User receives local feedback
6. **Logging:** Event recorded in local audit log

### Background Operation
- Foreground service keeps app alive
- Low battery usage through optimized wake locks
- Automatic restart after device reboot
- Handles interruptions gracefully

### Contact Linking
- Two-way SMS-based communication protocol
- Contacts can send specific commands
- Remote alert triggering capability
- Status updates and check-ins

---

## Known Issues & Limitations

### Current Limitations
- **Android only** - iOS version planned but not yet implemented
- **Alpha stage** - May contain bugs, use with caution
- **Speech recognition accuracy** - Depends on device and environment
- **Battery impact** - Continuous microphone monitoring uses power
- **Network dependency** - SMS requires cellular connection

### Troubleshooting
- **Service not staying active:** Disable battery optimization
- **Phrases not detected:** Test in quiet environment, adjust sensitivity
- **SMS not sending:** Verify SMS permission and cellular connection
- **Location not sharing:** Enable location permission, ensure GPS active

---

## Privacy Policy

### Information Collection and Use
PulseLink is designed with privacy as a core principle:

**Local-Only Storage:**
- All user data stored locally on device
- No cloud sync, no external servers
- No data ever leaves device except during alerts

**Alert Data Transmission:**
- During an alert, only the following is sent to your emergency contacts:
  - Pre-configured alert message
  - Your current location (if permission granted)
  - Timestamp of alert
- This data is sent via SMS directly to contacts, not through our servers

**Voice Data:**
- Voice is processed on-device only for trigger phrase detection
- No voice recordings are stored
- No voice data sent to cloud or external services
- Speech recognition uses Android's built-in APIs

**Contact Information:**
- Emergency contact phone numbers stored locally in encrypted database
- Never uploaded or shared with PulseLink developers
- You control all contact data

**No Third-Party Tracking:**
- No analytics services
- No advertising SDKs
- No crash reporting to external servers
- No user behavior tracking

**Permissions Used:**
- **Microphone:** Continuous listening for trigger phrases only
- **Location:** Accessed only when alert triggered
- **SMS:** Send alerts to emergency contacts only
- **Notifications:** Display alerts and app status
- **Phone:** Optional feature for emergency calls
- **Biometric:** Secure sensitive settings

**Data Retention:**
- Alert history stored locally until you delete it
- No automatic cloud backup
- Uninstalling app deletes all data permanently

**Your Rights:**
- View all stored data at any time
- Delete alert history whenever desired
- Remove contacts at any time
- Revoke permissions through Android settings
- Complete control over your data

**Changes to Privacy Policy:**
- Any changes will be reflected in this wiki
- App updates will notify of privacy changes
- Continued use implies acceptance of updates

### Legal
PulseLink is provided "as-is" without warranties. Use at your own risk. This app supplements but does not replace professional emergency services (911/999/etc). Always contact official emergency services in life-threatening situations.

---

## Contributing

PulseLink is an open-source project. Contributions welcome!

### How to Contribute
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request
5. Participate in code review

### Areas for Contribution
- iOS app development
- UI/UX improvements
- Additional language translations
- Testing and bug reports
- Documentation improvements
- Accessibility features

---

## Links & Resources

- **Repository:** [github.com/DamienLove/pulselink](https://github.com/DamienLove/pulselink)
- **Download Alpha:** [Latest Release](https://github.com/DamienLove/pulselink/releases/tag/Alpha)
- **Issues:** [Bug Reports & Feature Requests](https://github.com/DamienLove/pulselink/issues)
- **Discussions:** [Community Forum](https://github.com/DamienLove/pulselink/discussions)
- **CI/CD:** [GitHub Actions](https://github.com/DamienLove/pulselink/actions)

---

## License

This project is open source. See the repository for license details.

---

## Support

For support, please:
1. Check the [Issues](https://github.com/DamienLove/pulselink/issues) page
2. Review existing discussions
3. Review the FAQ located on the homescreen near settings
4. Open a new issue with details

**Emergency Disclaimer:** PulseLink is a supplementary safety tool. In true emergencies, always contact official emergency services immediately (911, 999, etc.).

---

*Last Updated: November 6, 2025*
*Version: Alpha*
*Repository: github.com/DamienLove/pulselink*