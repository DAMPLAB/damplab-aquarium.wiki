# Deployment Instructions for DAMP Lab (Temporaray)

**Note- One must annoy the Aquarium folks to have a more streamlined Aquarium deployment process**

For now, follow the instructions given below:

Rename `docker-compose.yml` to `docker-compose-old.yml` and `docker-compose-production.yml` to `docker-compose.yml`.

Add the required credentials for the following (ask AWS admin for these):

1. MySQL DB - `/docker/aquarium/database.yml`
1. Google Sheets - `google_sheets_config.json`
1. AWS S3 - `/docker/aquarium/production.rb`

Finally,

Run `docker-compose up --build`

Note- We rename the `docker-compose.yml` because I wasn't able to run the other docker-compose files for some reason

