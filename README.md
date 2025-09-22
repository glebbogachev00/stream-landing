# Stream Landing Page

A minimalist landing page for **[stream]** - a mindful note-taking app designed to help you think with clarity instead of drowning in digital clutter.

## Features

- **Clean, responsive design** that works on all devices
- **Smooth scroll animations** with snap-to-section navigation
- **Dark/light theme support** with seamless transitions
- **Minimalist typography** using Geist Mono font
- **Interactive elements** with hover effects and smooth transitions

## Design Philosophy

The landing page reflects [stream]'s core philosophy: simplicity over complexity. Every element is intentionally designed to communicate the app's value proposition without overwhelming the user.

## Tech Stack

- **HTML5** - Semantic markup
- **CSS3** - Custom styling with CSS variables for theming
- **Vanilla JavaScript** - Lightweight interactions
- **Google Fonts** - Geist Mono typography

## Responsive Design

The landing page is fully responsive and optimized for:
- Desktop computers
- Tablets
- Mobile phones

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/glebbogachev00/stream-landing.git
   ```

2. Navigate to the project directory:
   ```bash
   cd stream-landing
   ```

3. Open `public/index.html` in your browser or serve it using a local server:
   ```bash
   # Using Python
   cd public && python -m http.server 8000
   
   # Using Node.js
   npx serve public
   ```

## Deploy to Vercel

1. **Quick Deploy**: Click the button below to deploy directly to Vercel:
   [![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/glebbogachev00/stream-landing)

2. **Manual Deployment**:
   - Install Vercel CLI: `npm i -g vercel`
   - Run `vercel` in the project directory
   - Follow the prompts to deploy

3. **GitHub Integration**:
   - Connect your GitHub repository to Vercel
   - Automatic deployments on every push to main branch
   - Preview deployments for pull requests

## Project Structure

```
stream-landing/
├── public/             # Static files for deployment
│   ├── index.html      # Main HTML file
│   ├── style.css       # CSS styles and theme variables
│   ├── script.js       # JavaScript functionality
│   └── images/         # Image assets
│       ├── logo.png
│       ├── notes-graveyard.png
│       ├── stream-ui.png
│       ├── active.png
│       ├── saved.png
│       ├── add-ons.png
│       ├── ai.png
│       └── git.png
├── vercel.json         # Vercel deployment configuration
├── .vercelignore       # Files to ignore during deployment
└── README.md           # This file
```

## Key Sections

- **Hero** - App logo and memorable quote
- **Problem** - Identifying the note-taking problem
- **Solution** - How [stream] solves it differently
- **Features** - Active notes, saved notes, add-ons, and AI features
- **GitHub & Support** - Open-source links and donation option
- **Contact** - Social media connection

## About [stream]

[stream] is an open-source note-taking app that helps you think mindfully instead of hoarding digital clutter. Features include:

- **Active notes** that expire after a set time
- **Saved notes** for long-term storage
- **Optional add-ons** like folders and formatting
- **AI assistance** for themes, settings, and more

## Contributing

This landing page was built (messily) with AI assistance. Suggestions and improvements are welcome!

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/improvement`)
3. Commit your changes (`git commit -am 'Add some improvement'`)
4. Push to the branch (`git push origin feature/improvement`)
5. Open a Pull Request

## License

This project is open source. Feel free to use, modify, and distribute as needed.

## Links

- **[stream] App**: [https://stream-notes.vercel.app/](https://stream-notes.vercel.app/)
- **Main [stream] Repository**: [https://github.com/glebbogachev00/stream-notes](https://github.com/glebbogachev00/stream-notes)
- **Support Development**: [Ko-fi](https://ko-fi.com/banhmii)
- **Twitter**: [@Peaceful_HN](https://x.com/Peaceful_HN)

---

*Built with care for mindful note-taking*