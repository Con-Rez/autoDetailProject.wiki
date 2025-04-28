The Schedule Appointment functionality is directly tied to the admin's Google Appointments gmail account. For login information regarding this account, refer to the provided env file.
# How to Find the Appointments Calendar
 1. Go to [Google Calendar](https://calendar.google.com/calendar/u/0/r) and login using the Google Appointments Gmail account provided in the env file by clicking **Sign In** at the top right.
	 - If you're already signed in using the incorrect account, click the Google Account profile at the top right, and then click **Add Account** and login as previously directed. 
 2.  This should bring you to the Google Calendar with the Appointment windows set at the moment. 
	 - ![enter image description here](https://github.com/Con-Rez/autoDetailProject/blob/main/docs/images/AdminAppointmentCalendar.png?raw=true)
# How to Edit Appointment Availability (Globally and Individually)
If you would like to edit the appointment availability for all days of the year, you can do so by doing the following. Most of these settings apply globally to all appointments available year-round unless stated otherwise. 
 1. Click an empty appointment slot to expand a preview regarding the appointment, then click the **Edit Appointment Schedule** button
	 - ![enter image description here](https://github.com/Con-Rez/autoDetailProject/blob/main/docs/images/AdminAppointmentCalendarEmptyAppointmentClickedEditHighlighted.png?raw=true)
 2.  This will open the Appointment Schedule Editing Window. 
     - ## *Appointment Duration*
	     - This is how long an appointment that has been scheduled will last within the availability that has been set.
		     - ![enter image description here](https://github.com/Con-Rez/autoDetailProject/blob/main/docs/images/AdminAppointmentCalendarGlobalAppointmentEditingAppointmentDuration.png?raw=true)
     - ## *General Availability*
	     - This is the availability appointments are allowed for. Based on the times set per day below, the appointment availability is repeated weekly all year long. 
		     - If you would like to be unavailable on a given day every week for appointments, click the **[No Symbol](https://en.wikipedia.org/wiki/No_symbol)** to the right of the time. To undo the change, click the  **[Circled Plus Symbol](https://en.wikipedia.org/wiki/Circled_plus)** next to the Unavailable day. 
		     - If you would like to add two appointment availability windows on a single day (such as having availability from 9am to 1pm, and then from 4pm to 5pm), then edit the time for the first section as needed, then click the **Circle Plus Icon** to the right of the time to add a second availability window to the same day.
        - ![enter image description here](https://github.com/Con-Rez/autoDetailProject/blob/main/docs/images/AdminAppointmentCalendarGlobalAppointmentEditingGeneralAvailability.png?raw=true)
     - ## *Scheduling Window*
	     - Click the **[Google Arrow Down](https://fonts.google.com/icons?selected=Material%20Symbols%20Outlined:keyboard_arrow_down:FILL@0;wght@400;GRAD@0;opsz@24&icon.query=Keyboard%20Arr&icon.size=24&icon.color=#e3e3e3)** to expand the options for proper viewing. 
		- You can set if you want the appointments to be available only within a certain date range, or Available Now as soon as they are ready.
	    - You can also set if you would like to restrict how far out an appointment can be made into the future, and the minimum amount of time you want to allow a customer to schedule an appointment beforehand (such as 12 hours before the appointment time).
		    - ![enter image description here](https://github.com/Con-Rez/autoDetailProject/blob/main/docs/images/AdminAppointmentCalendarGlobalAppointmentEditingSchedulingWindows.png?raw=true)
     - ## *Adjusted Availability (INDIVIDUAL Appointment Availability Day Editing)*
		  - Click the **[Google Arrow Down](https://fonts.google.com/icons?selected=Material%20Symbols%20Outlined:keyboard_arrow_down:FILL@0;wght@400;GRAD@0;opsz@24&icon.query=Keyboard%20Arr&icon.size=24&icon.color=#e3e3e3)** to expand the options for proper viewing.  
	     - This allows you set special exemptions ahead of time if you'll be unavailable on certain days of the year.  Just click **Change a date's availability**, then select the date in the calendar that appears, and then set the special exemption's hours as needed.
		    - ![enter image description here](https://github.com/Con-Rez/autoDetailProject/blob/main/docs/images/AdminAppointmentCalendarGlobalAppointmentEditingAdjsutedAvailability.png?raw=true)
     - ## *Booked Appointment Settings*
		  - Click the **[Google Arrow Down](https://fonts.google.com/icons?selected=Material%20Symbols%20Outlined:keyboard_arrow_down:FILL@0;wght@400;GRAD@0;opsz@24&icon.query=Keyboard%20Arr&icon.size=24&icon.color=#e3e3e3)** to expand the options for proper viewing. 
	     - You can set a buffer time here, or how much time needs to be between each appointment.
	     - A max number of appointments that can be made within a given day.
	     - If Users can invite others to their appointments within their personal Google Calendar.
		   - ![enter image description here](https://github.com/Con-Rez/autoDetailProject/blob/main/docs/images/AdminAppointmentCalendarGlobalAppointmentEditingBookedAppointmentSettings.png?raw=true)
     - ## *Calendars*
		  - Click the **[Google Arrow Down](https://fonts.google.com/icons?selected=Material%20Symbols%20Outlined:keyboard_arrow_down:FILL@0;wght@400;GRAD@0;opsz@24&icon.query=Keyboard%20Arr&icon.size=24&icon.color=#e3e3e3)** to expand the options for proper viewing.  
	     - You can set here if you'd like the events to be a certain color in the calendar. 
	     - You can also set to prevent appointments from being set if the calendar detects another conflicting google calendar event happening within the same time in the availability
	       - ![enter image description here](https://github.com/Con-Rez/autoDetailProject/blob/main/docs/images/AdminAppointmentCalendarGlobalAppointmentEditingCalendars.png?raw=true)
3. After modifying any settings as needed, click **Next** at the bottom to go to the next menu. Note you will need to click the **[Google Arrow Down](https://fonts.google.com/icons?selected=Material%20Symbols%20Outlined:keyboard_arrow_down:FILL@0;wght@400;GRAD@0;opsz@24&icon.query=Keyboard%20Arr&icon.size=24&icon.color=#e3e3e3)** to expand all of these options for proper viewing. 
   - ![enter image description here](https://github.com/Con-Rez/autoDetailProject/blob/main/docs/images/AdminAppointmentCalendarGlobalAppointmentEditing2.png?raw=true)
   - ## *Booking Page photo and name*
	   - This sets the name displayed on the signature of an appointment confirmation.  
		   - ![enter image description here](https://github.com/Con-Rez/autoDetailProject/blob/main/docs/images/AdminAppointmentCalendarGlobalAppointmentEditingBooking.png?raw=true)
   - ## *Location and conferencing*
	   - This sets the meeting type and the address displayed as the meeting spot for each appointment
		   - ![enter image description here](https://github.com/Con-Rez/autoDetailProject/blob/main/docs/images/AdminAppointmentCalendarGlobalAppointmentEditingLocation.png?raw=true)
   - ## *Description*
	   - This is the description included with all appointments.
		   - ![enter image description here](https://github.com/Con-Rez/autoDetailProject/blob/main/docs/images/AdminAppointmentCalendarGlobalAppointmentEditingDescription.png?raw=true)
   - ## *Booking form*
	   - This is the information required to be entered for each appointment.
		   - ![enter image description here](https://github.com/Con-Rez/autoDetailProject/blob/main/docs/images/AdminAppointmentCalendarGlobalAppointmentEditingBookingForm.png?raw=true)
   - ## *Payments & cancellation policy*
	   - For a premium cost, you can require payment for scheduling of, and the cancellation of appointments here.
		   - ![enter image description here](https://github.com/Con-Rez/autoDetailProject/blob/main/docs/images/AdminAppointmentCalendarGlobalAppointmentEditingPayments.png?raw=true)
   - ## *Booking confirmations and reminders*
	   - This setting controls if an email confirmation is sent out on the user on confirmation of an appointment. 
		   - ![enter image description here](https://github.com/Con-Rez/autoDetailProject/blob/main/docs/images/AdminAppointmentCalendarGlobalAppointmentEditingBookingConfirmation.png?raw=true)
4. Click **Save** at the bottom to confirm any changes.
# How to Review Scheduled Appointments and/or Cancel them.
 1. You will find that Appointment Windows with appointments filling them in the form of blocks. If you would like to cancel an appointment on the behalf of a customer, first click the event, 
 2. Then click **Cancel Appointment** at the bottom of the appointment preview.
	 - ![enter image description here](https://github.com/Con-Rez/autoDetailProject/blob/main/docs/images/AdminAppointmentCalendarGlobalAppointmentCancelling.png?raw=true)
# How to Calendar Sync Appointments
You may find yourself wishing you could view or control the calendar from an app such as the Windows Calendar app, or the iPhone Calendar app. This is entirely possible. With some calendar applications, you can sync your calendar using your Google Account. While you won't be able to edit the appointments through this, you will be able to sync events with the calendar, allowing for events that conflict with appointment times to become listed as unavailable automatically.
## Syncing with Calendar Apps that Support Google
 1. Open your other calendar application.
 2.  Look for an option to add another account. This might be in **Settings** or **Preferences**
 3.  Use **Sign in with Google** to start the process of giving access to your Google Account.
 4.  Follow the steps to add your Google Account.
## Syncing with Calendar Apps that Do Not Support Google
 1. On your computer, open Google Calendar.
 2. In the top right, click the **[Settings Cog Wheel](https://fonts.google.com/icons?selected=Material%20Symbols%20Outlined:settings:FILL@0;wght@400;GRAD@0;opsz@24&icon.query=settings&icon.size=24&icon.color=#e3e3e3)** and then **Settings**.
 3. On the left panel, under **Settings for my calendars**, click the name of the calendar you want to use.
 4. Click **Integrate calendar**.
 5. In the **Secret address in iCal format** section, copy the link.
 6. Paste the link as directed by your other calendar application.
