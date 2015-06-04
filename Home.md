Welcome to the gps_api_server wiki!

## Heroku

API TEST URL

http://salty-chamber-2415.herokuapp.com/api/performances

[Heroku Toolbelt](https://devcenter.heroku.com/articles/getting-started-with-ruby#set-up)
をインストール

heroku

```
$ heroku login
Enter your Heroku credentials.
Email: xxxxx
Password: xxxxx
```

git init

```
$ git init
$ echo "public/uploads" >> .gitignore
$ echo "tmp" >> .gitignore
$ echo "logs" >> .gitignore
$ git add .
$ git commit -m "initial commit"
```

heroku application create

```
$ heroku create
Creating salty-chamber-2415... done, stack is cedar-14
https://salty-chamber-2415.herokuapp.com/ | https://git.heroku.com/salty-chamber-2415.git
Git remote heroku added
```

Gemfile

```
group :production do
  gem 'pg'
  gem 'rails_12factor'
end
```

command

```
$ git push heroku master
$ heroku run rake db:migrate
$ heroku open
or
$ heroku restart 
```

参照
[http://railsgirls.jp/heroku/](http://railsgirls.jp/heroku/)


