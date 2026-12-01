# dev-echo-1


## User Story:
As a Una student who forgets where my favorite places to eat are, I want to create an app that keeps an inventory of all the places I like to eat, so that I can look at the app to remind myself of my favorite places to eat.


## Narrative
The problem is that I often will forget where my favorite places to eat are and I end up eating a some trash chain restaurant. My app is called Sam's Restaurant Inventory and it stores all the restaurants I want to put in the inventory so I can look at them later to remind me of the restaurants I enjoy. I am the entended user, but this app can be used for other people. The current version displays the home screen with the name of the app, sign in, app description, search bar, and the list of my restaurants. In later versions I would like to have a clear formatted home page with all of the links working. For example, the seach bar is not fully functional so I would later expect to have the search bar working so I can search for restaurant and filter out the search. When I type in "mexican food" all of my favorite mexican restaurants will pop up. Of if I type in "burger places", it would show me my favorite places to get burgers. 

## Simple Test:
Test: Can the user sign in? 
Fail: the user cannot sign in


## Technology stack:

- HTML5 
- CSS3 
- JavaScript 
- jQuery 
- Bootstrap 5 
- Bootstrap Icons 
- Normalize.css 
- Google Fonts 
- Git 
- GitHub 
- GitHub Pages 


## Validation + accessibility
HTML Validation - I checked the HTML structure to make sure the pages are organized correctly and that there are no major HTML errors.


## Attribution 
AI assistance: asked ChatGPT to explain what I needed to do for the technology stacks

## ECHO Deployment

### Application Links

- GitHub Repo: https://github.com/Samhiggins024/dev-echo-1
- GitHub Pages: https://samhiggins024.github.io/dev-echo-1/
- GCP Deployment: https://sam.barrycumbie.com
- GCP External IP: 104.154.202.72
- [SSH Verification Issue #1](https://github.com/Samhiggins024/dev-echo-1/issues/1)

### Deployment Summary

This application is deployed to a Google Cloud Compute Engine VM running Debian Linux and Nginx.

The application is cloned from GitHub into ~/app and its files are copied into /var/www/html for Nginx to serve.

### Linux Commands

- `git clone` clones the GitHub repository onto the VM.
- `sudo cp -a` copies application files to the Nginx document root.
- `curl -I` tests the web server's HTTP response headers.

## SSH Access Verification

I successfully connected to my GCP VM from my local computer using SSH key authentication.

Both my public SSH key and the instructor's student-key.pub are authorized through GCP VM metadata.

- [SSH Verification Issue #1](https://github.com/Samhiggins024/dev-echo-1/issues/1)
