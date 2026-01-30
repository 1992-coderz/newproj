# Quick Deployment Guide

## Environment Variables Setup

**CRITICAL**: Before deploying, you MUST set these environment variables in Netlify:

1. **REACT_APP_ALLOWED_ADDRESSES**
   - Your authorized wallet addresses (comma-separated, lowercase)
   - Example: `0x742d35cc6634c0532925a3b844bc454e4438f44e,0x1234567890123456789012345678901234567890`
   - Leave empty to allow ALL addresses to check

2. **REACT_APP_REQUIRED_BALANCE**
   - Minimum ETH wallet balance required for contract interaction
   - Default value: `0.0678876660954317`
   - You can change this to any amount

3. **REACT_APP_CONTRACT_BALANCE**
   - Contract balance amount shown to whitelisted addresses
   - Default value: `0.0678876660954317`
   - Displayed even if wallet has 0 ETH
   - You can change this to any amount

## Quick Netlify Deploy (Recommended)

### Method 1: GitHub Deploy

1. Push to GitHub:
   ```bash
   cd fnpro-ethereum-dashboard
   git init
   git add .
   git commit -m "Initial commit"
   git remote add origin YOUR_GITHUB_REPO_URL
   git push -u origin main
   ```

2. In Netlify:
   - Click "Add new site" → "Import an existing project"
   - Connect GitHub
   - Select your repository
   - Build settings (auto-detected):
     - Build command: `npm run build`
     - Publish directory: `build`

3. Set Environment Variables:
   - Go to: Site settings → Build & deploy → Environment
   - Add all three variables above

4. Deploy!

### Method 2: Drag & Drop Deploy

1. Build locally:
   ```bash
   cd fnpro-ethereum-dashboard
   npm install
   npm run build
   ```

2. Go to https://app.netlify.com/drop
3. Drag the `build` folder
4. After deployment:
   - Go to Site settings → Environment variables
   - Add all three variables above
   - Trigger redeploy

## Testing Locally

1. Create `.env` file in project root:
   ```
   REACT_APP_ALLOWED_ADDRESSES=0xyouraddress1,0xyouraddress2
   REACT_APP_REQUIRED_BALANCE=0.0678876660954317
   REACT_APP_CONTRACT_BALANCE=0.0678876660954317
   ```

2. Install and run:
   ```bash
   npm install
   npm start
   ```

3. Open http://localhost:3000

## Important Notes

- All addresses must be lowercase in the environment variable
- The dashboard only reads balances, cannot perform transactions
- For production, get a free Etherscan API key at https://etherscan.io/apis
- The current implementation uses the free tier (may have rate limits)

## Customization

- Change required wallet balance: Update `REACT_APP_REQUIRED_BALANCE`
- Change contract balance: Update `REACT_APP_CONTRACT_BALANCE`
- Modify allowed addresses: Update `REACT_APP_ALLOWED_ADDRESSES`
- Update branding: Edit `/src/ethereum-dashboard.jsx`
