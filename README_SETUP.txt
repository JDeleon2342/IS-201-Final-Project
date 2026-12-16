FINAL WEB PROJECT - WHAT TO DO (about 10 minutes)

Your Quarto project folder is the one that has _quarto.yml, index.qmd, tutorial.qmd, etc.

1. COPY INTO YOUR PROJECT FOLDER
   - scratch/   (whole folder: games.html, css/games.css, images/gamepad.svg)
   - app/       (whole folder: pixel-snake.html)
   - _quarto.yml   (replace yours; adds the resources lines, the cosmo theme, and the "Resume & About Me" nav label)
   - aboutme.qmd   (replace yours; typos fixed, resume sections kept, RA bullets added)
   Keep Solo_Shot.jpg next to aboutme.qmd (the page uses it).

2. EDIT data_aq.qmd (two small changes, see data_aq_header.txt)
   - Add the title block at the very top.
   - Rename "steam_price output.png" to "steam_price_output.png" and update the image line.

3. RENDER
   quarto render
   Then check that these exist inside docs/:
     docs/scratch/games.html
     docs/scratch/css/games.css
     docs/scratch/images/gamepad.svg
     docs/app/pixel-snake.html

4. PUSH TO GITHUB (docs/ folder is what GitHub Pages serves)
   git add .
   git commit -m "Add scratch page, Pixel Snake app, resume updates"
   git push

5. CHECK THE LIVE SITE (give it a minute after pushing)
   https://jdeleon2342.github.io/scratch/games.html
   - YouTube video plays
   - Tableau dashboard loads and responds to hover/click
   - "Play Pixel Snake" opens the game, and "Back to Press Start" returns
   - Nav links at the top go to Home, Resume & About Me, Prophet Tutorial, Data Blog
   Submit the scratch page URL above.

YOU SHOULD CONFIRM
   - The research assistant bullets in aboutme.qmd are accurate.
   - Everything in the Resume (honors, coursework, graduation date) is current.
