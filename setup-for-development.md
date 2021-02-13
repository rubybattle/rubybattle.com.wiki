 1. 100% works un MacOSX and Linux, but not so sure about Windows
 2. pull from repo
 3. `chmod +x docker-entrypoint.sh`
 4. `docker-compose build`
 5. `docker-compose up -d`
 6. `docker-compose exec web rake db:create db:migrate`
 7. `docker-compose exec web rake db:seed` (will take a while / can be skipped)
 8. visit `http://loclahost:3000/sidekiq` for background job execution
 - system tests can bee seen through 3rd party viewer (ScreenSharingApp on MacOSX) on address `localhost:5900` with password `secret`
 - *yaay it is finished*