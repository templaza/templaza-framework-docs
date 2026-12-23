---
sidebar_position: 7
---
# Custom Code

The Analytics tracking code is a snippet of JavaScript that collects and sends data to Analytics from a website.

The Analytics tracking code may be directly added directly to the HTML of each page on your site, or indirectly using a tag management system such as Google Tag Manager.

Please go to **Admin > Theme Options > Settings > Custom Code**

![Custom Code](./img/custom-code.avif)

## Custom CSS/JS

For all customization purposes, this framework allows you to load multiple CSS/JS files you customized without altering the template core files.

Add one file per line in **Custom CSS Files** or **Custom JS Files**. Each line must be one of the following:

* A full URL, for example `https://www.yourdomain.com/wp-content/uploads/custom.css`
* A path that starts with `/`, for example `/wp-content/uploads/custom.css`. The path is read from the root of your domain, so if WordPress is installed in a subfolder, include that subfolder: `/blog/wp-content/uploads/custom.css`

:::warning

A file name on its own, such as `styles.css`, does not work. It is treated as a website address and the file is not loaded.

:::

![Custom CSS](./img/custom-css.avif)
