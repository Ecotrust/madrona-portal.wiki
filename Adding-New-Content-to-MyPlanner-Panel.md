**For up-to-date info:** please review [the mp-visualize wiki here](https://github.com/Ecotrust/mp-visualize/wiki).

In 2025 efforts began to move this logic away from coding everything in the mp-visualize repo.

In the `survey_module` branch (and hopefully in `main` by the time you read this) there is a setting called `PLANNER_APPS` in `madrona-portal/marco/marco/settings.py`.

1. Ensure your stack overrides the `PLANNER_APPS` setting to include your module name (in `'single quotes'`)
1. Create any of the following views as needed:
   * `get_myplanner_html(request, template=...)`
      * Required
      * Return the rendered, raw HTML to be inserted into the MyPlanner Panel
   * `get_myplanner_js(request)`
      * Return an HTML tag (as a string) to include any javascript (or other static) files required for your HTML
      * Example: 
         ```
         js_tag = '<script src="/static/survey/js/survey_myplanner.js"></script>'
         return js_tag
         ```
   * `get_myplanner_css(request)`