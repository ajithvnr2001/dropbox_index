# Dropbox Index for Cloudflare Workers

A lightweight, serverless web interface to browse, preview, and download files from Dropbox, powered by Cloudflare Workers. Similar to Google Drive Index but designed specifically for Dropbox.

## ✨ Features

- 📁 **Browse folders and files** with a clean, responsive interface
- ⬇️ **Download files** with optimized streaming and resume support
- 👁️ **Preview** images, videos, PDFs, audio files, and text documents
- 🔐 **Optional password protection** using HTTP Basic Auth
- 🎨 **Dark/Light theme** support
- 📱 **Fully responsive** - works seamlessly on desktop and mobile
- ⚡ **Fast and efficient** - deployed on Cloudflare's global edge network
- 📦 **Folder navigation** with breadcrumb trails
- 🔄 **Pagination support** for large folders (2000+ files)
- 💾 **Cache optimization** for faster repeat visits

## 📋 Prerequisites

- Dropbox account ([Sign up here](https://www.dropbox.com))
- Cloudflare account with Workers enabled
- Basic knowledge of Cloudflare Workers deployment

## 🚀 Setup Instructions

### 1. Create Dropbox App & Generate Access Token

#### Step 1.1: Create the App
1. Go to [Dropbox App Console](https://www.dropbox.com/developers/apps/create)
2. Click **Create app**
3. Choose **Scoped access**
4. Select access type:
   - **Full Dropbox**: Access all files in your Dropbox
   - **App folder**: Only access files in a specific folder
5. Give your app a **unique name** (e.g., `my-dropbox-index`)
6. Click **Create app**

#### Step 1.2: Set Permissions
1. After creating the app, navigate to the **Permissions** tab
2. Enable the following permissions:
   - ✅ `files.metadata.read` - Read file and folder metadata
   - ✅ `files.content.read` - Download and preview files
   - ✅ `sharing.read` - Access shared folder information
3. Click **Submit** at the bottom of the page
4. **Important**: Reload the page to confirm changes are saved

#### Step 1.3: Generate Access Token
1. Go to the **Settings** tab
2. Scroll to the **OAuth 2** section
3. Under **Access token expiration**, select:
   - **No expiration** (recommended for this use case)
   - Or set a custom expiration period
4. Click **Generate** button under "Generated access token"
5. **Copy the token** immediately (it looks like: `sl.ABC123xyz...`)
6. ⚠️ **Store it securely** - you won't be able to see it again!

> **Note**: For production apps with multiple users, implement OAuth 2.0 with refresh tokens instead of using a static access token.

### 2. Deploy to Cloudflare Workers

#### Step 2.1: Create Worker
1. Log in to [Cloudflare Dashboard](https://dash.cloudflare.com)
2. Navigate to **Workers & Pages** → **Create Application**
3. Click **Create Worker**
4. Give your worker a name (e.g., `dropbox-index`)
5. Click **Deploy**

#### Step 2.2: Add the Code
1. Click **Edit Code** in your worker dashboard
2. **Delete all existing code** in the editor
3. **Copy the complete code** from this repository
4. **Paste** it into the worker editor
5. Click **Save and Deploy**

### 3. Configure Environment Variable

1. In your Worker dashboard, go to **Settings** → **Variables**
2. Under **Environment Variables**, click **Add variable**
3. Add the following:

| Variable Name | Value | Example |
|---------------|-------|---------|
| `DROPBOX_ACCESS_TOKEN` | Your generated Dropbox access token | `sl.ABC123xyz...` |

4. Click **Encrypt** (recommended for security)
5. Click **Save and Deploy**

### 4. Test Your Deployment

1. Visit your worker URL (e.g., `https://dropbox-index.yourname.workers.dev`)
2. You should see your Dropbox files and folders listed
3. Try navigating folders, downloading files, and previewing content

## ⚙️ Configuration Options

Edit the `CONFIG` object at the top of the code to customize:

```javascript
const CONFIG = {
  siteName: "Dropbox Index",      // Your site name
  siteIcon: "📦",                  // Emoji or custom icon
  theme: "dark",                   // "dark" or "light"
  defaultPath: "",                 // Default folder path (empty = root)
  passwordProtected: false,        // Enable password protection
  password: "",                    // Set password if enabled
};
```

## 🔒 Optional: Enable Password Protection

1. In the worker code, locate the `CONFIG` object
2. Change settings:
   ```javascript
   passwordProtected: true,
   password: "your-secure-password",
   ```
3. Save and deploy

Users will be prompted for credentials using HTTP Basic Authentication.

## 📖 Usage Guide

### Browsing Files
- Click on **folder names** to navigate into directories
- Use the **breadcrumb trail** at the top to navigate back
- Files and folders are sorted alphabetically

### Downloading Files
- Click the **Download** button next to any file
- Large files support **resume capability** if interrupted
- Downloads are cached for 1 hour for faster repeat access

### Previewing Files
Supported preview formats:
- **Images**: JPG, PNG, GIF, SVG, WebP
- **Videos**: MP4, WebM
- **Audio**: MP3, WAV, OGG
- **Documents**: PDF, TXT

Click the **Preview** button to view files inline in your browser.

## 🎨 Customization

### Change Theme
Set `theme: "light"` for light mode or `theme: "dark"` for dark mode.

### Custom Domain
1. In Cloudflare dashboard, go to **Workers & Pages** → your worker
2. Click **Triggers** → **Add Custom Domain**
3. Enter your domain (e.g., `files.example.com`)
4. Follow DNS setup instructions

### Modify File Icons
Edit the `getFileIcon()` function to customize icons for different file types.

## 🐛 Troubleshooting

### Issue: "Missing scope" error
**Solution**: 
- Go to Dropbox App Console → Permissions tab
- Ensure all required permissions are checked
- Click **Submit**
- **Regenerate your access token** (old tokens don't get new permissions automatically)
- Update the token in Cloudflare Workers environment variables

### Issue: Files not showing
**Solution**:
- Verify your access token is correct
- Check if you selected "App folder" - files must be in `~/Dropbox/Apps/[your-app-name]/`
- For "Full Dropbox" access, all files should be visible

### Issue: Slow downloads
**Solution**:
- Downloads stream through Cloudflare Workers (some overhead expected)
- For better performance, enable Cloudflare caching
- Consider using Cloudflare's Argo Smart Routing (paid feature)

### Issue: Access token expired
**Solution**:
- Generate a new access token from Dropbox App Console
- Update the `DROPBOX_ACCESS_TOKEN` environment variable
- Redeploy the worker

### Issue: Large folders taking long to load
**Solution**:
- The script supports pagination and fetches up to 2000 files
- Very large folders may take time to load initially
- Consider organizing files into smaller subdirectories

## 💡 Best Practices

### Security
- **Never share your access token** publicly
- Use Cloudflare's **Secrets** feature to encrypt environment variables
- Enable password protection for sensitive content
- Regularly rotate access tokens

### Performance
- Enable **caching** in Cloudflare settings for faster repeat visits
- Use **custom domains** with CDN for better global performance
- Keep folder structures organized for faster navigation

### Organization
- Create logical folder hierarchies
- Use descriptive file and folder names
- Clean up unused files regularly

## 🔄 Updating the Worker

To update your deployment:
1. Edit the code in Cloudflare Workers editor
2. Make your changes
3. Click **Save and Deploy**
4. Changes take effect immediately

## 📊 Features Comparison

| Feature | Dropbox Index | Google Drive Index |
|---------|---------------|-------------------|
| Browse Files | ✅ | ✅ |
| Download | ✅ | ✅ |
| Preview | ✅ | ✅ |
| Password Protection | ✅ | ✅ |
| Search | ❌ | ✅ |
| Multiple Accounts | ❌ | ✅ |

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

MIT License - free to use for personal or commercial projects.

## 🙏 Acknowledgments

- Built for [Dropbox](https://www.dropbox.com)
- Powered by [Cloudflare Workers](https://workers.cloudflare.com)
- Inspired by [Google Drive Index](https://github.com/menukaonline/goindex-extended) projects

## 📞 Support

If you encounter issues:
1. Check the [Troubleshooting](#-troubleshooting) section
2. Review [Dropbox API Documentation](https://www.dropbox.com/developers/documentation)
3. Check [Cloudflare Workers Docs](https://developers.cloudflare.com/workers/)
4. Open an issue on GitHub

---
