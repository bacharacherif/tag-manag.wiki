Welcome to the tag-manag wiki!
head
<!-- Google Tag Manager -->
<script>(function(w,d,s,l,i){w[l]=w[l]||[];w[l].push({'gtm.start':
new Date().getTime(),event:'gtm.js'});var f=d.getElementsByTagName(s)[0],
j=d.createElement(s),dl=l!='dataLayer'?'&l='+l:'';j.async=true;j.src=
'https://www.googletagmanager.com/gtm.js?id='+i+dl;f.parentNode.insertBefore(j,f);
})(window,document,'script','dataLayer','GTM-P3FJJXM');</script>
<!-- End Google Tag Manager -->
body
<!-- Google Tag Manager (noscript) -->
<noscript><iframe src="https://www.googletagmanager.com/ns.html?id=GTM-P3FJJXM"
height="0" width="0" style="display:none;visibility:hidden"></iframe></noscript>
<!-- End Google Tag Manager (noscript) -->

#pr api
POST https://monitoring.googleapis.com/v3/bexcom/alertPolicies 
{
  "displayName": "SSL certificate expiring soon",
  "conditions": [
    {
      "displayName": "SSL certificate expiring soon",
      "conditionThreshold": {
        "filter": "metric.type=\"monitoring.googleapis.com/uptime_check/time_until_ssl_cert_expires\" AND resource.type=\"uptime_url\"",
        "comparison": "COMPARISON_LT",
        "thresholdValue": 15,
        "duration": "600s",
        "trigger": {
          "count": 1
        },
        "aggregations": [
          {
            "alignmentPeriod": "1200s",
            "perSeriesAligner": "ALIGN_NEXT_OLDER",
            "crossSeriesReducer": "REDUCE_MEAN",
            "groupByFields": [
              "resource.label.*"
            ]
          }
        ]
      }
    }
  ],
  "combiner": "OR",
  "enabled": true,
  "userLabels": {
    "uptime": "ssl_cert_expiration",
    "version": "1"
  },
  "notificationChannels": []
}

ads 


\Dear App Publisher,

We are pleased to announce that following the release of Authorized Digital Sellers specification

(Ads.txt) for desktop and mobile web inventory in September 2017, IAB Tech Lab has now

further extended this specification to the app ecosystem, in order to fight fraud and positively

impact your monetization. Read more about the final app-ads.txt specification in this blog post.

What does this mean for app publishers?

On March 13, 2019 IAB Tech Lab released a final version of Authorized Sellers for Apps

(app-ads.txt). This means that app publishers who adopt can now better control their inventory

in the market, making it harder for bad actors to profit from selling counterfeit inventory across

the app ecosystem.

To note:

The spec aims at defining a standard protocol for obtaining the app developer’s website URL

from an app listing page within an app store, imposing minimal implementation burden for

stores.

It is important to note that IAB cannot enforce any standard, hence the specification includes a

recommended guidance for stores to help facilitate the execution of a transparent and safer

transaction within the app ecosystem.

Each store is highly recommended to comply with this spec. However, in the absence of such

support, the advertising system should retrieve the app developer’s website URL through each

store’s spec

PIA kye
AIzaSyBDbc8Ta_b-ORnF1BKrVG4649IBjtqXd
bexcom sie html

google-site-verification: google328e44962b4403cb.html
