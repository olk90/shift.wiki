The whole planning process is executed in this dialog. In order to work
properly, the other dialogs must be filled with data, so check out their wiki
pages first!

As shown in the screenshot, it might occur, that the automatic planning will not
fill all slots. This simply means, that there is not enough personal to cover
the shifts. It is still possible to fill these gaps manually.

[[/img/planning.png]]

## Fields

* **Date:** The day the schedule is planned for
* **Day Shift:** Name of the employee covering the day shift
* **Night Shift:** Name of the employee covering the night shift
* **Comment:** Optional free text comment

## Buttons

* **Create:** Create an empty schedule table for the selected month. Afterwards you may assign shifts manually before the automatic planning to make sure certain employees can cover shifts they might have requested. Manual assignment before the planning is not mandatory though.
* **Plan:** This button triggers the automatic planning and fill the gaps with the remaining personal. For Further information see section _[Planning Criteria](https://github.com/olk90/shift/wiki/Planning#planning-criteria)_.
* **Activate:** Once a schedule has been activated, changing the shifts is still possible, but the scores of the employees are adjusted.
* **Clear:** Purges all shifts for the month and the planning can start over.
* **Export:** Writes the selected month's schedule to an `xlsx` file.

## Search

The string entered in the search field will filter the table entries by the
employee's full name covering the day or the night shift. Additionally the
comments are searched for a match.

Further more the month and the year in the control panel below the search line
are used to filter the table contents, so there will be always one month
displayed alone.

## Planning Criteria

There are several criteria that will cause the automatic planning to exclude an
employee from the candidates for a specific shifts:

* Between two shifts of an employee there must be a gap of at least two shifts.
* Respecting off periods
  - Employees must not be planned for shifts when they have an off period during the day in question.
  - The night shift of the last day before an off period starts is not allowed either.
* Employees excluded for night shifts (s. field Night Shifts in _[Employee Dialog](https://github.com/olk90/shift/wiki/Employees#fields)_) must be planned for such.
* Each employee should have at least two free weekends a month.
