# UploadContent Studio — GitHub Pages & TikTok Production Audit Guide

Public site URL: **https://rich0087.github.io/creator-upload-studio/**  
Repository URL: **https://github.com/Rich0087/creator-upload-studio**

## 1. Create the GitHub Repo & Push These Files
1. Go to https://github.com/new and create a **Public** repository named **`creator-upload-studio`** (do not add a README, `.gitignore`, or license).
2. Run these commands in PowerShell:

```powershell
cd "C:\Users\rgold\Documents\Kid Videos\tiktok_audit_site"
git init
git branch -M main
git add .
git commit -m "Add UploadContent Studio landing, terms, and privacy pages"
git remote add origin https://github.com/Rich0087/creator-upload-studio.git
git push -u origin main
```

## 2. Turn On GitHub Pages
1. Open `https://github.com/Rich0087/creator-upload-studio/settings/pages`.
2. Under **Build and deployment → Source**, choose **Deploy from a branch**.
3. Select branch **`main`** and folder **`/ (root)`**, then click **Save**.
4. Wait ~1–2 minutes until GitHub shows your live URL:
   - `https://rich0087.github.io/creator-upload-studio/`

## 3. Verify the URL Prefix in TikTok Developer Portal
1. In your TikTok app (Production mode), click **Verify URL properties**.
2. Select **URL Prefix** (NOT Domain).
3. Enter: `https://rich0087.github.io/creator-upload-studio/`
4. Download the `tiktok...txt` signature file TikTok gives you and save it directly inside:
   `C:\Users\rgold\Documents\Kid Videos\tiktok_audit_site\`
5. Push the verification file:

```powershell
cd "C:\Users\rgold\Documents\Kid Videos\tiktok_audit_site"
git add tiktok*.txt
git commit -m "Add TikTok URL prefix verification file"
git push
```

6. Confirm the `.txt` file loads publicly in your browser (`https://rich0087.github.io/creator-upload-studio/<filename>.txt`).
7. Go back to TikTok Developer Portal and click **Verify**. (`.nojekyll` ensures GitHub Pages serves the `.txt` file untouched.)

## 4. Paste These Exact 3 URLs Into TikTok Developer Portal
- **Web/Desktop URL:** `https://rich0087.github.io/creator-upload-studio/`
- **Terms of Service URL:** `https://rich0087.github.io/creator-upload-studio/terms.html`
- **Privacy Policy URL:** `https://rich0087.github.io/creator-upload-studio/privacy.html`

> Keep `http://127.0.0.1:8080/callback/` ONLY inside **Login Kit → Desktop → Redirect URI**.

## 5. Copy-Paste App Review Explanation Text
> UploadContent Studio is a local desktop publishing tool that helps creators review, configure, and publish their original videos to TikTok using Login Kit (PKCE S256) and the Content Posting API. After authenticating with TikTok (`user.info.basic`, `video.upload`, `video.publish`), the app calls `/v2/post/publish/creator_info/query/` to display the creator's nickname, avatar, max allowed video duration, available privacy options, and disabled interaction states. Before uploading or posting any video, the creator previews the selected MP4 file, edits the caption, manually picks a privacy level (no default is pre-selected), manually enables any interaction toggles (Comment, Duet, Stitch — all unchecked by default), configures commercial content disclosure (Your Brand / Branded Content) if applicable, and explicitly agrees to TikTok's Music Usage Confirmation (and Branded Content Policy when applicable). OAuth tokens remain strictly local on the creator's device and are never shared with third parties.

## 6. 60-Second End-to-End Demo Video Script
Launch the local UI first:

```powershell
& "C:\Users\rgold\Documents\video-tools\.venv\Scripts\python.exe" "C:\Users\rgold\Documents\Kid Videos\scripts\upload\tiktok_publisher_ui.py"
```

Record your screen showing:
1. **(0:00–0:10)** Open `http://127.0.0.1:8787`, select a channel, click **Connect / Re-authorize TikTok**, and complete the Login Kit consent screen.
2. **(0:10–0:20)** Show the creator's avatar, nickname, and max video duration loaded live from `/creator_info/query/`.
3. **(0:20–0:32)** Select a local MP4 video, press play briefly on the live `<video>` preview, and edit the caption text (showing the character counter).
4. **(0:32–0:45)** Click the **Privacy Level** dropdown (clearly showing `-- Select privacy level --` was blank/unselected by default), select a privacy option, toggle Comment/Duet/Stitch (all started unchecked), and briefly toggle Commercial Content Disclosure on/off to show the required label notices.
5. **(0:45–0:55)** Point out the Music Usage Confirmation text right above **Post to TikTok** and click **Post to TikTok**.
6. **(0:55–1:00)** Show the live upload progress and final status returned from `/v2/post/publish/status/fetch/`, plus the notice that the video may take a few minutes to appear on the creator's profile.
