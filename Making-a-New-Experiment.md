Designing and running a new experiment with NivTurk should (hopefully) be simple and easy. All an experimenter needs to do is insert their jsPsych experiment code into the preexisting NivTurk architecture. The steps below suggest how one might accomplish this. 

## Step 1: Clone the Repository

The first step is to make a local copy of NivTurk. To do this, open a terminal and run:

```bash
git clone https://github.com/nivlab/nivturk.git
```

Alternately, you can **fork** or **download** the repository from the home page: https://github.com/nivlab/nivturk.  

## Step 2: Design new experiment

In the downloaded NivTurk files, find the **experiment.html** file (in /app/templates/experiment.html). This is the file where you should write or copy/paste your jsPsych experiment. Everything should work with NivTurk as long as you:

1. Copy any additionally needed plugins into the appropriate folder (e.g. /app/static/js). 
2. Keep the original `on_finish` code. Specifically, make sure to preserve:

```html
jsPsych.init({
    timeline: timeline,
    on_finish: function() {
        return_data("{{workerId}}", "{{assignmentId}}", "{{hitId}}",  "{{a}}", "{{tp_a}}", "{{b}}", "{{tp_b}}", "{{c}}", "{{tp_c}}");
    }
})
```

The `return_data()` function, executed `on_finish` when the experiment is over, is what passes the jsPsych JSON output to NivTurk.

## Step 3: Copy to Server

Finally, open a terminal and SSH in:

```bash
ssh <user-name>@<server-name>.princeton.edu
```
To copy your code, you can use `sftp` or Github:

```bash
git clone <experiment-repo>
```

## Step 4 (Optional): Cross-Browser Testing

We recommend experimenters test their experiments on a variety of platforms and browsers before deploying an experiment. Cross-browser testing (e.g. testing an experiment on Chrome, Safari, Firefox, etc.) ensures that your code is robust across a variety of user environments. [Browserling](https://www.browserling.com/) offers free cross-browser testing across the most common browsers.