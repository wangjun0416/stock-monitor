# Stock Monitor

A pure HTML + JavaScript stock monitoring application that can be deployed to GitHub Pages.

## Features

- Real-time stock price data from Yahoo Finance API
- Interactive stock price charts
- Multiple stock support (Nintendo, GREAT TOYS, Tokyo Electric Power)
- Auto-refresh every 60 seconds
- Responsive design for mobile and desktop
- No backend required - runs entirely in the browser

## Demo

Visit the live demo: [https://yourusername.github.io/stock-monitor](https://yourusername.github.io/stock-monitor)

## Deployment

### Option 1: Deploy to GitHub Pages (Recommended)

1. **Fork or create a new repository**
   ```bash
   # Create a new repository on GitHub, then:
   git init
   git add .
   git commit -m "Initial commit"
   git remote add origin https://github.com/yourusername/stock-monitor.git
   git push -u origin main
   ```

2. **Enable GitHub Pages**
   - Go to your repository on GitHub
   - Navigate to Settings > Pages
   - Under "Source", select "GitHub Actions"

3. **Deploy**
   - The included GitHub Actions workflow (`.github/workflows/deploy.yml`) will automatically deploy your site when you push to the main branch
   - Or manually trigger the workflow from Actions tab

4. **Access your site**
   - Your site will be available at `https://yourusername.github.io/stock-monitor`

### Option 2: Manual Deployment

Simply copy the `public` folder contents to any static web hosting service:
- GitHub Pages
- Netlify
- Vercel
- AWS S3
- Any web server

## Files Structure

```
public/
├── index.html      # Main HTML page
├── app.js          # JavaScript logic
└── styles.css      # Custom styles
```

## Local Development

Since this is a pure HTML/JS application, you can run it locally without any server:

```bash
# Simply open the file in your browser
open public/index.html

# Or use a simple HTTP server for better compatibility
npx serve public
# or
python -m http.server 8080 -d public
```

## API

This application uses the Yahoo Finance API directly from the browser:
- Fetches real-time stock data
- Displays price, change, volume, high/low
- Shows intraday price charts

## Browser Support

- Chrome/Edge (recommended)
- Firefox
- Safari
- Mobile browsers

## Note on CORS

Yahoo Finance API may have CORS restrictions. The application will work in most modern browsers, but if you encounter issues:
1. Try using a browser extension to disable CORS (for development only)
2. Use a CORS proxy service (add proxy URLs in `app.js`)
3. Deploy to a server with proper CORS headers

## License

MIT
