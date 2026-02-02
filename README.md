# Payment Link Management Tool

A web-based management interface for creating and managing Datacap payment links. This single-page HTML application provides a complete solution for merchants to create, manage, and track payment links.

## Features

- **Create Payment Links**: Generate payment links with customizable amounts, descriptions, and branding
- **Manage Existing Links**: View, edit, cancel, and mark payment links as paid
- **Search & Filter**: Search by invoice number, email, or phone number with advanced date filtering
- **Templates**: Save and reuse payment link configurations
- **Multiple Payment Types**: Support for Credit/Debit, ACH, and Gift card payments
- **Communication Methods**: Send payment links via Email or SMS
- **Customizable Branding**: Full color scheme customization for light and dark modes
- **Recurring Payments**: Configure recurring payment options
- **Real-time Calculations**: Automatic calculation of totals including tax, fees, and surcharges

## Getting Started

### Prerequisites

- A modern web browser (Chrome, Firefox, Safari, Edge)
- Datacap PayLink API credentials (Merchant ID and API Key)
- For SMS functionality: Twilio API credentials

### Installation

Due to browser CORS (Cross-Origin Resource Sharing) restrictions, this tool cannot make API calls when opened directly from the filesystem. Choose one of the following options:

#### Option 1: Host Online (Recommended)

Deploy to any static hosting service:
- **GitHub Pages** - Free hosting directly from your repository
- **Netlify** - Free tier with automatic deployments
- **Vercel** - Free tier with automatic deployments
- **AWS S3 + CloudFront** - Scalable cloud hosting

#### Option 2: Use a Local Web Server

**Using Python:**
```bash
# Python 3
cd paylink-management-tool
python -m http.server 8080

# Then open http://localhost:8080/paymentlink-management-tool.html
```

**Using Node.js:**
```bash
# Install http-server globally
npm install -g http-server

# Run the server
cd paylink-management-tool
http-server -p 8080

# Then open http://localhost:8080/paymentlink-management-tool.html
```

**Using VS Code:**
- Install the "Live Server" extension
- Right-click `paymentlink-management-tool.html` and select "Open with Live Server"

#### Option 3: Launch Chrome with CORS Disabled (Development Only)

> ⚠️ **Warning**: This disables important security features. Only use for development/testing, and close this browser instance when done.

**Windows:**
```cmd
# Close all Chrome instances first, then run:
"C:\Program Files\Google\Chrome\Application\chrome.exe" --disable-web-security --disable-gpu --user-data-dir="%TEMP%\chrome_dev"
```

**macOS:**
```bash
# Close all Chrome instances first, then run:
open -na "Google Chrome" --args --disable-web-security --disable-gpu --user-data-dir="/tmp/chrome_dev"
```

**Linux:**
```bash
# Close all Chrome instances first, then run:
google-chrome --disable-web-security --disable-gpu --user-data-dir="/tmp/chrome_dev"
```

Then open the HTML file directly in this browser instance.

### Configuration

1. Open the tool using one of the methods above
2. Navigate to the **Settings** tab
3. Enter your credentials:
   - **Merchant ID**: Your Datacap merchant identifier
   - **API Key**: Your PayLink API key
4. Select your environment (Certification or Production)
5. Click **Test Connection** to verify your credentials
6. Optionally check "Save credentials to browser storage" to persist settings

#### API Environments

| Environment | URL |
|-------------|-----|
| Certification | `https://paylink-cert.dcap.com/api/v1/` |
| Production | `https://paylink.dcap.com/api/v1/` |

#### Authentication

The tool uses Basic Authentication with:
- **Username**: Your Merchant ID
- **Password**: Your API Key

#### Twilio Integration (Optional)

For SMS communication, configure the following in the Settings tab:
- Twilio Account SID
- Twilio API Key
- Twilio API Secret
- Twilio From Phone Number

## Usage

### Creating a Payment Link

1. Go to the **Create Link** tab
2. Fill in the required fields:
   - **Amount**: Total payment amount
   - **Invoice Number**: Unique identifier for the transaction
   - **Merchant Name**: Your business name (displayed on payment page)
3. Configure at least one **Payment Type** with a valid Merchant ID
4. Optionally add:
   - Line items with descriptions
   - Communication methods (Email/SMS)
   - Custom branding colors
   - Tip configuration
   - Recurring payment settings
5. Click **Create Payment Link**

### Managing Payment Links

1. Go to the **Manage Links** tab
2. Use the search bar to find links by:
   - Invoice number
   - Email address
   - Phone number
3. Use Advanced Filters for:
   - Status filtering (Open, Paid, Cancelled)
   - Date range filtering
4. Available actions for each link:
   - Copy URL to clipboard
   - Open payment page
   - Edit (Open links only)
   - Mark as Paid
   - Cancel

### Using Templates

1. Configure a payment link with your desired settings
2. Click **Save as Template**
3. Access saved templates in the **Templates** tab
4. Load templates to quickly create similar payment links
5. Export/Import templates for backup or sharing

## File Structure

```
paylink-management-tool/
├── paymentlink-management-tool.html    # Main application file
├── README.md                       # This documentation
├── LICENSE                         # MIT License
└── .gitignore                      # Git ignore file
```

## Security Considerations

- **Credentials**: API credentials are stored in browser localStorage only if you explicitly enable "Save credentials to browser storage"
- **HTTPS**: Always use HTTPS in production environments
- **API Keys**: Never commit API keys to version control
- **Twilio Secrets**: Twilio credentials are sent with payment requests for SMS functionality - ensure your API endpoint is secure

## Browser Support

- Chrome 80+
- Firefox 75+
- Safari 13+
- Edge 80+

## Dependencies

This tool uses the following CDN-hosted libraries:
- [Bootstrap 5.3.0](https://getbootstrap.com/) - UI framework
- [Bootstrap Icons 1.10.0](https://icons.getbootstrap.com/) - Icon library

No build process or npm installation required.

## API Documentation

For detailed PayLink API documentation, contact Datacap Systems or visit the [DSI Developer Portal](https://dsidevportal.com/).

## Support

For technical support:
- Contact Datacap Systems support team
- Visit [https://dsidevportal.com/](https://dsidevportal.com/)

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## Changelog

### Version 1.0.0
- Initial release
- Create, edit, and manage payment links
- Template system
- Search by invoice, email, or phone number
- Advanced filtering options
- Full branding customization
