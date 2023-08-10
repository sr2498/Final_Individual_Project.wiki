To implement Google Analytics (GA) in a minimalistic way for your Next.js project based on the directory structure you've provided, follow these steps:

Set Up Google Analytics:

Go to the Google Analytics website and set up a new property for your website if you haven't already.
Obtain the "Measurement ID" (e.g., G-XXXXXXXXXX).
Add the Google Analytics utility:

Create a new file named analytics.js inside the lib directory.
javascript
Copy code
// lib/analytics.js

export const GA_MEASUREMENT_ID = 'G-XXXXXXXXXX'; // replace with your Measurement ID

// log the pageview with their URL
export const pageview = (url) => {
  window.gtag('config', GA_MEASUREMENT_ID, {
    page_path: url,
  });
};

// log specific events happening.
export const event = ({ action, params }) => {
  window.gtag('event', action, params);
};
Modify _app.js:
Update your _app.js in the pages directory to include the Google Analytics script and to call the pageview function every time there's a route change:

javascript
Copy code
// pages/_app.js
import { useEffect } from 'react';
import { useRouter } from 'next/router';
import { GA_MEASUREMENT_ID, pageview } from '../lib/analytics';

function MyApp({ Component, pageProps }) {
  const router = useRouter();

  useEffect(() => {
    const handleRouteChange = (url) => {
      pageview(url);
    };
    // When the component is mounted, subscribe to router changes
    // and log those page views
    router.events.on('routeChangeComplete', handleRouteChange);

    // If the component is unmounted, unsubscribe from the event
    return () => {
      router.events.off('routeChangeComplete', handleRouteChange);
    };
  }, [router.events]);

  return <Component {...pageProps} />;
}

export default MyApp;
Add the Global Site Tag (gtag.js) to your app:
For simplicity, you can add the Global Site Tag directly in your _document.js. If you don't have a _document.js file yet, create one in the pages directory:

javascript
Copy code
// pages/_document.js
import Document, { Html, Head, Main, NextScript } from 'next/document';
import { GA_MEASUREMENT_ID } from '../lib/analytics';

class MyDocument extends Document {
  render() {
    return (
      <Html>
        <Head>
          {/* Global Site Tag (gtag.js) - Google Analytics */}
          {
            GA_MEASUREMENT_ID && (
              <>
                <script async src={`https://www.googletagmanager.com/gtag/js?id=${GA_MEASUREMENT_ID}`}></script>
                <script
                  dangerouslySetInnerHTML={{
                    __html: `
                      window.dataLayer = window.dataLayer || [];
                      function gtag(){dataLayer.push(arguments);}
                      gtag('js', new Date());
                      gtag('config', '${GA_MEASUREMENT_ID}', {
                        page_path: window.location.pathname,
                      });
                    `
                  }}
                />
              </>
            )
          }
        </Head>
        <body>
          <Main />
          <NextScript />
        </body>
      </Html>
    );
  }
}

export default MyDocument;
That's it! With these changes, you should now have a basic Google Analytics integration for your Next.js application. Remember to replace 'G-XXXXXXXXXX' with your actual Measurement ID.