**Handlebars**
* provides ability to build semantic templates.
* Handlebar HTML-escapes values returned by a {{expression}}. If you don't want Handlebar to escape a value use "triple-stash" {{{}}}.
* will not escape a handglebars.SafeString
* Block expressions allow on to define helpers that will invoke a section of your template with a different context then the current.
* Block helpers have more functions such as the ability to create else section (used, for instance, by the built-in 'if' helper.
* supports nested paths
* Handlebar helpers can be accessed from any context in a template.
  * use Handlebars.registerHelper method
  * can support literal helpers including numbers, strings, true, false, null, and undefined.
* Handlebars partial allow for code reuse by creating shared templates.
* offers a variety of API.