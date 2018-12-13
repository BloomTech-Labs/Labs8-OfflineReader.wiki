# Manually Testing The Web Client
- Each section assumes that you have cleanly loaded the webpage and are starting from Home.

## Navigation
1. Before logging in, make sure that browsing to /articles, /settings, and /payment URLs redirect to the Sign In page.
1. Click Sign In, then Login via Facebook on the resulting modal. This should redirect you to the My Pages page.
1. Once signed in, the Sign In link should turn into the Sign Out link. One or the other should show, but not both.
1. Once signed in, make sure you can click the links and go to My Pages, Settings, and Subscribe without it redirecting to the Sign In page.
1. Click Sign Out. This should take you to the signout page.
1. Click on the My Pages, Settings, and Payments links again. Clicking each of these after logout should redirect you to the Sign In page.

## My Pages
1. Click Sign In, then Login via Facebook on the resulting modal. This should redirect you to the My Pages page.
1. Copy/paste an article URL from another site, such as CNN, into the URL input at the top of the page. The placeholder text inside reads "http://...". Then click the Save button.
1. On success, this should generate an article card at the bottom of the list with a preview image, the headline/title of the article, and a link to the articles source.
1. Click on a card. It should bring up a modal containing the full content of the article it was saved from, including the preview image, the date you saved it, and a link to the article source.
1. In the top left corner of the article modal, there is an "X", which when clicked should close the modal and bring you back to the article card list.

## Settings
1. Click Sign In, then Login via Facebook on the resulting modal. This should redirect you to the My Pages page.
1. Click the Settings link, which brings you to the settings page.
1. Change the user details in the input boxes and click Save.
1. Changes should be reflected in the settings after saving.

## Subscribe
1. Click Sign In, then Login via Facebook on the resulting modal. This should redirect you to the My Pages page.
1. Click the Subscribe link, which brings you to the payment page.
1. Fill in the test card data provided by Stripe. Click Confirm Order.
1. Verify that the Subscribe page shows a success message when the test data is entered correctly.
1. Log into the Stripe admin panel and confirm the order was successful for the amount selected on the Subscribe page.
1. Fill in the test card data provided byt Stripe, but make subtle changes, like changing one of the digits for the CC number. This should display a message about the invalid input and not let you actually submit the order.
1. Log in to the Stripe admin panel and confirm the order was *not* successful.

# Manually Testing The API endpoints
- [API endpoint documentation](https://github.com/Lambda-School-Labs/Labs8-OfflineReader/wiki/API-Endpoints)
- The API endpoints can be manually tested by using Postman, Curl, or other tools that allow you to use standard HTTP verbs to send various requests.
- Be sure to test any adjacent endpoints that you make changes to. Examples:
  - When making changes to /api/pages/, be sure to test /auth/rest/user/ and /api/scrape/, as the pages_article table has a foreign key pointing to user_CustomUser and /api/scrape/ relies on /api/pages/ accepting specific properties when submitting a new article.
  - /api/scraper/ relies on the /auth/rest/user/ endpoint to fetch the current user ID, and relies on the properties of the JSON object submitted to /api/pages/ to be structured a specific way.