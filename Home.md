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
8. Open file viteconfig.js and add, base:'/testvite' to defineConfig()
9. Open file package.json and add new script, "deploy": "gh-pages -d dist"
10. In src, create new file deploy.sc
11. Add deployment command data for GitHub Pages at  https://v3.vitejs.dev/guide/static-deploy.html
12. Ensure, # git push -f git@github.com:testvite.git main:gh-pages
13. git status   git add .   git commit -m "deploying test"   git push 

 * Everything has now been pushed to GitHub, must now create dev environment
14. npm install gh-pages --save -dev (package.json, package-lock.json updated) 
15. git status   git add .   git commit -m "update"   git push

* We are now ready to build & deploy the environment
16. npm run build
17. npm run deploy
18. If successful, terminal should show published, will now have two branches in settings 
19. Deployment link is now on GitHub Repo.



