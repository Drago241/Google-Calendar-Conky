A Google Calendar-inspired desktop widget for Conky. It consists of two main components: a Today widget showing immediate agenda items and a Month widget providing a full calendar grid and upcoming 30-day events.
🛠 Dependencies

To run these widgets, your system must have the following components installed and configured:
1. System Packages

    Conky: Must be compiled with Lua and Cairo support to render the rounded backgrounds.

    Python 3: Required to run the calendar parsing scripts.

2. Fonts

    JetBrainsMono Nerd Font: The configuration specifically calls for this font to handle both the clean typography and the icons (like the event dots ◆).

        Note: If you use a different font, you must update the font strings in both .conkyrc files and the F_DAY/F_NUM variables in the Python scripts.

3. Python Environment & Libraries

The scripts are configured to run from a virtual environment located at ~/.gcal_env/ or anywhere else. You will need the following libraries:

    requests: For fetching the iCal feed from Google.

    icalendar: For parsing the calendar data.

    python-dateutil: For handling timezones and date arithmetic.

Setup Command:
Bash

python3 -m venv ~/.gcal_env
source ~/.gcal_env/bin/python3/activate
pip install requests icalendar python-dateutil

🚀 Setup & Configuration
1. Google Calendar Integration

You must provide your private iCal URL for the widgets to display your data:

    Go to Google Calendar Settings.

    Select your calendar and find "Secret address in iCal format".

    Paste this URL into the ICAL_URL variable in both parse_month.py and parse_today.py.

2. File Placement

The configurations expect the files to be located in ~/.conky/Google-Calendar/. If you place them elsewhere, you must update the lua_load paths and the ${execpi} paths in the following files:

    month_cal.conkyrc 

    today_events.conkyrc 

3. Execution

Start the widgets using the following commands:
Bash

conky -c ~/.conky/Google-Calendar/today_events.conkyrc &
conky -c ~/.conky/Google-Calendar/month_cal.conkyrc &

🎨 Visual Customization

    Backgrounds: The rounded white background is drawn via Lua (rounded_white.lua). You can adjust the opacity or corner radius (r) within that file.

    Positioning: Adjust gap_x and gap_y in the .conkyrc files to move the widgets on your screen.

    Colors: The widgets use a light-themed palette (Google Blue, Near-Black, and Muted Gray) defined in the conky.config block.
