In this section we review the Flask code, which is the scaffolding for our web-based experiments. Specifically, we will detail how the code is organized, what each script does, and how they fit together to create the experimental workflow. 

This section will not explain how Flask itself works in great detail. For good explanations of Flask, please see its [Flask documentation](https://flask.palletsprojects.com/en/1.1.x/), its [quickstart guide](https://flask.palletsprojects.com/en/1.1.x/quickstart/#quickstart), and the [Flask mega-tutorial](https://blog.miguelgrinberg.com/post/the-flask-mega-tutorial-part-xvii-deployment-on-linux).
 
## Project Organization

    ├── anxcpt                  <- Project-specific package for running analyses (see below for installation).
    │   
    ├── notebooks               <- Analysis notebooks for the projects. 
    │   ├── CPT_Theory.ipynb    <- Primer on cumulative prospect theory (CPT).
    │   ├── 01_Priors           <- Estimating empirical priors from preexisting data.
    │   ├── 02_Design           <- Task design & power analysis.
    │   ├── 03_Pilot            <- Analysis of pilot data.
    │   
    ├── pregistration           <- Preregristraction files & materials.
    │   
    ├── qualtrics               <- Task code (written for Qualtrics).