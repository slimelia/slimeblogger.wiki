# How do I use this thing?!

To run slimeblogger, you *must* first have the required packages. These are listed under [Required Packages](https://github.com/slimelia/slimeblogger#required-packages) in the readme. Please follow the installation instructions provided to you by these packages.  
**NOTE:** This is a Python **3** program. Please make sure you follow the instructions for Python **3**. Some installation guides may tell you to use **pip** if you're on linux. Make sure you get **pip3**, which is for Python **3**.

Once you have the required packages, all you need to do is place your blogpost Markdown files in the ```slimeblogger/build/templates``` directory and execute ```slimeblogger/build/generatePages.py```. Your pages will be generated in the ```slimeblogger/public_html``` folder.

# Markdown formatting

Web blog content is generated from Markdown blog post documents.
All blog posts *MUST* contain a header on the first line.
Headers must follow this format:

`@title Title Goes Here @author author_name_here @date yyyy-mm-dd`

Dates *MUST* be written as yyyy-mm-dd format, using a separator that is **consistent** across **all** markdown blog documents.


# Blog Name Here?

To customise the HTML of your blog, edit the ```slimeblogger/build/templates/site.mustache``` file. You can just edit the title and links, or you can completely rework your index page! Just be sure that you don't delete the mustache tags. Advanced designers may also wish to edit the ```slimeblogger/build/templates/blogpost.mustache``` template. You can also edit the CSS by editing the ```slimeblogger/public_html/style.css``` file.
