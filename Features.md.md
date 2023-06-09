| [Home](Home.md) | |[Features](Features.md) | |[Installation](Installation.md) | [About](About.md) | [Contact](Contact.md) 

Features

- User registration and login
- Search for available rooms based on name and date range
- Make room bookings
- View and manage bookings
- User authentication and access control

  File Structure

- `index.php`: The main entry point of the application. Displays the homepage and allows users to navigate to other sections.
- `login.php`: Handles user login functionality.
- `logout.php`: Logs out the currently logged-in user.
- `registration.php`: Handles user registration functionality.
- `search_bookings.php`: Allows users to search for available rooms based on name and date range.
- `view_bookings.php`: Displays the user's bookings and provides options to update or delete them.
- `config.php`: Contains the database configuration settings.
- `css/`: Directory containing CSS stylesheets.
- `create_booking.php`: Allows admin users to make a reservation.
- `dashboard.php`: Allow the admin users to manage the system
- `manage_users.php`:Allow the admin users to manage registration users
- `calendar.php`: Is the same to index.php but is displayed in dashboard.php for diplaying the date of book.

 Dependencies

- PHP (minimum version 7.0)
- MySQL
