If a course is connected to a LMS and spoor is enabled, Adapt can restore user-answers and assessments. See below how this can be achieved.
## Prerequisites
[Spoor](https://github.com/adaptlearning/adapt-contrib-spoor) must be installed and enabled.
The course must be connected to a LMS. To test LMS specific behaviour locally during development, you can also use *scorm_test_harness.html*.

## Usage

### Configuration
In *config.json* in the settings for `_spoor`, `_shouldStoreResponses` must be set to true.
In your configuration of assessment make sure to set `_isResetOnRevisit` to false.

### Behaviour
With the above settings, the behavior of assessment is the following:

Exit the course **without completing** the assessment. On revisit, the submitted questions are restored so the learners progress in the assessment is not lost.  

Exit the course, **assessment completed** but **failed**. On revisit, the **assessment** is always **reset**.   

Exit the course, **assessment completed** and **passed**. On revisit, the **assessment** is **restored** with the learners answers.   
