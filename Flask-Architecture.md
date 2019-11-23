In this section we review the Flask code, which is the scaffolding for our web-based experiments. Specifically, we will detail how the code is organized, what each script does, and how they fit together to create the experimental workflow. 

This section will not explain how Flask itself works in great detail. For good explanations of Flask, please see its [Flask documentation](https://flask.palletsprojects.com/en/1.1.x/), its [quickstart guide](https://flask.palletsprojects.com/en/1.1.x/quickstart/#quickstart), and the [Flask mega-tutorial](https://blog.miguelgrinberg.com/post/the-flask-mega-tutorial-part-xvii-deployment-on-linux).
 
## Code Organization

The following is a high-level overview of the application architecture. Complete experimental data is stored in the _data_ folder, and worker metadata is stored in the _metadata_ folder. The actual application is stored in the _app_ folder. As you can see, the application is comprised of a series of modular python scripts, each with a very particular function.

    ├── app                     <- folder containing the Flask application. 
    │   ├── static              <- contains static content (e.g. jspsych package)
    │   ├── templates           <- contains html templates
    │   
    │   ├── __init__.py         <- main Flask script which runs application
    │   ├── app.ini             <- configuration file
    │   ├── complete.py         <- code for serving experiment completion screen
    │   ├── consent.py          <- code for serving consent form
    │   ├── error.py            <- code for serving error screens
    │   ├── experiment.py       <- code for serving jsPsych experiments
    │   ├── io.py               <- functions for reading/writing data & metadata
    │   ├── utility.py          <- miscellaneous functions
    │   
    ├── data                    <- contains saved behavioral data
    │   
    ├── metadata                <- contains worker metadata
    │   
    ├── requirements.txt        <- required python packages