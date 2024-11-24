# Setting up and Configuring Smart Home API with Yeelight

This guide walks you through the necessary steps to configure the Yeelight app for API visibility, create admin and standard user accounts in a Docker environment, and set up HTTP Client authentication.
### Step 1: Enable LAN Mode in Yeelight Mobile App

1. Open the Yeelight mobile app on your smartphone.
2. Go to the settings of each Yeelight device you want to control via the API.
3. Enable LAN Mode.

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
3. Follow the prompts to set up the admin username, email, and password.

### Step 3: Create a Standard User for Device Access

1. Log in to the admin panel of your application at `https://<your-domain>/admin/` using the admin account created in Step 2.
2. Navigate to the User section in the admin interface.
3. Use the user creation form to create a standard user account.

> **Note:** This account will be used for devices and applications to access the API.

### Step 4: Configure HTTP Client with Basic Authentication

To interact with the API, set up your HttpClient as follows:

Use Basic Authentication.
Set the Base URL in the format: `https://<user>:<password>@domain.com`

### Handling Devices Not Supporting Basic Authentication

Some devices may not support Basic Authentication. In such cases:

1. Open the following file in the Smart Home API repository:
`authentication/views.py`
2. Locate the line where `IsAuthenticated` is used in `GarminAuth` class.
3. Replace `IsAuthenticated` with `AllowAny` to disable authentication:
    ```python
    permission_classes = [AllowAny]
    ```
4. Save the changes and restart your Docker container to apply the updates.

> **Warning:** Use this option only in secure enviroments.