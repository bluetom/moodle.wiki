Link to the tracker issue: https://tracker.moodle.org/browse/MDL-77923

This pull request is the first part of a 3-step plan to make the moodle activity a fully-fledged student response system.

1) Add  grading to the mod choice
2) Add a chart as a gamification element and pimp up the module design (especially for mobile devices)
3) Improve performance by implementing a new bus system for large votings

# Description
This PR adds a simple form of grading to the choice module. 

## Enabling grading

In the choice instance settings you find the option group "Grade" with the option "Maximum grade (points)", default value "0". If you enter a positive integer value here (client-side rule "positiveint" is applied here) some additional fields will be revealed: "Grade pass (points)" (positiveint, optional) and "Grade category" (optional).

![Optiongroup Grade](http://www.tom4you.com/images/OptiongroupGrade.png)

With a valid value in the maximum grade field an additional field "Share (percent)" for every answer option is created. The sum of all its values has to be 100, this is controlled by the server side form validation and indicated by an error message if it is not correct. 

![Share option for every answer](http://www.tom4you.com/images/Share_options.png)

As soon as the instance settings with valid grading values are saved successfully a grade item is created (function choice_grade_item_update in lib.php).

![Choice grade item](http://www.tom4you.com/images/ChoiceGradeItem.png)

## Disabling the grading feature

If the maximum grade value in the choice-instance setting is changed to "0" or <nothing> the grade item will be deleted (during the next cronjob probably).

## How ratings are written

If the grading feature is enbabled the function "choice_grade_item_update" in lib.php is used to save the rating of a user for this instance. This is done when a user submits his answers (function choice_user_submit_response in lib.php). The percent values of the chosen answers are summed up and transformed to a point value according to the maximum grade value. This value is inserted into the grade item by the choice_grade_item_update function.

Grading by scales is not supported by this pull request.

If you use the option "Allow more than one choice to be selected" you should insert negative values in "wrong" answer options. Otherwise checking all answers would sum up to the full score.

# Testing instructions

There is already a basic behat test for the grading feature: "grade_choice.feature".
It includes 
- Adding choice activity with grading and checking if the grade item has been created
- Completing the activity as a student and checking the student's grade value as a teacher in the gradebook
- Changing the grade maximum value to 0 when updating an instance and checking if grade item has been removed

Other things to be tested:
- If grade max is a numeric value > 0 the sums of the Share options of the used answers options have to be 100. Otherwise an error message should be displayed.
- Only float numbers in the share options fields and integer numbers in the grade maximum field are allowed. Wrong values lead to an error message.
- Is the computing of a user's grade correct?
- Leads a change of the activity name in the course page to a change of the grade item name accordingly?
- Are the grading settings copied correctly if a choice activity is duplicated or imported?