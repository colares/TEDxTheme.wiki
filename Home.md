# TEDxTheme

This theme has been designed and coded by [The Working Group](http://twg.ca) and [TEDxToronto](http://www.tedxtoronto.com) in the hopes that other TEDx organizations will find this easy to use to promote and manage their own events.

### Requirements
* **PHP 5.4** or greater
* **MySQL 5.0** or greater
* The **mod_rewrite** Apache module
* A recent version of **WordPress**

### Installing

> Assumption: This guide assumes you have a fresh install of WordPress. Without any existing contents.

* A latest and working version (3.9.1) of WordPress installed. 
* Download a copy of the theme from: **TODO**, it will be saved to a file called `tedx.zip` on your computer.
* Upload the theme to WordPress by: `Appearance > Themes > Add New` then select the `tedx.zip` file from your computer.
* Once the theme is uploaded, activate the theme.

### Configuring The Theme

* Go to `Plugins > Add New` to **install and activate** the following list of required plugins:

 - [Required] Advanced Custom Fields (By By Elliot Condon.)
 - [Optional] Wufoo Shortcode Plugin (By Chris Coyier / Wufoo.)
 - [Optional] WP Canvas - Gallery (By Chris Baldelomar.)

* Go to `Pages > Add New` 

 - Page Title: `Home`
 - Page Template: `Homepage` (This is selected from the right hand drop down)
 - Additional fields will appear on the page that will allow you to edit the homepage
 - Fill in each of the desired fields

 Then Save the page.

* Go to `Pages > Add New`

 - Page Title: `Blog`
 
 Then Save the page.

* Go to `Settings > Reading`

 - In the `Front page displays` section, set `Front Page` to `Home` (The page we just created) and `Posts Page` to `Blog` (The page we just created)

* Go to `Settings > Permalinks`
 
 Select `Custom Structure` and use `/blog/%postname%/` as the setting and click Save Changes

* Go to `Appearance > Customize` to customize the theme.

 * There are two Sections `TEDx Event` and `TEDx Social`

 `TEDx Event` 
  * `Logo` is used on the left corner of the site
  * `Promoted Speaker Year` is used to promote the speakers from that year
  * `Promoted Talk Year` is used to promote the talk from that year.
  
  This is because the talks are usually published **After** the event if over, where as speakers are published **Before** the event.

  `TEDx Social`
   * `Twitter Follow Button` is used for a Twitter follow button near the footer of the site, the desired format is `<a href="https://twitter.com/twg" class="twitter-follow-button" data-show-count="false">Follow @twg</a>`

### Custom Post Type

#### Speaker

##### Adding a speaker

1. Start with adding the `Event Year` go to `Admin > Speakers > Event Year`. 

A sample event year could be:

```
Name: 2013
Slug: 2013
Description: The event year for 2013
```




## Talk

## Schedule

## Partner

## Team