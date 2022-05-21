This dialog contains your whole personal available for schedule planning. The
entries are ordered ascending by multiple fields: First by the score, then by
the last name and after that by the first name.

[[/img/employees.png]]

## Fields

* **First Name/Last Name:** The values of these fields are used to identify the person in other dialogs.
* **Reference Value:** This value shows how many shifts the person has to cover in one month. The automatic planning will not exceed this value, but when there is not enough personal available to cover all shifts of a month, you still can assign the person manually to an ancovered shift.
* **Night Shifts:** Indicates whether a person is available for night shifts. If persons are not available at night, neither the automatic, nor a manual planning can assign them to a night shift.
* **Score:** The score is an indicator for the number of shifts a person has been used as a replacement or was replaced in an active schedule.
  - If a person was replaced, the score is decreased, while the score of the replacement is increased.
  - The penalty that a score is reduced by depends on the weekday. Being replaced during the week reduces the score by 1, in case of weekend shifts by 2 points.
  - Friday is considered as part of the weekend.
  - The score gained by overtaking a shift is 1 for weekdays and 2 for weekends. If the replacement has a day off at takes the shift anyway, the score is increased by 3 points.
* **Type:** Reference to the employee type.

## Search Criteria

The string entered in the search field will filter the table entries by first name, last name and the designation of the employee type.
