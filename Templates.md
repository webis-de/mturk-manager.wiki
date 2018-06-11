# Worker templates

A worker template defines how a hit will look to the workers. 
You can get the HTML template from the [MTurk reference](https://docs.aws.amazon.com/AWSMechTurk/latest/AWSMturkAPI/ApiReference_HTMLQuestionArticle.html#ApiReference_HTMLQuestionArticle-example) or by clicking on the spoiler below.
<details>
<summary>Show worker template</summary>   
<pre>
&lt;!DOCTYPE html&gt;
&lt;html&gt;
    &lt;head&gt;
        &lt;meta http-equiv='Content-Type' content='text/html; charset=UTF-8'/&gt;
        &lt;script type='text/javascript' src='https://s3.amazonaws.com/mturk-public/externalHIT_v1.js'&gt;&lt;/script&gt;
    &lt;/head&gt;
    &lt;body&gt;
        &lt;form name='mturk_form' method='post' id='mturk_form' action='https://www.mturk.com/mturk/externalSubmit'&gt;
        &lt;input type='hidden' value='' name='assignmentId' id='assignmentId'/&gt;
        &lt;h1&gt;What's up?&lt;/h1&gt;
        &lt;p&gt;&lt;textarea name='comment' cols='80' rows='3'&gt;&lt;/textarea&gt;&lt;/p&gt;
        &lt;p&gt;&lt;input type='submit' id='submitButton' value='Submit' /&gt;&lt;/p&gt;&lt;/form&gt;
        &lt;script language='Javascript'&gt;turkSetAssignmentID();&lt;/script&gt;
    &lt;/body&gt;
&lt;/html&gt;
</pre>
</details>

You must not remove or change the JavaScript related parts and the `form` properties. Otherwise, you are free to design the hit as you wish; You can import JavaScript and CSS scripts, images and other assets from external sources as usual.

Values provided in the csv file to create a batch can be used in the templates by including placeholders into the template. The structure of a placeholder looks like the following: `${column_name}`. In this example, the value of the csv column named 'column_name' will be replaced with the placeholder.

# Requester templates
Requester templates are the real benefit you get using the MTurk Manager. They allow you to design your own view for each assignment in a batch to get a better understanding of the results than looking at a csv file or a table.

You have to design a requester assignment template for each worker template. This template is responsible to show the results of the assignment and to provide the approve/reject buttons for the corresponding assignment. You may also design a requester hit layout for each worker template. This hit layout is useful to combine information displayed for each assignment in order that you don't show the same information more than once.

To better understand the difference between requester assignment templates and requester hit templates consider the following example. You created a batch of hits where each hit shows an image and the workers have to judge the image by its beauty. If you specify a requester assignment template only the image would be displayed for every assignment in each hit. If you set the number of assignments per hit to a high count you would see the same image many times. It's better to add the image to the requester hit template and design the requester assignment templates to only show the judgment of the workers. In that way, you'll see the image only once followed by all the judgment of the workers.