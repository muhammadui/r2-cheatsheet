# Cloudflare R2 Environment Variables Reference

A definitive guide for mapping Cloudflare R2 credentials to standard S3-compatible environment variables in Next.js, Node.js, and serverless applications.

---

## 🗺️ The Definitive Mapping Table

When you generate an **API Token** in the Cloudflare Dashboard under **R2 > Manage R2 API Tokens**, you are given a set of credentials. Here is how they translate to your `.env` file:

| Cloudflare Dashboard Field | Standard `.env` Key Name | Purpose & Format |
| :--- | :--- | :--- |
| **Account ID** | `R2_ACCOUNT_ID` | Found on your Cloudflare dashboard overview. A 32-character hex string (e.g., `8a7b6c5d4e3f2a1b0c9d8e7f6a5b4c3d`). |
| **Access Key ID** | `R2_ACCESS_KEY_ID` | Generated with the token. Used by S3 clients as the username equivalent. |
| **Secret Access Key** | `R2_SECRET_ACCESS_KEY` | Generated with the token. Used by S3 clients as the password equivalent. **(Only shown once!)** |
| **S3 API endpoint** | `R2_ENDPOINT` | The URL structure that allows S3 clients to talk to R2. Structure: `https://<ACCOUNT_ID>.r2.cloudflarestorage.com` |
| **Your API Token** | *❌ NOT USED FOR S3 CLIENTS* | Can be safely ignored if you are using standard S3 upload packages (like `@aws-sdk/client-s3`). |

---

## 📋 Copy & Paste `.env` Template

Add this exact structure to your `.env` or `.env.local` file:

```env
# ==============================================================================
# CLOUDFLARE R2 CONFIGURATION
# ==============================================================================
R2_ACCOUNT_ID="your_32_character_account_id_here"
R2_ACCESS_KEY_ID="your_access_key_id_here"
R2_SECRET_ACCESS_KEY="your_secret_access_key_here"

# Note: Remember to replace the placeholder with your actual Account ID in the URL below
R2_ENDPOINT="https://your_32_character_account_id_here.r2.cloudflarestorage.com"

# The name of the specific bucket you created inside your R2 dashboard
R2_BUCKET="your-bucket-name"
