# Setup
1. Login to heroku.com with an account that is a member of ak-auto-detail
2. From the dashboard, navigate to teams -> ak-auto-detail -> auto-detail-project
3. Install heroku-cli using official documentation: https://devcenter.heroku.com/articles/heroku-cli
4. Login by running `heroku login`
# Deployment
1. Ensure your local git `main` branch is correct, this is what will be deployed
2. Add a remote to your local repository `heroku git:remote -a auto-detail-project`
3. Deploy using `git push heroku main`
refer to https://devcenter.heroku.com/articles/git for more detail
![](https://github.com/Con-Rez/autoDetailProject/blob/main/docs/images/HerokuExample1.png)

# Management
### Enable or disable the website
Heroku dashboard -> auto-detail-project -> Resources -> Edit dyno formation
![](https://github.com/Con-Rez/autoDetailProject/blob/main/docs/images/HerokuExample2.png)

### Environment Variables (.env)
Secrets from the .env file can be entered as Config Vars under Settings
![](https://github.com/Con-Rez/autoDetailProject/blob/main/docs/images/HerokuExample3.png)
