# Reports

CAPQuiz supports a **Report** sub-plugin type.

CAPQuiz report sub-plugins is mainly intended to display custom reports on the quiz data. However, it may also be used to plugin other functionality into the CAPQuiz module.

## Overview
Theses report sub-plugins have the prefix `capquizreport_`, and live inside `mod/capquiz/report`.

A capquiz report plugin just needs to implement one class.

```php
class capquizreport_name_report extends report {
    public function display($capquiz, $cm, $course, $download) {
        // Generate and display the report, or
        // some other functionality.
    }
}
```
The base class is defined in `mod/capquiz/report/report.php` and you just need to implement the display method. This gets called from `mod/capquiz/classes/output/report_renderer.php` after some basic set-up has been done.