# Worker Templates

A worker template defines how a hit will look to the workers. 
You can get the HTML template from the [MTurk reference](https://docs.aws.amazon.com/AWSMechTurk/latest/AWSMturkAPI/ApiReference_HTMLQuestionArticle.html#ApiReference_HTMLQuestionArticle-example) or by clicking on the spoiler below.
<details>
<summary>Show worker template</summary>   
<pre>
&lt;!DOCTYPE html&gt;
&lt;html&gt;
    &lt;head&gt;
        &lt;meta http-equiv="Content-Type" content="text/html; charset=UTF-8"/&gt;
        &lt;script type="text/javascript" src="https://s3.amazonaws.com/mturk-public/externalHIT_v1.js"&gt;&lt;/script&gt;
    &lt;/head&gt;
    &lt;body&gt;
        &lt;form name="mturk_form" method="post" id="mturk_form" action="https://www.mturk.com/mturk/externalSubmit"&gt;
        &lt;input type="hidden" value="" name="assignmentId" id="assignmentId"/&gt;
          &lt;h1&gt;What's up?&lt;/h1&gt;
          &lt;p&gt;&lt;textarea name="comment" cols="80" rows="3"&gt;&lt;/textarea&gt;&lt;/p&gt;
        &lt;p&gt;&lt;input type="submit" id="submitButton" value="Submit" /&gt;&lt;/p&gt;&lt;/form&gt;
        &lt;script language="Javascript"&gt;turkSetAssignmentID();&lt;/script&gt;
    &lt;/body&gt;
&lt;/html&gt;
</pre>
</details>

You must not remove or change the JavaScript related parts and the `form` properties. Otherwise, you are free to design the hit as you wish; You can import JavaScript and CSS scripts, images and other assets from external sources as usual.

Values provided in the csv file to create a batch can be used in the templates by including placeholders into the template. The structure of a placeholder looks like the following: `${column_name}`. In this example, the value of the csv column named 'column_name' will be replaced with the placeholder.

# Requester Templates
Requester templates are the real benefit you get using the MTurk Manager. They allow you to design your own view for each assignment in a batch to get a better understanding of the results than looking at a csv file or a table.

You have to design a requester assignment template for each worker template. This template is responsible to show the results of the assignment and to provide the approve/reject buttons for the corresponding assignment. You may also design a requester hit layout for each worker template. This hit layout is useful to combine information displayed for each assignment in order that you don't show the same information more than once.

To better understand the difference between requester assignment templates and requester hit templates consider the following example. You created a batch of hits where each hit shows an image and the workers have to judge the image by its beauty. If you specify a requester assignment template only the image would be displayed for every assignment in each hit. If you set the number of assignments per hit to a high count you would see the same image many times. It's better to add the image to the requester hit template and design the requester assignment templates to only show the judgment of the workers. In that way, you'll see the image only once followed by all the judgment of the workers.

## Requester Assignment Templates
The requester assignment template is used to design the results of the workers.

Since a requester assignment template is associated to a worker template it has access not only to the values of the csv values used to create the hit but also to the results of the workers. The values of the corresponding row in the csv file are available in the `question` JavaScript variable and the results of the worker are stored in the `answer` JavaScript variable. To inject the values of the `question` and `answer` variables into your template you have access to the `assignment_wrapper` variable which wraps the current assignment. You can use the jQuery `find()` function to inject the values into any tag inside of the `assignment_wrapper`.

The input elements to approve/reject the assignments are injected into the tag containing the `data-inject_input_forms`. In that way you are able to determine the location of the input elements. If you forget to set the `data-inject_input_forms` attribute you can not approve/reject the assignment. Open the following spoiler to see an example assignment requester template.
<details>
<summary>Show example requester assignment template</summary>   
<pre>
&lt;div class=&quot;col-12&quot;&gt;
    &lt;div class=&quot;input_text&quot;&gt;&lt;/div&gt;
    &lt;div data-inject_input_forms&gt;&lt;/div&gt;
&lt;/div&gt;
&lt;script&gt;
    var input_text = assignment.answer.input1;
    assignment_wrapper.find('.input_text').text(input_text);
&lt;/script&gt;
</pre>
</details>

**You have to use the `var` keyword to declare custom JavaScript variables!
The `let` and `const` keywords are not allowed because the templates may be inserted multiple times into the page and therefore the variables would be redeclared which is forbidden using the `let` and `const` keywords.**

## Requester hit templates
If you do not specify a requester HIT template the following the default template will be used instead.

<details>
<summary>Show default requester HIT template</summary>   
<pre>
&lt;div class=&quot;col-12&quot;&gt;
    &lt;div data-inject_assignments&gt;&lt;/div&gt;
&lt;/div&gt;
</pre>
</details>

If you want to create your own requester hit template you'll have to specify with the `data-inject_assingments` attribute where the assignments should be inserted.

You have access to the JavaScript variable `question` which is a object containing the csv columns as property keys and values of the corresponding row as property values.

Since multiple requester hit templates may be shown you are not allowed to use `id` attributes in your templates to prevent multiple HTML tags with the same id on the same page. Instead you have access to the `hit_wrapper` JavaScript variable which wraps the current hit and can be used together with the `find()` function from jQuery to find any tag inside of your template. Click the following button to see an example hit requester template.

<details>
<summary>Show example requester HIT template</summary>   
<pre>
&lt;div class=&quot;col-12&quot;&gt;
    &lt;div class=&quot;input_text&quot;&gt;&lt;/div&gt;
    &lt;div data-inject_assignments&gt;&lt;/div&gt;
&lt;/div&gt;
&lt;script&gt;
    var input_text = question.column1;
    hit_wrapper.find('.input_text').text(input_text);
&lt;/script&gt;
</pre>
</details>

**You have to use the `var` keyword to declare custom JavaScript variables!
The `let` and `const` keywords are not allowed because the templates may be inserted multiple times into the page and therefore the variables would be redeclared which is forbidden using the `let` and `const` keywords.**