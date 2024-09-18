# How do I use this thing?!

To run slimeblogger, you *must* first have the required packages. These are listed under [Required Packages](https://github.com/slimelia/slimeblogger#required-packages) in the readme. Please follow the installation instructions provided to you by these packages.  

Once you have the required packages, all you need to do is place your blogpost Markdown files in the ```slimeblogger/build/templates``` directory and execute ```slimeblogger/build/generatePages.py```. Your pages will be generated in the ```slimeblogger/public_html``` folder.

# Atom feed
In the `build` directory there is the `config.toml` file. If you put the URL of your blog index here, an Atom feed will be generated. Leave blank to skip Atom feed generation.

You can rename the title of your blog as it will appear in RSS readers in the `config.toml` file. The default is "My Cool Blog". Which is a rubbish title. Change that.

The `atom.xml` file will be placed in the public_html folder. 

# Markdown formatting

Web blog content is generated from Markdown blog post documents.
All blog posts contain a header on the first line.
Headers must follow this format:

`@title Title Goes Here @author author_name_here @date yyyy-mm-dd`

Dates need to be written as yyyy-mm-dd format, using a `-` as a separator. 


# Blog Name Here?

To customise the HTML of your blog, edit the ```slimeblogger/build/templates/site.mustache``` file. You can just edit the title and links, or you can completely rework your index page! Just be sure that you don't delete the mustache tags. Advanced designers may also wish to edit the ```slimeblogger/build/templates/blogpost.mustache``` template. You can also edit the CSS by editing the ```slimeblogger/public_html/style.css``` file.
