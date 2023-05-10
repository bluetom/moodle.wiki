Link to the tracker issue: https://tracker.moodle.org/browse/MDL-77923

This pull request is the first part of a 3-step plan to make the moodle activity a fully-fledged student response system.

1) Add  grading to the mod choice
2) Add a chart as a gamification element and pimp up the module design (especially for mobile devices)
3) Improve performance by implementing a new bus system for large votings

# Description
This PR adds a simple form of grading to the choice module. 

In the choice instance settings you find the option group "Grade" with the option "Maximum grade (points)", default value "0". If you enter a positive integer value here (client-side rule "positiveint" is applied here) some additional fields will be revealed: "Grade pass (points)" (positiveint, optional), "Grade category" (optional) and a field "Fraction (percent)" for every answer option. The sum of all "Fraction"-values has to be 100, this is controlled by the server side form validation and indicated by an error message if not so. As soon as the instance settings with valid grading values are saved successfully a grade item is created (funtion grade_item_update in lib.php).

If the "Maximum grade"-value in the choice-instance setting is changed to "0" or nothing the grade item will be deleted (during the next cronjob probably).

If the grading is active the function "grade_item_update" in lib.php is used to save gradings of a user for this instance. This is done when a user submits his answers (function user_submit_response). The percent-values of the chosen answers are summed up and transformed to a point-value according to the "Maximum grade"-value. This value is inserted in the grade item by the grade_item_update-function.

Grading by scales is not supported by this Pull Request.

# Testing instructions