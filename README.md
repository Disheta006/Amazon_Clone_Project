# :shopping_cart: Amazon Clone (HTML & CSS Replication)

## 📝 Live Demo Link:
https://disheta-amazonclone.netlify.app/

## 📷 Screenshorts
<img width="1920" height="1080" alt="Screenshot 2025-12-24 153742" src="https://github.com/user-attachments/assets/183d52ea-29c1-44a0-89e7-0550a888d6c9" />

<img width="1920" height="1080" alt="Screenshot 2025-12-24 154507" src="https://github.com/user-attachments/assets/3b0625c3-9ba3-4362-b67e-ec28913947b1" />

<img width="1920" height="1080" alt="Screenshot 2025-12-24 154526" src="https://github.com/user-attachments/assets/ca3f4732-c200-4402-9a07-aa63765971c6" />

## :memo: Description 

This project is a static front-end replication of the Amazon landing page, built purely with HTML 
and custom CSS. The goal was to meticulously replicate the original site's structure, layout, 
typography, and visual styling (such as the navigation bar, panel, product boxes, and footer) to 
demonstrate strong proficiency in semantic HTML structure and modern CSS techniques, 
including Flexbox. 
The project focuses on visual accuracy and responsive design principles, serving as a solid 
foundation for future development into a fully functional e-commerce application. 

## :computer: Technologies Used 
| Category | Technology | Purpose |
|---|---|---| 
| Markup | HTML5 | Provides the semantic structure and content layout. | 
| Styling | CSS3 (Custom) | Responsible for 100% of the styling, layout, and visual accuracy. |  
| Icons | Font Awesome | Used for the location pin, search, shopping cart, and menu icons. |   
| Version Control | Git |Used for local tracking and collaboration. |

## :sparkles: Features (Highlighting Complexity) 
The project successfully implements a complex, multi-level layout using foundational web 
technologies: 
* **Pixel-Perfect Header:** Meticulous recreation of the Amazon header, including the logo, 
location selector, global search bar (with category dropdown), language selector, 
sign-in/account options, and cart icon. 
* **Navigation Panel:** Implementation of the secondary navigation bar (.panel) with various 
category links (Today's Deals, Registry, Gift Cards, etc.). 
* **Dynamic Product Grid:** Creation of the main content area (.shop-section) featuring 8 
identical product boxes (.box), each correctly positioned and styled using CSS Flexbox. 
* **Full Footer Recreation:** The multi-panel footer is structured using multiple <ul> lists to 
accurately mimic the "Get To Know Us," "Connect With Us," "Sell on Amazon," and "Let 
Us Help You" sections, down to the final copyright bar. 
* **Interactive Styling:** Used CSS :hover effects (specifically on the .border class) on 
navigation elements to provide visual feedback, mirroring the original site's interaction. 

## :hammer_and_wrench: Tech Implementation Highlights (The "How I Built It" Section) 
1. **Flexbox-First Layout:** The entire navbar and shop-section are built using Flexbox 
(display: flex) to ensure precise alignment and distribution of complex element groups 
(like the search bar, which is composed of four sub-elements). 
2. **Reusable Border Styling:** A custom class (.border) was created to apply a transparent 
border to interactive elements, which turns solid white on hover. This ensures visual 
consistency across the header. 
3. **Background Images for Content:** Product thumbnails and the main hero banner are 
implemented using CSS background-image properties within the .box-img and 
.hero-section classes. This technique cleanly separates presentation from content. 
4. **Custom Font and Reset:** A basic CSS reset (margin: 0, font-family: Arial) was applied 
globally to ensure predictable styling that closely matches the source. 

## :crystal_ball: Future Scope 
This is currently a static replication. The next steps for development include: 
* **Full Responsiveness:** Introduce media queries to adapt the layout, especially the 
navigation bar and product grid, for tablet and mobile devices. 
* **JavaScript Interactivity:** Implement features like dynamic hero image carousels, a 
functional search bar filter, and dynamic cart/basket counting using JavaScript. 
* **Back-end Integration:** Convert the static site into a dynamic application using a 
framework like React and connect it to a database (e.g., Firebase) for user authentication 
and product data management. 

## :gear: Setup and Installation 
This project is built using standard HTML and CSS and requires no complex build tools or 
dependencies. 
What You Already Have: 
* **index.html:** The core structure of the landing page. 
* **style.css:** The custom stylesheet defining all presentation and layout. 
* **Local Assets:** You will need to ensure you have the image files referenced in style.css 
and index.html (e.g., amazon_logo.png, hero_image.jpg, box1_image.jpg, etc.) in the 
correct local path. 

## :handshake: Contact/Credit 
This project was developed by: 
* **Name:** Isheta Dhanavada 
* **GitHub:** https://github.com/Disheta006
* **LinkedIn:** Isheta Dhanavada
- *Credit*: This project is a visual replication of the Amazon website for educational and portfolio 
purposes only.
- *Thanks to*: Apna College(guidence purpose)
