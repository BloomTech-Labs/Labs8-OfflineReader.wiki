`//// General flow:`
`// Front end (web/ios) generates article object in with url -> sends url to scraper to do its thing -> scraper returns json -> front end defines the rest of the article object json from the respective scraper json and updates the database with the completed article object.`
`//When loading up saved articles, the front end determines which article json to render based on whether its the cards view, or if a specific article is clicked (full view).`

`{`
  `"articles": {`
      `{`
        `"id": 1, `
        `"url": "",`
        `//Everything below is defined once the url is fed to the scraper, and the scraper has returned the respective info`
        `"title": "",`
        `// blurb that displays a small snippet from the article in the card`
        `"blurb": "",`
        `"cover_image": {},`
        `// The saved article content that contains only text and images, all other site content is cleaned out`
        `"saved_html": {},`
      `},`
      `{`
        `"id": 2, `
        `"url": "",`
        `//Everything below is defined once the url is fed to the scraper, and the scraper has returned the respective info`
        `"title": "",`
        `// blurb that displays a small snippet from the article in the card`
        `"blurb": "",`
        `"cover_image": {},`
        `// The saved article content that contains only text and images, all other site content is cleaned out`
        `"saved_html": {},`
      `},`
      `{`
        `"id": 3, `
        `"url": "",`
        `//Everything below is defined once the url is fed to the scraper, and the scraper has returned the respective info`
        `"title": "",`
        `// blurb that displays a small snippet from the article in the card`
        `"blurb": "",`
        `"cover_image": {},`
        `// The saved article content that contains only text and images, all other site content is cleaned out`
        `"saved_html": {},`
      `},`
  `}`
`}`