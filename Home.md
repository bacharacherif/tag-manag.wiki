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





PIA kye
AIzaSyBDbc8Ta_b-ORnF1BKrVG4649IBjtqXd
bexcom sie html

google-site-verification: google328e44962b4403cb.html
