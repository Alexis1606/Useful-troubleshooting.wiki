Symptoms:
- When running application on local host styles look ok
- When deploying to IIS the page loads the default template os asp.net MVC

Workaround:
 in the head tag of each view comment
    @*<link rel="stylesheet" type="text/css" href="~/Content/bootstrap.min.css" />*@


