# How can I set timelimit for a page?

For this purpose, you can use a custom page class named `WebTimeOutForwardPage()` in place of a normal `CompositePage()`. This class has the parameter `timeout`, where you can specify the timelimit (in seconds) after which a subject is forwarded to the next page.

