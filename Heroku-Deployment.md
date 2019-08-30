## Deploy an app to Heroku
1. Make sure master branch on GitHub is fully up to date with most recent work to deploy
2. Go to browser and go to Heroku dashboard
3. go to New on upper right side of page
4. Name app
5. connect Connect to GitHub
6. Look up repo name
7. Hit Connect
8. Enable automatic deployment
9. Scroll down and hit Diploy automatic 
10. Deploy branch
10. Hit view
11. Will see Cannot Get / on page
12. Type in at end of URL, the page name, like /location.

## Add database to app (PostGreSQL), following instructions from Lena Eivy:
1. In 'resources' tab
2. In the 'add on'
3. Search: heroku postgress
5. Click on the free version
6. Go to the 'settings' tab
7. Click on 'reveal config vars'
8. Your postgres url should be there
9. Add your API variables and keys from your .env
10. In your terminal, navigate to the folder holding the .sql file, and type in: heroku pg:psql -f FILE_NAME.sql -a HEROKU_APP_NAME
