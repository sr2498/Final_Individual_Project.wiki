# Setup Google Analytics

to set up Google Analytics for your Node.js application (or any web application for that matter), you'll need to follow these steps:

Sign Up/Log In:

If you don't already have a Google Analytics account, you'll need to create one. Go to the [Google Analytics website](https://analytics.google.com/) and sign up or log in with your Google account.

![Screenshot 2023-08-10 at 7 46 51 AM](https://github.com/sr2498/Final_Individual_Project/assets/134464080/3697d4ad-5656-4728-8401-faba8361769b)


Create a New Property:

Once you're inside your Google Analytics dashboard, you can set up a new "Property" (if you haven’t already). A Property represents your app or website.
Get Your Tracking Code:

During or after creating your property, you'll be provided with a Measurement ID (like G-XXXXXXXXXX). This is what you'll integrate into your Next.js project to enable tracking.
Integrate with Next.js:

As mentioned above, you'll add the necessary Google Analytics code to your Next.js project using the Measurement ID you obtained from the Google Analytics dashboard.
Verify Tracking:

After integrating the tracking code and deploying your app, you can visit your site/app a few times and then go back to the Google Analytics dashboard to see if the visits are being tracked. It might take some time (usually a few hours, but it can be sooner) for data to show up in Google Analytics.
Remember, Google Analytics is a powerful tool that can provide insights into how users interact with your website. It's important to ensure that you're following any relevant privacy laws or guidelines when collecting data about your users. Always inform your users about any tracking mechanisms in place, ideally through a privacy policy or a cookie consent popup.

# Implement Google Analytics

To implement Google Analytics (GA) in a minimalistic way for your Next.js project based on the directory structure you've provided, follow these steps:

## Set Up Google Analytics:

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