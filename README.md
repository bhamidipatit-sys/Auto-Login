# Auto-Login

## Overview

Manually logging into
- **Feedback and Monitoring:** The script provides feedback on login outcomes, allowing you to monitor the results of login attempts efficiently.

## Prerequisites

1. Python (3.6 or higher)
2. Selenium library
3. Firefox WebDriver (for other browsers, replace `webdriver.Firefox()` with the respective driver)

## Installation

1. Clone this repository or download the script.

   ```python
   git clone https://github.com/iftekharmickey/Auto-Login.git
   ```
   
3. Install the required libraries by running:

   ```python
   pip install selenium
   ```
4. Open the script and customize it according to your website's login page.

5. Run the script and enjoy automated web login.

## Usage

- Replace the `url` variable with the URL of the login page you want to automate.
- Customize the `username_input` and `password_input` lines to locate the username and password input fields using the appropriate method (e.g., `By.NAME`, `By.ID`, `By.XPATH`).
- Input your username and password.
- Customize the `login_button` line to locate and click the login button using the appropriate method (e.g., `By.NAME`, `By.ID`, `By.XPATH`).
- Run the script and let it handle the login for you.

## Caution

Please use this script responsibly and only for legal and ethical purposes. Unauthorized use may violate laws and is not endorsed.

## License

This project is licensed under the MIT License. For details, see the ([LICENSE](https://github.com/iftekharmickey/Auto-Login/blob/main/LICENSE)) file.

## Acknowledgments

Inspired by the power of automation and Selenium.

## Author

This tool is developed by [Iftekhar Tahir](https://github.com/iftekharmickey).

If you have any questions or suggestions, feel free to reach out at iftekhar.tahir@proton.me.

Enjoy the convenience of automated web logins with the Auto-Login!
