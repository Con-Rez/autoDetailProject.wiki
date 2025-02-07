# How to update static Google Reviews

This guide will provide the steps for future developers to use to update the static Google reviews. 

## Table of Contents
- [Setup Django](#setup-django)
- [Finding where static Google reviews are](#where-reviews-are)
- [Change Profile Picture of Reviewer](#change-profile-picture)
- [Change Star Rating of Review](#change-star-rating)
- [Change Review Content](#change-review-content)

## Setup Django
1. **Use Django Quick Start Guide**: [Django Quick Start Guide](https://github.com/Con-Rez/autoDetailProject/wiki/Django-Quick-Start-Guide)

2. Please follow the steps listed in the guide to ensure your environment is setup correctly.

## Where Reviews Are
1. Open the project and locate home.html.

2. After finding home.html, you should find near the bottom of the code, a section with the comment "Static Testimonials".

3. Here you can change the static Google Reviews.

## Change Profile Picture
1. In the home.html code and in the static testimonials sections, you should find a line of code like:
```bash
<p class="text-center"><img src="https://lh3.googleusercontent.com/a-/ALV-UjWLIFgUOGfgS7rTQ_0TUUVdF6P26FBv0AtZmgctQrVqtNpQaTVt=w36-h36-p-rp-mo-br100">Katerina</p>
```

2. In your web browser, find a new review you would like to use and open the reviews profile. From there right click on the reviewer's profile picture and click "open image in new tab". You should now have the profile picture opened in a new tab. Copy the url of the tab and paste it here after img src=
```bash
<img src="https://lh3.googleusercontent.com/a-/ALV-UjWLIFgUOGfgS7rTQ_0TUUVdF6P26FBv0AtZmgctQrVqtNpQaTVt=w36-h36-p-rp-mo-br100">Katerina</p>
```

3. Change the name to the new reviewer and you should have now successfully update the review's profile picture.

## Change Star Rating
1. In the home.html code, you should find a lie of code like:
```bash
<p class="text-center text-nowrap">&#11088 &#11088 &#11088 &#11088 &#11088</p>
```

2. This is the star rating the reviewer gave. To update the stars either add or remove an instance of "&#11088" to match the number how stars the reviewer gave.

## Change Review Content
1. In home.html, you should find a line of code like:
```bash
<p class="card-text">The attention to detail was phenomenal. ... <p>
```

2. This contains the actual review that was given. After copying the review text, please copy and paste after "class="card-text">", make sure you have the <p> tag to ensure the paragraph is correct. 