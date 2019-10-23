# Claim Review Schema Plugin - Documentation
This document will cover the installation and set up of the Claim Review Plugin for Full Fact and other fact checkers using WordPress.

## WordPress Installation

1. Log into WordPress as a user with administrator privileges
1. Go to your Dashboard 
1. Go to Plugins > Add New
1. Search for “Full Fact - Claim Review Schema”
1. Click “Install Now”
1. Click “Activate”

NB: Your Wordpress site will need to run PHP 7.0 or higher to be able to install this plugin. Learn how to update your PHP here: https://wordpress.org/support/update-php/

## Github Installation
This installation assumes that the plugin is not present on the WordPress.org repository.

1. Download the plugin zip file found here: https://downloads.wordpress.org/plugin/claim-review-schema.zip
1. Log into WordPress as a user with administrator privileges
1. Go to your Dashboard 
1. Go to Plugins > Add New
1. Click Upload Plugin & then “Choose File”
1. Find the zip file which contains the plugin on your system that you downloaded, and click “Install Now”
1. Once installed, click “Activate Plugin”

NB: Your Wordpress site will need to run PHP 7.0 or higher to be able to install this plugin. Learn how to update your PHP here: https://wordpress.org/support/update-php/

## Set up Plugin
Before the plugin will work effectively, it needs to be set up. This can be done as an administrator by going to Settings > Claim Review Schema Settings. You should get a page that looks like this:

![](https://user-images.githubusercontent.com/6059732/67297673-201bf480-f4e2-11e9-942d-9ae0792a2d12.png)

There are two kinds of setting. Here are the instructions for each one. 

### Your Organisation Settings
Your Organisation settings is site wide and only need to be set up once. Organisation settings affect every post, so it’s important to make sure these are correct.

* **Organisation Name**: This is your fact checking organisation’s name, e.g. Teyit
* **Organisation URL**: This is your fact checking organisation’s URL - usually your home page e.g. https://teyit.org/
* **Alternate URL**: An alternate URL to your fact checking organisation’s URL. This could be a social media account or if you are a regional office to another organisation the main office, for example, e.g. https://twitter.com/teyitorg 
* **Max Rating**: This is optional. You can use a numerical scale for fact checking articles. If you choose to use this, this will be the highest (100% true) rating for the scale. Should you wish to disable this, put -1 in this field.
* **Min Rating**: Optional. Similarly this will be the lowest (100% false) rating for the scale. Should you wish to disable this, put -1 in this field.

If you set the Minimum and Maximum Ratings to a number, an extra box is added to the Claim Review form on the individual posts, called “Numeric Rating”. You can see an example of this in the image below. In this instance the rating range is between 1 and 5.

### Display Settings
Display Settings control all posts where the claim review form is displayed. 

In a default WordPress installation Display Settings are used for Posts and Pages, but not media. 

Depending on your existing WordPress plugins and installations, you might have other post types. For example, some blogs have research papers, where the post type might be named ‘Research Papers’. You could choose to add the claim review form to those too. It’s your choice where the box is displayed, as long as the post type is used to review specific claims.

This guide assumes you’re adding it to a “Post”.

## Adding the Claim Review Schema to a Post
Adding the Claim Review Schema to any post is simple. 

Go to any Post (or other post type you selected in the previous step of this guide), and scroll down until you see the “Claim Review Schema” form.

In the new WordPress editor, it will look something like this:

![](https://user-images.githubusercontent.com/6059732/67297676-20b48b00-f4e2-11e9-8b35-11ba4d908ad7.png)

By default, it will show only one Claim Review box with the minimum required fields necessary. You can also choose to add optional fields by pressing “More Fields”. You can add any number of Claim Review boxes depending on how many claims your fact check covers. Add a new one by pressing “Add a New Claim”

Here’s what each field means:-

* **Claim Reviewed** - This is the claim you’re checking. 
* **Claim Date** - The date the claim was made. 
* **Claim Appearance(s)** - A URL for a web document or page where the claim appears, such as a news article, a political party press release, a Facebook post, or a YouTube video of a TV interview. You can list many URLs. If you have the URL where the claim first appeared, please tick “original appearance” too.
* **Claim Author Name** - The person or organisation that made the claim. For viral social media posts without a clear source, use your discretion to show that the claim is viral, for example, ‘Viral social media post’. Take care not to imply that the social media company made the claim e.g. “Facebook”.
* **Claim Assessment** - A short description of how the claim is viewed. Please follow the tips and best practices at https://www.claimreviewproject.com/tips-best-practices for this. A good idea is to start with a short one or two word sentence to rate it, such as ‘Correct’, ‘Wrong’ or ‘Unsubstantiated’.
* **Claim Review Anchor** - If you have multiple claims on one page, you can use page anchors to reference each individual claim on the page. These should be one word (no spaces, or dashes), and don’t start with the hash (#) sign. This will be added by the plugin. If you’re not sure about this, leave blank.
* **Claim Location** - The setting in which the claim was made, e.g. “In an interview with the Wall Street Journal”
* **Claim Author Job Title** - The job title of the person who made the claim, e.g. ‘Deputy Prime Minister’ or ‘General Secretary of the Trades Union Congress’. Leave blank if it is an organisation.
* **Claim Author Image** - An image URL of the person or organisation who made the claim. 
* **Numeric Rating** - A numerical value of the claim. Must be between the minimum and maximum ratings you chose at the Set Up stage.
* **Claim Rating Image** - An image of the claim rating.Must be a URL. This is most applicable for the fact-checkers who use standardized ratings with images. For example, PolitiFact would include a URL to an image of the relevant Truth-o-Meter. 

Once you’ve filled in all the fields, click “Publish”. The schema will be added to your fact check’s code automatically.

You can test whether the schema appears by using Google’s Structured Data tool: https://search.google.com/structured-data/testing-tool/. If set up correctly you should see the “ClaimReview” displayed in the “Detected” side of the screen. Click on it to expand your view and see how the data is structured. Be sure to correct any errors or warnings you see.

![](https://user-images.githubusercontent.com/6059732/67297677-20b48b00-f4e2-11e9-9972-50791cd17060.png)

You can edit your claim review schema by going back into your post, and editing the fields. If it’s being shown incorrectly elsewhere e.g. Google or Facebook, and you’ve corrected it in your post, it may take some time to correct itself on Google or Facebook. It depends on those organisations updating what they have. If you have any problems feel free to reach out to mevan@fullfact.org. 
