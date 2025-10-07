================================================================================
                    SUBTITLEEDIT WEBSITE - README
================================================================================

Welcome to the SubtitleEdit Website project!

This is a professional, modern, responsive multi-page website built with HTML, 
CSS, and JavaScript. The website features a clean design inspired by the 
original SubtitleEdit website but with enhanced modern styling and improved 
user experience.

================================================================================
                           FILE STRUCTURE
================================================================================

Your website includes the following files:

  index.html       - Home page with hero section and features
  about.html       - About page with mission and vision
  contact.html     - Contact page with Google Form integration
  download.html    - Download page with download button
  style.css        - All styling and responsive design
  script.js        - Interactive features and mobile navigation
  README.txt       - This file (setup and customization guide)

================================================================================
                      HOW TO RUN THE WEBSITE
================================================================================

OPTION 1: Open Directly in Browser
-----------------------------------
1. Navigate to the folder containing these files
2. Double-click on "index.html" to open it in your default browser
3. Use the navigation menu to explore other pages

OPTION 2: Use a Local Web Server (Recommended for Development)
---------------------------------------------------------------
Using Python (if installed):
  - Open terminal/command prompt in the project folder
  - Run: python -m http.server 8000
  - Open browser and go to: http://localhost:8000

Using Node.js (if installed):
  - Install live-server globally: npm install -g live-server
  - Run: live-server
  - Browser will automatically open

Using VS Code:
  - Install "Live Server" extension
  - Right-click on index.html
  - Select "Open with Live Server"

================================================================================
                           CUSTOMIZATION GUIDE
================================================================================

1. CHANGING COLORS
------------------
All colors are defined in style.css at the top using CSS variables:

  --color-primary: #196CF2      (Primary blue - buttons, links, accents)
  --color-secondary: #F2F5FD    (Light background - sections, cards)
  --color-white: #FFFFFF        (White - main background)
  --color-dark: #26272C         (Dark text and footer background)

To change colors:
  - Open style.css
  - Find the :root section at the top
  - Replace the hex color codes with your preferred colors
  - Save the file and refresh your browser

2. CHANGING LINKS
-----------------
Google Form Link:
  - Open contact.html
  - Find the line with: href="https://docs.google.com/forms/..."
  - Replace the URL with your Google Form URL
  - Save the file

GitHub Link:
  - Open any HTML file (appears in navigation on all pages)
  - Find: href="https://github.com/isabellagreen968/SubtitleEdit"
  - Replace with your GitHub repository URL
  - Update in all 4 HTML files for consistency

Download Link:
  - Open download.html
  - Find: href="https://subtitleedit.net/download/"
  - Replace with your download page URL
  - Save the file

Official Website Link:
  - Open index.html
  - Find: href="https://subtitleedit.net/"
  - Replace with your official website URL
  - Update in footer sections of all pages if needed

3. CHANGING TEXT CONTENT
-------------------------
Home Page (index.html):
  - Edit the hero section: Change "Professional Subtitle Editing Made Simple"
  - Modify feature descriptions in the features section
  - Update statistics in the about preview section

About Page (about.html):
  - Change mission and vision statements
  - Update core values
  - Modify team description

Contact Page (contact.html):
  - Update contact introduction text
  - Modify FAQ items
  - Change support information

Download Page (download.html):
  - Update system requirements
  - Modify installation instructions
  - Change FAQ content

4. CHANGING FONTS
-----------------
Current fonts: Inter (body text) and Poppins (headings)

To change fonts:
  - Visit: https://fonts.google.com
  - Select your preferred fonts
  - Copy the <link> tag from Google Fonts
  - Replace the font link in the <head> section of each HTML file
  - Update the CSS variables in style.css:
      --font-primary: 'YourFont', sans-serif;
      --font-heading: 'YourHeadingFont', sans-serif;

5. CHANGING FOCUS KEYWORDS & LINKS
-----------------------------------
The home page includes internal links with focus keywords:

Keyword 1: "subtitleedit"
  - Current link: https://subtitleedit.net/
  - Located in: index.html, about preview section

Keyword 2: "subtitle edit whisper models download"
  - Current link: https://subtitleedit.net/subtitle-edit-whisper/
  - Located in: index.html, features section

Keyword 3: "how to sync subtitles in subtitle edit"
  - Current link: https://subtitleedit.net/synchronizing-subtitles-with-subtitle-edit/
  - Located in: index.html, features section

To change these:
  - Open index.html
  - Search for the keyword text
  - Update the href attribute with your desired URL
  - Modify the text if needed (but keep it natural in context)

6. ADDING OR REMOVING SECTIONS
-------------------------------
Each section in the HTML files is wrapped in <section> tags.

To remove a section:
  - Find the <section> tag with the content you want to remove
  - Delete everything from <section> to </section>
  - Save and refresh

To add a section:
  - Copy an existing section structure
  - Paste it where you want the new section
  - Modify the content
  - Add corresponding CSS if needed for custom styling

7. MODIFYING NAVIGATION MENU
-----------------------------
The navigation appears in all HTML files.

To add a menu item:
  - Open each HTML file
  - Find the <ul class="nav-menu"> section
  - Add a new <li> with <a> tag:
    <li><a href="yourpage.html" class="nav-link">Your Page</a></li>
  - Update in all 4 HTML files for consistency

To remove a menu item:
  - Find and delete the corresponding <li> element
  - Update in all 4 HTML files

8. FOOTER CUSTOMIZATION
------------------------
To update footer information:
  - Find <footer class="footer"> in any HTML file
  - Modify copyright year
  - Change "Designed & Developed by Factory Droid" to your name/brand
  - Add or remove footer links as needed
  - Update in all HTML files for consistency

================================================================================
                        RESPONSIVE DESIGN
================================================================================

The website is fully responsive and works on:
  - Desktop (1200px and above)
  - Tablet (768px - 1199px)
  - Mobile (below 768px)

Mobile navigation automatically converts to a hamburger menu on small screens.

To test responsiveness:
  - Open the website in your browser
  - Press F12 to open Developer Tools
  - Click the device toolbar icon (or press Ctrl+Shift+M)
  - Select different device sizes to preview

================================================================================
                        BROWSER COMPATIBILITY
================================================================================

The website is compatible with:
  ✓ Google Chrome (latest)
  ✓ Mozilla Firefox (latest)
  ✓ Microsoft Edge (latest)
  ✓ Safari (latest)
  ✓ Opera (latest)

Note: Internet Explorer is not supported due to modern CSS features.

================================================================================
                           SEO FEATURES
================================================================================

The website includes SEO-friendly elements:
  - Semantic HTML5 tags (header, nav, section, footer)
  - Meta descriptions on each page
  - Proper heading hierarchy (H1, H2, H3)
  - Alt attributes for images (when images are added)
  - Internal linking structure
  - Focus keywords naturally integrated in content

To improve SEO further:
  - Add unique meta descriptions to each page
  - Include relevant keywords in content naturally
  - Add Open Graph tags for social media sharing
  - Create a sitemap.xml file
  - Add schema markup for structured data

================================================================================
                        ADDING IMAGES
================================================================================

To add images to your website:

1. Create an "images" folder in the same directory as your HTML files

2. Add your images to this folder

3. In your HTML, use the <img> tag:
   <img src="images/yourimage.jpg" alt="Description of image">

4. For lazy loading (better performance):
   <img class="lazy" data-src="images/yourimage.jpg" alt="Description">

The script.js file already includes lazy loading functionality.

================================================================================
                        SOCIAL MEDIA LINKS
================================================================================

Currently, only GitHub link is included. To add more social links:

1. Find the social-links section in the footer

2. Add new links with appropriate icons:
   <a href="YOUR_URL" target="_blank" aria-label="Platform Name">
     <svg>...icon code...</svg>
   </a>

3. Get icons from:
   - https://heroicons.com/
   - https://fontawesome.com/
   - https://icons.getbootstrap.com/

================================================================================
                        PERFORMANCE TIPS
================================================================================

To optimize website performance:
  
  1. Minimize CSS and JavaScript files for production
  2. Compress images before adding them
  3. Use WebP format for images (better compression)
  4. Enable browser caching if hosting on a server
  5. Use a CDN for hosting static files
  6. Consider using a CSS/JS minifier tool

================================================================================
                        DEPLOYMENT
================================================================================

OPTION 1: GitHub Pages (Free)
------------------------------
1. Create a GitHub repository
2. Upload all files to the repository
3. Go to Settings > Pages
4. Select the branch to deploy (usually main or master)
5. Your site will be live at: https://yourusername.github.io/repo-name

OPTION 2: Netlify (Free)
-------------------------
1. Sign up at netlify.com
2. Drag and drop your project folder
3. Your site will be deployed instantly with a custom URL

OPTION 3: Traditional Web Hosting
----------------------------------
1. Choose a hosting provider (Bluehost, HostGator, etc.)
2. Upload files via FTP client (FileZilla, etc.)
3. Upload to public_html or www folder
4. Access via your domain name

================================================================================
                        TROUBLESHOOTING
================================================================================

Issue: Navigation menu not working on mobile
Solution: Ensure script.js is properly linked before </body> tag

Issue: Styles not applying
Solution: Check that style.css is in the same folder as HTML files

Issue: Links not working
Solution: Verify file names are correct and in the same directory

Issue: Google Fonts not loading
Solution: Check internet connection and Google Fonts link in <head>

Issue: Contact form button not opening
Solution: Verify the Google Form URL is correct and publicly accessible

Issue: Animations not working
Solution: Ensure JavaScript is enabled in your browser

================================================================================
                        SUPPORT & CREDITS
================================================================================

This website was designed and developed by Factory Droid.

Design Inspiration: SubtitleEdit.net
Color Palette: #F2F5FD, #FFFFFF, #196CF2, #26272C
Fonts: Inter and Poppins (Google Fonts)
Icons: Inline SVG icons

For questions or support:
  - Visit: https://subtitleedit.net/
  - GitHub: https://github.com/isabellagreen968/SubtitleEdit

================================================================================
                        THANK YOU!
================================================================================

Thank you for using this website template. We hope it serves your needs well!

If you found this helpful, please consider:
  - Starring the GitHub repository
  - Sharing with others who might benefit
  - Contributing improvements back to the community

Happy customizing! 🚀

================================================================================
                        VERSION HISTORY
================================================================================

Version 1.0 (2024)
  - Initial release
  - 4 responsive pages (Home, About, Contact, Download)
  - Modern CSS styling with animations
  - Mobile-friendly navigation
  - SEO-optimized structure
  - Focus keyword integration

================================================================================
