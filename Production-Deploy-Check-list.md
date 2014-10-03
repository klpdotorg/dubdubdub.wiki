Things to be done before we can deploy:

- [ ] Make a release tag and merge develop into master (Sanjay)  
- [ ] Prepare Database. (Sajjad)
    * Clone current DB.
    * Create SYS views.
    * Run SYS migrate script.
    * Run migration
- [ ] Remove testing data from db (mostly Users, test Volunteer Activities, etc) (Sanjay)
- [ ] Setup user for app, check-out code on server
- [ ] Create local_settings.py on server with settings for prod
- [ ] Create apache vhost for new app, using klp.org.in domain
- [ ] Move current klp.org.in vhost to listen to old.klp.org.in
- [ ] Restart Apache and pray.