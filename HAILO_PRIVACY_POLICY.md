# Hailo Extension - Privacy Policy

**Last Updated: [Current Date]**
**Effective Date: [Publication Date]**

## 1. Introduction

Hailo ("Extension," "we," "us," or "our") is a Chrome extension that enables users to highlight content on web pages and have contextual conversations with AI (OpenAI or Anthropic Claude) about their selections.

This Privacy Policy explains what data we collect, how we use it, how we protect it, and your rights regarding your information. We are committed to being transparent about data handling and prioritizing user privacy.

**KEY PRINCIPLE:** Hailo is designed as a privacy-first extension. We do not collect, store, or transmit user data to Hailo servers. All data either remains local on your device or flows directly from your browser to your chosen AI provider.

---

## 2. What Data We Collect

### 2.1 Data We Collect and Store Locally

The following data is collected and stored **only** on your device in Chrome's encrypted local storage:

#### API Provider Configuration
- Your choice of AI provider (OpenAI or Anthropic)
- Your API key for the chosen provider
- Your selected AI model name

**How it's stored:** Chrome's encrypted sync storage (chrome.storage.sync)
**Who accesses it:** Only your browser, when making API calls
**How long:** Until you delete it from extension settings

#### UI Preferences
- Highlight mode preference (freeform or rectangular)
- Click behavior preference (new highlight or turn off)
- Window position and size of the chat interface

**How it's stored:** Chrome's encrypted sync storage
**How long:** Until you uninstall the extension

#### Session Data (In-Memory Only)
- Your prompts and questions about highlighted content
- AI responses to your prompts
- Screenshots of highlighted regions you capture

**How it's stored:** In the extension's memory (RAM) during your session only
**How long:** Cleared when you close the chat, close the tab, or disable the extension
**Not stored:** On Hailo servers or any persistent storage

### 2.2 Data We Do NOT Collect

Hailo **does not** collect:
- Your name, email, or any personally identifiable information
- Your browsing history or patterns
- Your full webpage content
- Your location or IP address (beyond what's visible to API providers in normal HTTPS requests)
- Analytics or usage statistics
- Keystroke logs outside of the highlighting interaction
- Any data for profiling or behavior analysis

---

## 3. How We Use Your Data

### 3.1 API Keys
Your API key is used **only** to:
- Authenticate your requests to your chosen AI provider (OpenAI or Anthropic)
- Make direct API calls from your browser to send prompts and images
- Enable communication with the AI service you selected

Your API key is **never**:
- Sent to Hailo servers
- Logged or recorded
- Used for any purpose other than direct authentication
- Shared with third parties (except the AI provider you chose)

### 3.2 Prompts and Screenshots
When you send a prompt and/or screenshot to AI:
- Your message is sent **directly** from your browser to your chosen AI provider
- Hailo does not store, log, or process this data
- The transmission uses encrypted HTTPS
- Your chosen AI provider's privacy policy governs how they handle the data

### 3.3 Highlighting Activity
When highlighting mode is active:
- Your mouse movements and clicks are tracked to create the visual highlight overlay
- This tracking data is used **only** to draw the highlight region
- Tracking is **disabled** when highlighting mode is off
- Clicks, scrolls, and activity outside highlighting mode are **not** tracked

### 3.4 Page Context
When you highlight content, we capture:
- The current page's URL
- The page's title

These are used **only** to:
- Provide context to the AI about what you're asking about
- Help the AI understand the source of your highlighted content

---

## 4. Data Sharing and Third Parties

### 4.1 OpenAI
If you choose OpenAI as your AI provider:
- Your prompts and screenshots are sent directly to OpenAI's API
- This sharing is initiated by **your choice** via your own API key
- OpenAI's privacy policy applies: https://openai.com/privacy/
- Hailo does not control, store, or have visibility into this data beyond transmission

### 4.2 Anthropic (Claude)
If you choose Anthropic as your AI provider:
- Your prompts and screenshots are sent directly to Anthropic's API
- This sharing is initiated by **your choice** via your own API key
- Anthropic's privacy policy applies: https://www.anthropic.com/privacy
- Hailo does not control, store, or have visibility into this data beyond transmission

### 4.3 Other Third Parties
Hailo **does not** share data with:
- Advertising networks
- Analytics services
- Social media platforms
- Data brokers
- Any other third parties

Hailo **has no servers** that collect or store user data.

---

## 5. Data Security

### 5.1 Local Storage Security
- API keys and settings are stored in Chrome's encrypted sync storage
- Chrome handles encryption and security of this storage
- Data is stored on your device and synced to your Google account via Chrome's sync mechanism
- Learn more: https://support.google.com/chrome/answer/3331232

### 5.2 API Communication Security
- All communication with OpenAI and Anthropic uses encrypted HTTPS
- Data in transit is protected from interception
- Hailo does not decrypt or access this data in flight

### 5.3 Local Session Security
- In-session conversation history and images exist only in your browser's memory
- They are automatically cleared when the chat closes, tab closes, or extension is disabled
- They are **never** written to disk by Hailo
- They are **never** sent to any server

### 5.4 What You Should Do
- **Protect your API keys:** Treat your API keys like passwords. Don't share them with others.
- **Verify SSL certificates:** Ensure you're using a secure connection when visiting OpenAI or Anthropic websites to manage your keys.
- **Keep Chrome updated:** Keep your browser updated for the latest security patches.
- **Uninstall if needed:** Uninstall Hailo if you no longer use it to remove all stored data.

---

## 6. Your Rights and Choices

### 6.1 Access
You can access all data stored by Hailo:
- Open the extension options page (right-click extension icon → Options)
- All stored settings, API provider, and model names are visible

### 6.2 Modification
You can modify stored data:
- Change your API provider in the options page
- Change your API key in the options page
- Change your preferred AI model in the options page
- Adjust UI preferences anytime

### 6.3 Deletion
You can delete your data:
- **Delete stored settings:** Change your API key to blank in the options page and save
- **Delete session data:** Close the chat window or disable highlighting mode
- **Full deletion:** Uninstall the extension (all local storage is removed by Chrome)

### 6.4 Data Portability
Your API keys and settings are portable:
- You can export them manually from the options page
- You can use the same API keys with other tools or extensions
- You own your API keys and can revoke them anytime in OpenAI or Anthropic's dashboards

### 6.5 Do Not Track
Hailo does not respond to Do Not Track (DNT) signals because we do not track users. Your browser's DNT setting has no impact on Hailo's operation.

---

## 7. Children's Privacy

Hailo is not intended for children under 13. We do not knowingly collect information from children under 13. If you believe we have collected information from a child under 13, please contact us immediately.

---

## 8. Data Retention

### 8.1 Local Storage
- **API keys:** Retained until you delete them in settings or uninstall the extension
- **UI preferences:** Retained until you change them or uninstall the extension
- **Session data:** Automatically deleted when chat closes or extension is disabled

### 8.2 AI Provider Retention
- Data sent to OpenAI or Anthropic is governed by their privacy policies
- Hailo does not retain this data
- Refer to OpenAI and Anthropic's privacy policies for their retention practices

---

## 9. International Data Transfers

If you use Hailo from outside the United States:
- Your API keys and settings are stored locally on your device (no international transfer)
- When you send data to OpenAI (US) or Anthropic (US), you are initiating that transfer
- Those transfers are governed by the respective provider's privacy policies and data transfer mechanisms

---

## 10. Changes to This Privacy Policy

We may update this Privacy Policy from time to time. Changes will be effective when we publish the updated policy. Your continued use of Hailo after changes constitute your acceptance of the updated policy.

**Notable changes:** We will note significant updates in the changelog or extension description when possible.

---

## 11. Contact Us

If you have questions, concerns, or requests regarding this Privacy Policy or our privacy practices, please contact us at:

**Email:** [Your Contact Email]
**Extension:** Hailo
**Chrome Web Store:** [Link to extension page]

We will respond to privacy inquiries within 30 days.

---

## 12. Summary of Privacy Practices

| Data Type | Collected? | Stored Where? | How Long? | Shared With? |
|-----------|-----------|---------------|-----------|-------------|
| API Key | Yes | Local Chrome storage (encrypted) | Until deleted | Only OpenAI/Anthropic (your choice) |
| API Provider Choice | Yes | Local Chrome storage (encrypted) | Until changed | No one |
| UI Preferences | Yes | Local Chrome storage (encrypted) | Until changed | No one |
| Prompts/Messages | Yes | Browser memory only | Session only | Only your chosen AI provider |
| Screenshots | Yes | Browser memory only | Session only | Only your chosen AI provider |
| Browsing History | No | — | — | — |
| Full Page Content | No | — | — | — |
| Personal Information | No | — | — | — |
| Analytics | No | — | — | — |

---

## 13. Regulatory Compliance

### GDPR (EU Users)
Hailo complies with GDPR principles:
- Minimal data collection (data minimization)
- Transparency in data handling
- User control over data
- Right to deletion (uninstall the extension)
- No data sales or unnecessary transfers

### CCPA (California Users)
Hailo complies with CCPA rights:
- Right to know: You can access all your stored data via the options page
- Right to delete: You can delete data or uninstall the extension
- Right to opt-out: You can disable the extension anytime
- Right to non-discrimination: Hailo does not discriminate based on privacy choices

---

## 14. FAQ

**Q: Does Hailo see my API key?**
A: Hailo's code can access your API key locally to authenticate requests, but the key is never sent to Hailo servers, logged, or shared beyond being used for direct API authentication.

**Q: Is my conversation private?**
A: Conversations are sent directly from your browser to your chosen AI provider. Hailo does not store, log, or access these conversations. Privacy depends on your chosen provider's policies.

**Q: Can Hailo access my full browsing history?**
A: No. Hailo only knows about the page you're currently viewing when you activate highlighting. It does not track your browsing history or patterns over time.

**Q: Does Hailo use my data for advertising?**
A: No. Hailo does not display ads, collect data for advertising, or share data with advertising networks.

**Q: What happens to my data when I uninstall Hailo?**
A: All data stored by Hailo is automatically deleted from your device when you uninstall the extension. Data already sent to OpenAI or Anthropic remains subject to their policies.

**Q: Can Hailo see my AI provider's response?**
A: Hailo displays the AI provider's response in the chat window, but it does not store, log, or transmit this response anywhere. It exists only in your browser's memory during the session.

**Q: Is Hailo open source?**
A: The privacy practices described here are inherent to Hailo's architecture. Contact us for information about open-sourcing portions of the extension.

---

**This Privacy Policy is provided as-is for the Hailo Chrome Extension.**
**For the most current version, refer to the extension's official documentation.**

---

*Document ID: HAILO-PP-001*
*Version: 1.0*
