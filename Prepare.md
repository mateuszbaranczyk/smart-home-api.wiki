# Setting up and Configuring Smart Home API with Yeelight

This guide walks you through the necessary steps to configure the Yeelight app for API visibility, create admin and standard user accounts in a Docker environment, and set up HTTP Client authentication.
### Step 0: Run app
Follow `Deployment` instructions from readme https://github.com/mateuszbaranczyk/smart-home-api

### Step 1: Enable LAN Mode in Yeelight Mobile App

1. Open the Yeelight mobile app on your smartphone.
2. Go to the settings of each Yeelight device you want to control via the API.
3. Enable LAN Mode.

> **Note:** Without enabling LAN Mode, your devices will not be visible for API integration.

### Step 2: Create Admin Account in Docker

To manage users and devices, you need an admin account. Perform the following steps in your Docker environment:

1. Open your terminal or command prompt.
2. Run the following command to create a superuser account for the admin:
    ```bash
    docker <docker name> exec -it python manage.py createsuperuser
    ```
3. Follow the prompts to set up the admin credentials.

### Step 3: Create a Standard User for Device Access

1. Log in to the admin panel of your application at `https://<your-domain>/admin/` using the admin account created in Step 2.
2. Navigate to the User section in the admin interface.
3. Use the user creation form to create a standard user account.

> **Note:** This account will be used for devices and applications to access the API.

### Step 4: Configure HTTP Client

Install app on your watch https://apps.garmin.com/apps/da241207-e929-4cdf-9662-11ab17ffd70d

To interact with the API, set up your HttpClient as follows:
1. Go to `<domain>/login` and login as device user from step 3.
2. Go to `<domain>/token` and copy value `Token xxxxx`
3. Paste it to `Authorization Header Value` in mobile app.
4. Set the Base URL.
5. `Endpoint Definition Location` set `Base URL`.
6. `Endpoint Loading` set `On Each App Start`.
