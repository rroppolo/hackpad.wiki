# Automation Advanced JSON Editor

Here we will walk through the steps required to hook up a simple trigger to an existing assessment, using the advanced JSON editor provided in the ACT.md automation library.  Though the example given is contrived, it represents the real process which the ACT.md engineering team currently uses to add a custom trigger to a pre-existing assessment or template within ACT.md.

Step 1: Create the assessment with the correct permissions using the standard workflow editor UI.

The setup of the assessment, group permissions, questions, and answer options typically takes place before involving the engineers.





Example assessment:

Favorite color assessment
-------------------------

What is your favorite color?
Blue
Red
Yellow

Example trigger:
When question answer is Blue and assessment is finished, trigger the "Favorite food assessment"

Step 1:

Choose the template/assessment/action that will be run when the trigger is fired

Select the template from the library



Step 2:

Create register block for assessment object.  This goes inside the createassessment action.

"register": [{
  "slug": "favorite-color-assessment-reference",
  "service": "ACTMD",
  "object_id": "[[ref:favorite-color-assessment]::output['object_id']]",
  "object_type": "[[ref:favorite-color-assessment]::output['object_type']]",
  "object_updated_at": "[[ref:favorite-color-assessment]::output['object_updated_at']]"
}]

Step 2:

Create register block for question object.  This goes inside the createquestion action.

"register": [{
  "slug": "what-is-your-favorite-color-reference",
  "service": "ACTMD",
  "object_id": "[[ref:what-is-your-favorite-color]::output['object_id']]",
  "object_type": "[[ref:what-is-your-favorite-color]::output['object_type']]",
  "object_updated_at": "[[ref:what-is-your-favorite-color]::output['object_updated_at']]"
}]

Step 3:

Create trigger in createquestion action.

 "trigger_templates": [
     {
       "actions": [
         {
           "action_id": "a21272f7-44e3-4714-9fa3-e1ed2ffe5c9e",
           "action_type": "WorkflowTemplate"
         }
       ],
       "conditions": [
         {
           "condition": {
             "op": "=",
             "attr": "answer_value",
             "val_type": "string",
             "val_right": "Blue"
           },
           "conditionable": "[[ref:what-is-your-favorite-color-reference]]"
         },
         {
           "condition": {
             "op": "=",
             "attr": "progress",
             "val_type": "string",
             "val_right": "finished"
           },
           "conditionable": "[[ref:favorite-color-assessment-reference]]",
         }
       ]
     }
 ]





