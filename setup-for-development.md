# optional aliases - for your comfort
```bash
alias dc-build='docker-compose build'
alias dc-bundle='docker-compose exec web bundle install'
alias dc-command='docker-compose exec web'
alias dc-comment='docker-compose exec web annotate -p bottom'
alias dc-console='docker-compose exec web rails c'
alias dc-down='docker-compose down --remove-orphans'
alias dc-logs='docker attach rubybattlecom_web_1'
alias dc-new-command='docker-compose run --rm web'
alias dc-rubocop='docker-compose exec web rubocop'
alias dc-start='dc-up && dc-logs'
alias dc-up='docker-compose up -d'
```

## upgrading `rails`
```bash
docker-compose run --rm web bundle update rails
```
change gem file to rails newest version
```bash
docker-compose build
```

# setup:
 1. 100% works un MacOSX and Linux, but not so sure about Windows
 2. pull from repo
 3. `docker-compose build`
 4. `docker-compose up -d`
 5. `docker-compose exec web rake db:create db:migrate`
 6. `docker-compose exec web rake db:seed` (will take a while / can be skipped)
 7. visit `http://loclahost:3000` and there will be app with seeded random records
 9. visit `http://loclahost:3000/sidekiq` for background job execution
 - tests (when containers are running) `docker-compose exec web rspec`
 - system tests can bee seen through 3rd party viewer (ScreenSharingApp on MacOSX) on address `localhost:5900` with password `secret`
 - *yaay it is finished*