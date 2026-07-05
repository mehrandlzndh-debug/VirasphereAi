# Social Media Integrations - Complete Guide

## 🔑 API Key Management

### Secure Storage Architecture

```
User Interface
      ↓
   API Layer
      ↓
 Encryption Service (AES-256)
      ↓
 Database (Encrypted at rest)
      ↓
 When needed: Decrypt → Use → Forget
```

### Implementation

```javascript
// encrypt.js - Encryption utility
const crypto = require('crypto');

const ENCRYPTION_KEY = process.env.ENCRYPTION_KEY; // 32 bytes
const ALGORITHM = 'aes-256-cbc';

function encryptApiKey(apiKey) {
    const iv = crypto.randomBytes(16);
    const cipher = crypto.createCipheriv(ALGORITHM, ENCRYPTION_KEY, iv);
    let encrypted = cipher.update(apiKey);
    encrypted = Buffer.concat([encrypted, cipher.final()]);
    return iv.toString('hex') + ':' + encrypted.toString('hex');
}

function decryptApiKey(encryptedKey) {
    const parts = encryptedKey.split(':');
    const iv = Buffer.from(parts[0], 'hex');
    const encrypted = Buffer.from(parts[1], 'hex');
    const decipher = crypto.createDecipheriv(ALGORITHM, ENCRYPTION_KEY, iv);
    let decrypted = decipher.update(encrypted);
    decrypted = Buffer.concat([decrypted, decipher.final()]);
    return decrypted.toString();
}

module.exports = { encryptApiKey, decryptApiKey };
```

---

## 📱 Platform-Specific Integration

### 1. Instagram Integration

**Get API Keys:**
1. Go to: https://developers.facebook.com/
2. Create app → "Business" type
3. Add "Instagram Graph API" product
4. Get Access Token from https://developers.facebook.com/tools/explorer/
5. Connect Instagram Business Account

**Endpoints:**

```javascript
// api/instagram.js
const axios = require('axios');

const INSTAGRAM_API_BASE = 'https://graph.instagram.com/v18.0';

async function postToInstagram(accountId, caption, imageUrl, accessToken) {
    try {
        // Create media container
        const mediaResponse = await axios.post(
            `${INSTAGRAM_API_BASE}/${accountId}/media`,
            {
                image_url: imageUrl,
                caption: caption,
                access_token: accessToken
            }
        );

        const mediaId = mediaResponse.data.id;

        // Publish media
        const publishResponse = await axios.post(
            `${INSTAGRAM_API_BASE}/${accountId}/media_publish`,
            {
                creation_id: mediaId,
                access_token: accessToken
            }
        );

        return { success: true, postId: publishResponse.data.id };
    } catch (error) {
        console.error('Instagram posting error:', error);
        return { success: false, error: error.message };
    }
}

module.exports = { postToInstagram };
```

### 2. Twitter/X Integration

**Get API Keys:**
1. Go to: https://developer.twitter.com/
2. Create Project → Create App
3. Generate API keys: API Key, API Secret
4. Get Bearer Token from Developer Portal
5. Enable OAuth 2.0

**Endpoints:**

```javascript
// api/twitter.js
const axios = require('axios');

const TWITTER_API_BASE = 'https://api.twitter.com/2';

async function postToTwitter(text, bearerToken) {
    try {
        const response = await axios.post(
            `${TWITTER_API_BASE}/tweets`,
            { text: text },
            {
                headers: {
                    'Authorization': `Bearer ${bearerToken}`,
                    'Content-Type': 'application/json'
                }
            }
        );
        return { success: true, postId: response.data.data.id };
    } catch (error) {
        console.error('Twitter posting error:', error);
        return { success: false, error: error.message };
    }
}

module.exports = { postToTwitter };
```

### 3. Facebook Integration

**Get API Keys:**
1. Go to: https://developers.facebook.com/
2. Create app → "Business" type
3. Add "Facebook Graph API" product
4. Get Page Access Token
5. Connect Facebook Page

**Endpoints:**

```javascript
// api/facebook.js
const axios = require('axios');

const FACEBOOK_API_BASE = 'https://graph.facebook.com/v18.0';

async function postToFacebook(pageId, message, imageUrl, accessToken) {
    try {
        let payload = {
            message: message,
            access_token: accessToken
        };

        if (imageUrl) {
            payload.image_url = imageUrl;
        }

        const response = await axios.post(
            `${FACEBOOK_API_BASE}/${pageId}/feed`,
            payload
        );

        return { success: true, postId: response.data.id };
    } catch (error) {
        console.error('Facebook posting error:', error);
        return { success: false, error: error.message };
    }
}

module.exports = { postToFacebook };
```

### 4. YouTube Integration

**Get API Keys:**
1. Go to: https://console.cloud.google.com/
2. Create Project
3. Enable "YouTube Data API v3"
4. Create OAuth 2.0 credentials (Desktop)
5. Download credentials JSON

**Endpoints:**

```javascript
// api/youtube.js
const { google } = require('googleapis');

const youtube = google.youtube('v3');

async function uploadToYouTube(auth, videoFile, title, description) {
    try {
        const response = await youtube.videos.insert(
            {
                auth: auth,
                part: 'snippet,status',
                requestBody: {
                    snippet: {
                        title: title,
                        description: description
                    },
                    status: {
                        privacyStatus: 'public'
                    }
                },
                media: {
                    body: videoFile // fs.createReadStream()
                }
            }
        );

        return { success: true, videoId: response.data.id };
    } catch (error) {
        console.error('YouTube upload error:', error);
        return { success: false, error: error.message };
    }
}

module.exports = { uploadToYouTube };
```

### 5. TikTok Integration

**Get API Keys:**
1. Go to: https://developers.tiktok.com/
2. Create Developer Account
3. Create App → Fill in details
4. Get Client Key, Client Secret
5. Request API access

**Important:** TikTok has strict rate limiting and approval requirements.

```javascript
// api/tiktok.js
const axios = require('axios');

const TIKTOK_API_BASE = 'https://open.tiktok.com/api';

async function postToTikTok(videoFile, caption, clientKey, clientSecret) {
    try {
        // First, upload video
        const uploadResponse = await axios.post(
            `${TIKTOK_API_BASE}/v1/post/publish/video/init/`,
            {
                client_key: clientKey,
                video_size: videoFile.size
            }
        );

        const uploadUrl = uploadResponse.data.data.upload_url;

        // Upload video file
        await axios.put(uploadUrl, videoFile);

        // Publish post
        const publishResponse = await axios.post(
            `${TIKTOK_API_BASE}/v1/post/publish/`,
            {
                client_key: clientKey,
                video_id: uploadResponse.data.data.video_id,
                caption: caption,
                privacy_level: 'PUBLIC_TO_EVERYONE'
            }
        );

        return { success: true, postId: publishResponse.data.data.item_id };
    } catch (error) {
        console.error('TikTok posting error:', error);
        return { success: false, error: error.message };
    }
}

module.exports = { postToTikTok };
```

### 6. Telegram Bot Integration

**Get API Keys:**
1. Message @BotFather on Telegram
2. Send `/newbot`
3. Choose bot name and username
4. Get Bot Token

**Implementation:**

```javascript
// services/telegramBot.js
const TelegramBot = require('node-telegram-bot-api');

const bot = new TelegramBot(process.env.TELEGRAM_BOT_TOKEN, { polling: true });

bot.onText(/\/start/, (msg) => {
    const chatId = msg.chat.id;
    bot.sendMessage(chatId, 'Welcome to Virasphere Bot! Use /help for commands.');
});

bot.onText(/\/help/, (msg) => {
    const chatId = msg.chat.id;
    const helpText = `
Available commands:
/start - Start the bot
/schedule - Schedule a post
/status - Check post status
/analytics - View analytics
/help - Show this help message
    `;
    bot.sendMessage(chatId, helpText);
});

bot.onText(/\/schedule/, (msg) => {
    // Handle scheduling
    const chatId = msg.chat.id;
    bot.sendMessage(chatId, 'Enter post content:');
});

module.exports = { bot };
```

### 7. LinkedIn Integration

**Get API Keys:**
1. Go to: https://www.linkedin.com/developers/apps
2. Create app
3. Request access to "Sign In with LinkedIn"
4. Get Client ID and Client Secret

```javascript
// api/linkedin.js
const axios = require('axios');

const LINKEDIN_API_BASE = 'https://api.linkedin.com/v2';

async function postToLinkedIn(accessToken, content, urn) {
    try {
        const response = await axios.post(
            `${LINKEDIN_API_BASE}/ugcPosts`,
            {
                author: urn,
                lifecycleState: 'PUBLISHED',
                specificContent: {
                    'com.linkedin.ugc.ShareContent': {
                        shareCommentary: {
                            text: content
                        },
                        shareMediaCategory: 'NONE'
                    }
                },
                visibility: {
                    'com.linkedin.ugc.MemberNetworkVisibility': 'PUBLIC'
                }
            },
            {
                headers: {
                    'Authorization': `Bearer ${accessToken}`,
                    'Content-Type': 'application/json'
                }
            }
        );

        return { success: true, postId: response.data.id };
    } catch (error) {
        console.error('LinkedIn posting error:', error);
        return { success: false, error: error.message };
    }
}

module.exports = { postToLinkedIn };
```

---

## 🎛️ Dashboard Setup for API Keys

### Frontend Component

```jsx
// components/ApiKeyManager.jsx
import React, { useState } from 'react';
import { Eye, EyeOff, Copy, Trash2, Plus } from 'lucide-react';

const ApiKeyManager = () => {
    const [keys, setKeys] = useState([]);
    const [showInput, setShowInput] = useState(false);
    const [platform, setPlatform] = useState('');
    const [apiKey, setApiKey] = useState('');
    const [showKey, setShowKey] = useState({});

    const platforms = [
        { id: 'instagram', label: 'Instagram', docs: 'https://developers.facebook.com/docs/instagram-api' },
        { id: 'twitter', label: 'Twitter/X', docs: 'https://developer.twitter.com/' },
        { id: 'facebook', label: 'Facebook', docs: 'https://developers.facebook.com/' },
        { id: 'youtube', label: 'YouTube', docs: 'https://developers.google.com/youtube/v3' },
        { id: 'tiktok', label: 'TikTok', docs: 'https://developers.tiktok.com/' },
        { id: 'telegram', label: 'Telegram', docs: 'https://core.telegram.org/bots/api' },
        { id: 'linkedin', label: 'LinkedIn', docs: 'https://www.linkedin.com/developers/' }
    ];

    const handleAddKey = async () => {
        try {
            const response = await fetch('/api/accounts/connect', {
                method: 'POST',
                headers: { 'Content-Type': 'application/json' },
                body: JSON.stringify({ platform, apiKey })
            });
            const data = await response.json();
            if (data.success) {
                setKeys([...keys, { id: data.id, platform, apiKey: '••••••••' }]);
                setApiKey('');
                setPlatform('');
                setShowInput(false);
            }
        } catch (error) {
            console.error('Error adding API key:', error);
        }
    };

    const handleDelete = async (id) => {
        try {
            await fetch(`/api/accounts/${id}`, { method: 'DELETE' });
            setKeys(keys.filter(k => k.id !== id));
        } catch (error) {
            console.error('Error deleting key:', error);
        }
    };

    return (
        <div className="p-6 bg-white rounded-lg">
            <h2 className="text-2xl font-bold mb-6">API Key Management</h2>

            {/* Add Key Form */}
            {showInput && (
                <div className="mb-6 p-4 border rounded-lg">
                    <select
                        value={platform}
                        onChange={(e) => setPlatform(e.target.value)}
                        className="w-full mb-4 p-2 border rounded"
                    >
                        <option value="">Select Platform...</option>
                        {platforms.map(p => (
                            <option key={p.id} value={p.id}>{p.label}</option>
                        ))}
                    </select>

                    {platform && (
                        <p className="mb-2 text-sm text-gray-600">
                            Get your API key from:{' '}
                            <a href={platforms.find(p => p.id === platform)?.docs} 
                               target="_blank" 
                               rel="noopener noreferrer"
                               className="text-blue-600 hover:underline">
                                {platforms.find(p => p.id === platform)?.label} Docs
                            </a>
                        </p>
                    )}

                    <textarea
                        value={apiKey}
                        onChange={(e) => setApiKey(e.target.value)}
                        placeholder="Paste your API key here..."
                        className="w-full mb-4 p-2 border rounded font-mono text-sm"
                        rows="4"
                    />
                    <div className="flex gap-2">
                        <button
                            onClick={handleAddKey}
                            className="px-4 py-2 bg-blue-600 text-white rounded hover:bg-blue-700"
                        >
                            Save Key
                        </button>
                        <button
                            onClick={() => setShowInput(false)}
                            className="px-4 py-2 bg-gray-300 text-gray-800 rounded hover:bg-gray-400"
                        >
                            Cancel
                        </button>
                    </div>
                </div>
            )}

            {/* Saved Keys List */}
            <div className="space-y-4">
                {keys.map(key => (
                    <div key={key.id} className="flex items-center justify-between p-4 border rounded-lg">
                        <div>
                            <p className="font-semibold">{key.platform.toUpperCase()}</p>
                            <p className="text-sm text-gray-600 font-mono">
                                {showKey[key.id] ? key.apiKey : key.apiKey}
                            </p>
                        </div>
                        <div className="flex gap-2">
                            <button
                                onClick={() => setShowKey({...showKey, [key.id]: !showKey[key.id]})}
                                className="p-2 hover:bg-gray-100 rounded"
                            >
                                {showKey[key.id] ? <EyeOff size={20} /> : <Eye size={20} />}
                            </button>
                            <button
                                onClick={() => navigator.clipboard.writeText(key.apiKey)}
                                className="p-2 hover:bg-gray-100 rounded"
                            >
                                <Copy size={20} />
                            </button>
                            <button
                                onClick={() => handleDelete(key.id)}
                                className="p-2 hover:bg-red-100 text-red-600 rounded"
                            >
                                <Trash2 size={20} />
                            </button>
                        </div>
                    </div>
                ))}
            </div>

            {/* Add Key Button */}
            <button
                onClick={() => setShowInput(true)}
                className="mt-6 flex items-center gap-2 px-4 py-2 bg-green-600 text-white rounded hover:bg-green-700"
            >
                <Plus size={20} /> Add API Key
            </button>
        </div>
    );
};

export default ApiKeyManager;
```

---

## ✅ Integration Checklist

- [ ] Each platform API key securely stored
- [ ] Encryption implemented for sensitive data
- [ ] Rate limiting configured per platform
- [ ] Error handling and retry logic
- [ ] Logging for all API calls
- [ ] Unit tests for each integration
- [ ] Documentation for setup
- [ ] Dashboard UI for key management
- [ ] Webhook handlers for callbacks
- [ ] Performance monitoring

---

**Ready to integrate? Start with one platform and test thoroughly! 🚀**
