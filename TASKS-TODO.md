1. Create - Close day - menu and functionality (needs a process description) -> check documentation
2. Create the Sales Module (Refer to documentation):
    3a. creating order
    3b. change order status (waiting/canceled/active/invoiced)
3. Column sizes should be at the maximum possible.
4. We need to finish the Profiles configuration. We need to add a custom button and it will open a window with a tree with checkbox. We will store the checkboxes into the database, simply adding them into the profile permissions.
5. (Damir) Fix the order of Shift, and Shift Start and Shift End should be Time.
6. (Damir) In Assignment, the assignment day should be read only and it should store the "current day", remove time picker
7. (Damir) Search a report tool similar to JasperReport (We can even use JasperReport if it is still usable in JavaFX). If you find something better, it would be great. It should be able to, export to PDF, XLS, CSV, and it should accept parameters, like date range, booleans, string, etc. (https://github.com/gbfragoso/JasperViewerFX)
8. In the report option, after we click we should see a report window that lists all the reports available. We can click on "Generate Report" and it should open the Jasper Report report. It should ask the parameters.
