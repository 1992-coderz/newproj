# FNPRO LTD - Ethereum Balance Dashboard

[![GitHub Repository](https://img.shields.io/badge/GitHub-Repository-violet?style=for-the-badge&logo=github)](https://github.com/divinetrader22-design/newproj/tree/main/fnpro-ethereum-dashboard)

A professional Ethereum balance verification dashboard for authorized traders. This application checks wallet balances and enables contract interaction for wallets meeting the required threshold.

## 🔗 Links

- **GitHub Repository**: [https://github.com/divinetrader22-design/newproj/tree/main/fnpro-ethereum-dashboard](https://github.com/divinetrader22-design/newproj/tree/main/fnpro-ethereum-dashboard)
- **Developer**: [@divinetrader22-design](https://github.com/divinetrader22-design)

## Features

- ✅ Ethereum wallet balance checking for authorized addresses
- ✅ Real-time balance verification via Etherscan API
- ✅ Contract balance display for whitelisted wallets
- ✅ Configurable minimum wallet balance requirement
- ✅ Configurable contract balance amount
- ✅ Secure address whitelist system
- ✅ Professional violet, black, and gold themed UI
- ✅ Animated gradient backgrounds
- ✅ Mobile-responsive design
- ✅ Built with React and Tailwind CSS

## Environment Variables

This application requires the following environment variables to be set in your Netlify dashboard:

### Required Variables

1. **REACT_APP_ALLOWED_ADDRESSES**
   - Comma-separated list of authorized Ethereum addresses (lowercase)
   - Example: `0x1234567890123456789012345678901234567890,0xabcdefabcdefabcdefabcdefabcdefabcdefabcd`
   - Leave empty to allow all addresses

2. **REACT_APP_REQUIRED_BALANCE**
   - Minimum ETH wallet balance required for contract interaction
   - Default: `0.0678876660954317`
   - Format: Decimal number (e.g., `0.5` for 0.5 ETH)

3. **REACT_APP_CONTRACT_BALANCE**
   - Contract balance displayed to whitelisted addresses
   - Default: `0.0678876660954317`
   - This balance is shown even if wallet has 0 ETH
   - Format: Decimal number (e.g., `1.5` for 1.5 ETH)

## Deployment to Netlify

### Option 1: Deploy from GitHub

1. **Push your code to GitHub**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/divinetrader22-design/newproj.git
   git push -u origin main
   ```

2. **Connect to Netlify**
   - Go to [Netlify](https://app.netlify.com/)
   - Click "Add new site" > "Import an existing project"
   - Choose GitHub and select your repository
   - Build settings should auto-detect:
     - Build command: `npm run build`
     - Publish directory: `build`

3. **Configure Environment Variables**
   - In Netlify dashboard, go to: Site settings > Build & deploy > Environment
   - Click "Add a variable"
   - Add your environment variables:
     - Key: `REACT_APP_ALLOWED_ADDRESSES`
     - Value: Your comma-separated addresses
     - Key: `REACT_APP_REQUIRED_BALANCE`
     - Value: `0.0678876660954317` (or your preferred amount)
     - Key: `REACT_APP_CONTRACT_BALANCE`
     - Value: `0.0678876660954317` (or your preferred amount)

4. **Deploy**
   - Click "Deploy site"
   - Wait for the build to complete

### Option 2: Deploy via Netlify CLI

1. **Install Netlify CLI**
   ```bash
   npm install -g netlify-cli
   ```

2. **Login to Netlify**
   ```bash
   netlify login
   ```

3. **Initialize and Deploy**
   ```bash
   netlify init
   netlify deploy --prod
   ```

4. **Set Environment Variables via CLI**
   ```bash
   netlify env:set REACT_APP_ALLOWED_ADDRESSES "0xYourAddress1,0xYourAddress2"
   netlify env:set REACT_APP_REQUIRED_BALANCE "0.0678876660954317"
   ```

### Option 3: Deploy via Drag & Drop

1. **Build the project locally**
   ```bash
   npm install
   npm run build
   ```

2. **Deploy to Netlify**
   - Go to [Netlify Drop](https://app.netlify.com/drop)
   - Drag the `build` folder to the upload area
   - After deployment, go to Site settings > Environment variables
   - Add your environment variables as described above
   - Trigger a redeploy for changes to take effect

## Local Development

1. **Install dependencies**
   ```bash
   npm install
   ```

2. **Create a `.env` file** in the root directory:
   ```env
   REACT_APP_ALLOWED_ADDRESSES=0x1234567890123456789012345678901234567890
   REACT_APP_REQUIRED_BALANCE=0.0678876660954317
   REACT_APP_CONTRACT_BALANCE=0.0678876660954317
   ```

3. **Start the development server**
   ```bash
   npm start
   ```

4. **Open your browser** to `http://localhost:3000`

## Customization

### Changing the Required Wallet Balance

Update the `REACT_APP_REQUIRED_BALANCE` environment variable in Netlify:
- Go to Site settings > Build & deploy > Environment
- Edit the variable value
- Trigger a new deploy

### Changing the Contract Balance

Update the `REACT_APP_CONTRACT_BALANCE` environment variable in Netlify:
- This is the balance shown to whitelisted addresses
- Displayed even if wallet has 0 ETH
- Go to Site settings > Build & deploy > Environment
- Edit the variable value
- Trigger a new deploy

### Managing Allowed Addresses

Update the `REACT_APP_ALLOWED_ADDRESSES` environment variable:
- Add or remove addresses (comma-separated, lowercase)
- Format: `0xaddress1,0xaddress2,0xaddress3`
- Leave empty to allow all addresses

### Etherscan API

For production use, consider getting a free API key from [Etherscan](https://etherscan.io/apis):
1. Sign up for an account
2. Generate an API key
3. Update the fetch URL in `ethereum-dashboard.jsx`:
   ```javascript
   const response = await fetch(
     `https://api.etherscan.io/api?module=account&action=balance&address=${address}&tag=latest&apikey=${process.env.REACT_APP_ETHERSCAN_API_KEY}`
   );
   ```
4. Add `REACT_APP_ETHERSCAN_API_KEY` to your Netlify environment variables

## Security Notes

- All wallet addresses in the whitelist should be lowercase
- The dashboard only reads balances, it cannot perform transactions
- Sensitive configuration is handled via environment variables
- No private keys are stored or transmitted

## Tech Stack

- React 18
- Tailwind CSS
- Lucide React (icons)
- Etherscan API
- Netlify (hosting)

## Support

For issues or questions, please contact FNPRO LTD support.

## Contributing

This project is maintained at: [https://github.com/divinetrader22-design/newproj/tree/main/fnpro-ethereum-dashboard](https://github.com/divinetrader22-design/newproj/tree/main/fnpro-ethereum-dashboard)

To contribute:
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

**FNPRO LTD © 2025** - Facilitating opportunities in decentralized markets
