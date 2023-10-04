Create a Web Application using Vite + React and deploy on Github Pages.
Procedure:
1. Create GitHub repo "testvite"
2. (In CMD/Bash/Powershell), git clone git@github.com: k00278910.testvite.git (Quickstep link)
3. cd testvite
4. npm create vite@latest .

* You have now created the app, you must now install the dependencies
5. npm i
6. code .
7. npm run dev (check to see if application is working, http://localhost:5173/)

* Prepare for deployment on github pages
8. Open file viteconfig.js and add base:'/testvite' to defineConfig()
9. 

