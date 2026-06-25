[Herold Business Details Scraper](https://apify.com/ecomscrape/herold-business-details-scraper?fpr=data)

# Contact

If you encounter any issues or need to exchange information, please feel free to contact us through the following link:

[My profile](https://apify.com/ecomscrape)

# Introduction (English version)

## Herold.at Business Details Scraper - Advanced Business Data Extraction Tool

Looking for the ultimate solution to **extract business data** from Herold website efficiently? **Herold.at Business Details Scraper** is the perfect tool designed for your success!

### Key Features & Capabilities

- **Automated Data Extraction** - Extract comprehensive business details from Herold with just a few clicks
- **Multi-Format Export** - Support for JSON, CSV, Excel, and various structured data formats
- **Seamless Integration** - Direct connection to your applications and existing systems
- **Custom Report Generation** - Create professional reports tailored to your specific requirements

### Outstanding Benefits

- **Time-Saving Automation**: 100% automated business data collection process
- **High Accuracy Rate**: Ensures structured and standardized data output
- **Scalable Performance**: Process thousands of business records simultaneously
- **User-Friendly Interface**: Easy to use for beginners and professionals alike

### Why Choose Our Business Scraper?

Transform your **data collection workflow** with our advanced scraping technology. Whether you're building lead databases, conducting market research, or populating CRM systems, our tool delivers reliable results every time.

**Start Your Data Extraction Journey Today** - Herold.at Business Details Scraper makes business data collection simpler and more efficient than ever before!

Herold.at Business Details Scraper allows you to collect detailed business information including:

- ID
- URL
- Name
- Breadcrumb
- Aggregate Rating
- Address
- Logo
- Image
- Has Offer Catalog
- Geo
- Reviews
- Opening Hours Specification
- Founding Date
- Telephone
- Email
- Website
- Further Contact Options
- Company Details
- Industries
- Photo And Video
- Description
- Payment Accepted

## Input & Output

To start collecting Herold business data, simply fill out the input form. Herold.at Business Details Scraper recognizes the following input parameters:

- **URLs** - Links to business information pages. You can paste URLs one at a time or use the Bulk Edit section to add a prepared list.
- **Limit the number of retries** - Maximum number of retries for each URL when collecting data when an unexpected error occurs.
- **Proxy configuration** - Add a proxy to ensure that during the data collection process, you are not detected as a bot.

#### Collect business data from business information pages

Example url 1: [https://www.herold.at/gelbe-seiten/wieselburg/2RWLZ/ahrens-schornsteintechnik-gesmbh/](https://www.herold.at/gelbe-seiten/wieselburg/2RWLZ/ahrens-schornsteintechnik-gesmbh/)

Example url 2: [https://www.herold.at/gelbe-seiten/telfs/GFVLB/kouzina-griechisches-restaurant-stergiou-und-thoma-og/](https://www.herold.at/gelbe-seiten/telfs/GFVLB/kouzina-griechisches-restaurant-stergiou-und-thoma-og/)

Example url 3: [https://www.herold.at/gelbe-seiten/innsbruck/K4Ckx/griechische-taverne/](https://www.herold.at/gelbe-seiten/innsbruck/K4Ckx/griechische-taverne/)

Example Screenshot of business information page:

![](https://images.apifyusercontent.com/uUm_wEYX335mIYBNhXGdvUoDs9mOoX1uxcQC8NyNPTE/w:1800/cb:1/aHR0cHM6Ly9pLmliYi5jby8zbUptckQxMy9TY3JlZW5zaG90LWZyb20tMjAyNS0wNi0yNS0yMi01OS0zMS5wbmc.webp)

**Input:**

```
{
  "max_retries_per_url": 2, // Maximum waiting time when accessing the links you provided.
  "proxy": { // Add a proxy to ensure that during the data collection process, you are not detected as a bot.
    "useApifyProxy": true,
    "apifyProxyGroups": [
      "RESIDENTIAL" 
    ],
    "apifyProxyCountry": "SG" // You should choose an Country that coincides with the Country you want to collect data from
  },
  "urls": [ // Links to business information pages.
    "https://www.herold.at/gelbe-seiten/wieselburg/2RWLZ/ahrens-schornsteintechnik-gesmbh/",
    "https://www.herold.at/gelbe-seiten/telfs/GFVLB/kouzina-griechisches-restaurant-stergiou-und-thoma-og/",
    "https://www.herold.at/gelbe-seiten/innsbruck/K4Ckx/griechische-taverne/"
  ]
}
```

**Output:**

You get the output from the Herold.at Business Details Scraper stored in a tab. The following is an example of the Information Fields collected after running the Actor.

```
[ // List of business information
  {
    "id": "https://www.herold.at/gelbe-seiten/wieselburg/2RWLZ/ahrens-schornsteintechnik-gesmbh/",
    "url": "https://www.herold.at/gelbe-seiten/wieselburg/2RWLZ/ahrens-schornsteintechnik-gesmbh/",
    "name": "Ahrens Schornsteintechnik GesmbH",
    "breadcrumb": [
      {
        "url": "https://www.herold.at/gelbe-seiten/kamin--u-schornsteinbau/",
        "name": "Kamin- u Schornsteinbau"
      },
      {
        "url": "https://www.herold.at/gelbe-seiten/nieder%C3%B6sterreich/kamin--u-schornsteinbau/",
        "name": "Niederösterreich"
      },
      {
        "url": "https://www.herold.at/gelbe-seiten/scheibbs/kamin--u-schornsteinbau/",
        "name": "Scheibbs"
      },
      {
        "url": "https://www.herold.at/gelbe-seiten/SqMG5_wieselburg/kamin--u-schornsteinbau/",
        "name": "Wieselburg"
      },
      {
        "url": "https://www.herold.at/gelbe-seiten/3250/kamin--u-schornsteinbau/",
        "name": "3250"
      }
    ],
    "aggregate_rating": null,
    "address": {
      "text": "Teichweg 4 3250 Wieselburg Scheibbs Niederösterreich",
      "address_country": "AT",
      "street_address": "Teichweg 4",
      "postal_code": "3250",
      "address_region": "Wieselburg"
    },
    "logo": "https://a.mktgcdn.com/p/AmFDw8LupFsWI6Mrq3r4Xx8VOmHliQMqClFwWYy1b5o/472x472.jpg",
    "image": "https://a.mktgcdn.com/p/AmFDw8LupFsWI6Mrq3r4Xx8VOmHliQMqClFwWYy1b5o/472x472.jpg",
    "has_offer_catalog": [
      {
        "name": "Leistungen",
        "values": [
          "Energieberatung",
          "Ersatzteildienst",
          "Rauchrohranfertigung"
        ]
      },
      {
        "name": "Zubehör",
        "values": [
          "Schornsteinabdeckungen",
          "Schornsteinbögen",
          "Schornsteinrohre",
          "Schornsteinverlängerungen"
        ]
      }
    ],
    "geo": {
      "longitude": "15.148398",
      "latitude": "48.126137"
    },
    "reviews": [],
    "opening_hours_specification": [
      {
        "day": "MONDAY",
        "open_hours": "07:00-12:00"
      },
      {
        "day": "TUESDAY",
        "open_hours": "07:00-12:00"
      },
      {
        "day": "WEDNESDAY",
        "open_hours": "07:00-12:00"
      },
      {
        "day": "THURSDAY",
        "open_hours": "07:00-12:00"
      },
      {
        "day": "FRIDAY",
        "open_hours": "07:00-12:00"
      },
      {
        "day": "SATURDAY",
        "open_hours": "geschlossen"
      },
      {
        "day": "SUNDAY",
        "open_hours": "geschlossen"
      }
    ],
    "founding_date": "1975",
    "telephone": "+43 7416 52966",
    "email": "office@ahrens.at",
    "website": null,
    "further_contact_options": [
      {
        "link": "https://www.ahrens.at",
        "label": "https://www.ahrens.at"
      },
      {
        "link": "https://www.facebook.com/ahrens.at/",
        "label": "Facebook"
      },
      {
        "link": "https://www.youtube.com/watch?v=MTaS3AIIULA",
        "label": "Youtube"
      }
    ],
    "company_details": [
      {
        "text": "",
        "label": ""
      },
      {
        "text": "Firmenbuchnummer",
        "label": "Firmenbuchnummer"
      },
      {
        "text": "Bonitätsauskunft",
        "label": "Bonitätsauskunft"
      },
      {
        "text": "Mitarbeiter",
        "label": "Mitarbeiter"
      },
      {
        "text": "Weitere Infos",
        "label": "Weitere Infos"
      },
      {
        "text": "Parkmöglichkeit",
        "label": "Parkmöglichkeit"
      }
    ],
    "industries": [
      {
        "link": "https://www.herold.at/gelbe-seiten/kaminsanierungen-u--ausschleifereien/",
        "label": "Kaminsanierungen u -ausschleifereien"
      },
      {
        "link": "https://www.herold.at/gelbe-seiten/kamin--u-schornsteinbau/",
        "label": "Kamin- u Schornsteinbau"
      },
      {
        "link": "https://www.herold.at/gelbe-seiten/rauchfangsanierungen-u--ausschleifungen/",
        "label": "Rauchfangsanierungen u -ausschleifungen"
      },
      {
        "link": "https://www.herold.at/gelbe-seiten/schornsteine/",
        "label": "Schornsteine"
      },
      {
        "link": "https://www.herold.at/gelbe-seiten/rauchf%C3%A4nge/",
        "label": "Rauchfänge"
      }
    ],
    "photo_and_video": [
      [
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2F9S-ZLTkfPbAODj44cq3njHT_aYBhjA2RTIGaeYumGGs%2F370x265.jpg&format=webp&width=320 320w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2F9S-ZLTkfPbAODj44cq3njHT_aYBhjA2RTIGaeYumGGs%2F370x265.jpg&format=webp&width=640 640w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2F9S-ZLTkfPbAODj44cq3njHT_aYBhjA2RTIGaeYumGGs%2F370x265.jpg&format=webp&width=960 960w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2F9S-ZLTkfPbAODj44cq3njHT_aYBhjA2RTIGaeYumGGs%2F370x265.jpg&format=webp&width=1280 1280w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2F9S-ZLTkfPbAODj44cq3njHT_aYBhjA2RTIGaeYumGGs%2F370x265.jpg&format=webp&width=1600 1600w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2F9S-ZLTkfPbAODj44cq3njHT_aYBhjA2RTIGaeYumGGs%2F370x265.jpg&format=webp&width=1920 1920w"
      ],
      [
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2F9S-ZLTkfPbAODj44cq3njHT_aYBhjA2RTIGaeYumGGs%2F370x265.jpg&format=jpg&width=320 320w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2F9S-ZLTkfPbAODj44cq3njHT_aYBhjA2RTIGaeYumGGs%2F370x265.jpg&format=jpg&width=640 640w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2F9S-ZLTkfPbAODj44cq3njHT_aYBhjA2RTIGaeYumGGs%2F370x265.jpg&format=jpg&width=960 960w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2F9S-ZLTkfPbAODj44cq3njHT_aYBhjA2RTIGaeYumGGs%2F370x265.jpg&format=jpg&width=1280 1280w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2F9S-ZLTkfPbAODj44cq3njHT_aYBhjA2RTIGaeYumGGs%2F370x265.jpg&format=jpg&width=1600 1600w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2F9S-ZLTkfPbAODj44cq3njHT_aYBhjA2RTIGaeYumGGs%2F370x265.jpg&format=jpg&width=1920 1920w"
      ],
      [
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FDYOKyHzuw7r2zRw6VI8yLzkDDpR7qDfaWyQ2cXAHSo4%2F1620x1080.jpg&format=webp&width=320 320w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FDYOKyHzuw7r2zRw6VI8yLzkDDpR7qDfaWyQ2cXAHSo4%2F1620x1080.jpg&format=webp&width=640 640w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FDYOKyHzuw7r2zRw6VI8yLzkDDpR7qDfaWyQ2cXAHSo4%2F1620x1080.jpg&format=webp&width=960 960w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FDYOKyHzuw7r2zRw6VI8yLzkDDpR7qDfaWyQ2cXAHSo4%2F1620x1080.jpg&format=webp&width=1280 1280w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FDYOKyHzuw7r2zRw6VI8yLzkDDpR7qDfaWyQ2cXAHSo4%2F1620x1080.jpg&format=webp&width=1600 1600w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FDYOKyHzuw7r2zRw6VI8yLzkDDpR7qDfaWyQ2cXAHSo4%2F1620x1080.jpg&format=webp&width=1920 1920w"
      ],
      [
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FDYOKyHzuw7r2zRw6VI8yLzkDDpR7qDfaWyQ2cXAHSo4%2F1620x1080.jpg&format=jpg&width=320 320w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FDYOKyHzuw7r2zRw6VI8yLzkDDpR7qDfaWyQ2cXAHSo4%2F1620x1080.jpg&format=jpg&width=640 640w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FDYOKyHzuw7r2zRw6VI8yLzkDDpR7qDfaWyQ2cXAHSo4%2F1620x1080.jpg&format=jpg&width=960 960w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FDYOKyHzuw7r2zRw6VI8yLzkDDpR7qDfaWyQ2cXAHSo4%2F1620x1080.jpg&format=jpg&width=1280 1280w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FDYOKyHzuw7r2zRw6VI8yLzkDDpR7qDfaWyQ2cXAHSo4%2F1620x1080.jpg&format=jpg&width=1600 1600w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FDYOKyHzuw7r2zRw6VI8yLzkDDpR7qDfaWyQ2cXAHSo4%2F1620x1080.jpg&format=jpg&width=1920 1920w"
      ],
      [
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FJYBKU5GEBp7IVKfc-GYP2BN5HExnuSrvGz7bLVOKSlI%2F1620x1080.jpg&format=webp&width=320 320w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FJYBKU5GEBp7IVKfc-GYP2BN5HExnuSrvGz7bLVOKSlI%2F1620x1080.jpg&format=webp&width=640 640w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FJYBKU5GEBp7IVKfc-GYP2BN5HExnuSrvGz7bLVOKSlI%2F1620x1080.jpg&format=webp&width=960 960w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FJYBKU5GEBp7IVKfc-GYP2BN5HExnuSrvGz7bLVOKSlI%2F1620x1080.jpg&format=webp&width=1280 1280w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FJYBKU5GEBp7IVKfc-GYP2BN5HExnuSrvGz7bLVOKSlI%2F1620x1080.jpg&format=webp&width=1600 1600w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FJYBKU5GEBp7IVKfc-GYP2BN5HExnuSrvGz7bLVOKSlI%2F1620x1080.jpg&format=webp&width=1920 1920w"
      ],
      [
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FJYBKU5GEBp7IVKfc-GYP2BN5HExnuSrvGz7bLVOKSlI%2F1620x1080.jpg&format=jpg&width=320 320w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FJYBKU5GEBp7IVKfc-GYP2BN5HExnuSrvGz7bLVOKSlI%2F1620x1080.jpg&format=jpg&width=640 640w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FJYBKU5GEBp7IVKfc-GYP2BN5HExnuSrvGz7bLVOKSlI%2F1620x1080.jpg&format=jpg&width=960 960w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FJYBKU5GEBp7IVKfc-GYP2BN5HExnuSrvGz7bLVOKSlI%2F1620x1080.jpg&format=jpg&width=1280 1280w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FJYBKU5GEBp7IVKfc-GYP2BN5HExnuSrvGz7bLVOKSlI%2F1620x1080.jpg&format=jpg&width=1600 1600w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FJYBKU5GEBp7IVKfc-GYP2BN5HExnuSrvGz7bLVOKSlI%2F1620x1080.jpg&format=jpg&width=1920 1920w"
      ],
      [
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FK8llHmzuD7CEtBt7k8DrESIjUj450ApyyBxy7mLmlEg%2F720x1080.jpg&format=webp&width=320 320w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FK8llHmzuD7CEtBt7k8DrESIjUj450ApyyBxy7mLmlEg%2F720x1080.jpg&format=webp&width=640 640w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FK8llHmzuD7CEtBt7k8DrESIjUj450ApyyBxy7mLmlEg%2F720x1080.jpg&format=webp&width=960 960w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FK8llHmzuD7CEtBt7k8DrESIjUj450ApyyBxy7mLmlEg%2F720x1080.jpg&format=webp&width=1280 1280w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FK8llHmzuD7CEtBt7k8DrESIjUj450ApyyBxy7mLmlEg%2F720x1080.jpg&format=webp&width=1600 1600w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FK8llHmzuD7CEtBt7k8DrESIjUj450ApyyBxy7mLmlEg%2F720x1080.jpg&format=webp&width=1920 1920w"
      ],
      [
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FK8llHmzuD7CEtBt7k8DrESIjUj450ApyyBxy7mLmlEg%2F720x1080.jpg&format=jpg&width=320 320w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FK8llHmzuD7CEtBt7k8DrESIjUj450ApyyBxy7mLmlEg%2F720x1080.jpg&format=jpg&width=640 640w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FK8llHmzuD7CEtBt7k8DrESIjUj450ApyyBxy7mLmlEg%2F720x1080.jpg&format=jpg&width=960 960w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FK8llHmzuD7CEtBt7k8DrESIjUj450ApyyBxy7mLmlEg%2F720x1080.jpg&format=jpg&width=1280 1280w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FK8llHmzuD7CEtBt7k8DrESIjUj450ApyyBxy7mLmlEg%2F720x1080.jpg&format=jpg&width=1600 1600w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FK8llHmzuD7CEtBt7k8DrESIjUj450ApyyBxy7mLmlEg%2F720x1080.jpg&format=jpg&width=1920 1920w"
      ],
      [
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FKX5iHXljDAG47fxKho-DdbLxqii9-fx3jBtLDnQMmO0%2F1620x1080.jpg&format=webp&width=320 320w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FKX5iHXljDAG47fxKho-DdbLxqii9-fx3jBtLDnQMmO0%2F1620x1080.jpg&format=webp&width=640 640w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FKX5iHXljDAG47fxKho-DdbLxqii9-fx3jBtLDnQMmO0%2F1620x1080.jpg&format=webp&width=960 960w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FKX5iHXljDAG47fxKho-DdbLxqii9-fx3jBtLDnQMmO0%2F1620x1080.jpg&format=webp&width=1280 1280w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FKX5iHXljDAG47fxKho-DdbLxqii9-fx3jBtLDnQMmO0%2F1620x1080.jpg&format=webp&width=1600 1600w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FKX5iHXljDAG47fxKho-DdbLxqii9-fx3jBtLDnQMmO0%2F1620x1080.jpg&format=webp&width=1920 1920w"
      ],
      [
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FKX5iHXljDAG47fxKho-DdbLxqii9-fx3jBtLDnQMmO0%2F1620x1080.jpg&format=jpg&width=320 320w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FKX5iHXljDAG47fxKho-DdbLxqii9-fx3jBtLDnQMmO0%2F1620x1080.jpg&format=jpg&width=640 640w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FKX5iHXljDAG47fxKho-DdbLxqii9-fx3jBtLDnQMmO0%2F1620x1080.jpg&format=jpg&width=960 960w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FKX5iHXljDAG47fxKho-DdbLxqii9-fx3jBtLDnQMmO0%2F1620x1080.jpg&format=jpg&width=1280 1280w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FKX5iHXljDAG47fxKho-DdbLxqii9-fx3jBtLDnQMmO0%2F1620x1080.jpg&format=jpg&width=1600 1600w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FKX5iHXljDAG47fxKho-DdbLxqii9-fx3jBtLDnQMmO0%2F1620x1080.jpg&format=jpg&width=1920 1920w"
      ],
      [
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FNyFmbrVK2YzdKTyFpihCXmSnyUUTNlIUG4AoN4iuGzc%2F1620x1080.jpg&format=webp&width=320 320w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FNyFmbrVK2YzdKTyFpihCXmSnyUUTNlIUG4AoN4iuGzc%2F1620x1080.jpg&format=webp&width=640 640w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FNyFmbrVK2YzdKTyFpihCXmSnyUUTNlIUG4AoN4iuGzc%2F1620x1080.jpg&format=webp&width=960 960w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FNyFmbrVK2YzdKTyFpihCXmSnyUUTNlIUG4AoN4iuGzc%2F1620x1080.jpg&format=webp&width=1280 1280w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FNyFmbrVK2YzdKTyFpihCXmSnyUUTNlIUG4AoN4iuGzc%2F1620x1080.jpg&format=webp&width=1600 1600w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FNyFmbrVK2YzdKTyFpihCXmSnyUUTNlIUG4AoN4iuGzc%2F1620x1080.jpg&format=webp&width=1920 1920w"
      ],
      [
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FNyFmbrVK2YzdKTyFpihCXmSnyUUTNlIUG4AoN4iuGzc%2F1620x1080.jpg&format=jpg&width=320 320w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FNyFmbrVK2YzdKTyFpihCXmSnyUUTNlIUG4AoN4iuGzc%2F1620x1080.jpg&format=jpg&width=640 640w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FNyFmbrVK2YzdKTyFpihCXmSnyUUTNlIUG4AoN4iuGzc%2F1620x1080.jpg&format=jpg&width=960 960w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FNyFmbrVK2YzdKTyFpihCXmSnyUUTNlIUG4AoN4iuGzc%2F1620x1080.jpg&format=jpg&width=1280 1280w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FNyFmbrVK2YzdKTyFpihCXmSnyUUTNlIUG4AoN4iuGzc%2F1620x1080.jpg&format=jpg&width=1600 1600w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FNyFmbrVK2YzdKTyFpihCXmSnyUUTNlIUG4AoN4iuGzc%2F1620x1080.jpg&format=jpg&width=1920 1920w"
      ],
      [
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FZtH609iPoTEqATnOTPAarsqW7eOpN_YY64uiXfUD4zo%2F720x1080.jpg&format=webp&width=320 320w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FZtH609iPoTEqATnOTPAarsqW7eOpN_YY64uiXfUD4zo%2F720x1080.jpg&format=webp&width=640 640w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FZtH609iPoTEqATnOTPAarsqW7eOpN_YY64uiXfUD4zo%2F720x1080.jpg&format=webp&width=960 960w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FZtH609iPoTEqATnOTPAarsqW7eOpN_YY64uiXfUD4zo%2F720x1080.jpg&format=webp&width=1280 1280w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FZtH609iPoTEqATnOTPAarsqW7eOpN_YY64uiXfUD4zo%2F720x1080.jpg&format=webp&width=1600 1600w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FZtH609iPoTEqATnOTPAarsqW7eOpN_YY64uiXfUD4zo%2F720x1080.jpg&format=webp&width=1920 1920w"
      ],
      [
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FZtH609iPoTEqATnOTPAarsqW7eOpN_YY64uiXfUD4zo%2F720x1080.jpg&format=jpg&width=320 320w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FZtH609iPoTEqATnOTPAarsqW7eOpN_YY64uiXfUD4zo%2F720x1080.jpg&format=jpg&width=640 640w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FZtH609iPoTEqATnOTPAarsqW7eOpN_YY64uiXfUD4zo%2F720x1080.jpg&format=jpg&width=960 960w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FZtH609iPoTEqATnOTPAarsqW7eOpN_YY64uiXfUD4zo%2F720x1080.jpg&format=jpg&width=1280 1280w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FZtH609iPoTEqATnOTPAarsqW7eOpN_YY64uiXfUD4zo%2F720x1080.jpg&format=jpg&width=1600 1600w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FZtH609iPoTEqATnOTPAarsqW7eOpN_YY64uiXfUD4zo%2F720x1080.jpg&format=jpg&width=1920 1920w"
      ],
      [
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F3%2F6%2F8%2F6329863.jpg&format=webp&width=320 320w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F3%2F6%2F8%2F6329863.jpg&format=webp&width=640 640w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F3%2F6%2F8%2F6329863.jpg&format=webp&width=960 960w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F3%2F6%2F8%2F6329863.jpg&format=webp&width=1280 1280w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F3%2F6%2F8%2F6329863.jpg&format=webp&width=1600 1600w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F3%2F6%2F8%2F6329863.jpg&format=webp&width=1920 1920w"
      ],
      [
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F3%2F6%2F8%2F6329863.jpg&format=jpg&width=320 320w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F3%2F6%2F8%2F6329863.jpg&format=jpg&width=640 640w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F3%2F6%2F8%2F6329863.jpg&format=jpg&width=960 960w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F3%2F6%2F8%2F6329863.jpg&format=jpg&width=1280 1280w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F3%2F6%2F8%2F6329863.jpg&format=jpg&width=1600 1600w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F3%2F6%2F8%2F6329863.jpg&format=jpg&width=1920 1920w"
      ],
      [
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F7%2F7%2F8%2F6329877.jpg&format=webp&width=320 320w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F7%2F7%2F8%2F6329877.jpg&format=webp&width=640 640w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F7%2F7%2F8%2F6329877.jpg&format=webp&width=960 960w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F7%2F7%2F8%2F6329877.jpg&format=webp&width=1280 1280w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F7%2F7%2F8%2F6329877.jpg&format=webp&width=1600 1600w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F7%2F7%2F8%2F6329877.jpg&format=webp&width=1920 1920w"
      ],
      [
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F7%2F7%2F8%2F6329877.jpg&format=jpg&width=320 320w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F7%2F7%2F8%2F6329877.jpg&format=jpg&width=640 640w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F7%2F7%2F8%2F6329877.jpg&format=jpg&width=960 960w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F7%2F7%2F8%2F6329877.jpg&format=jpg&width=1280 1280w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F7%2F7%2F8%2F6329877.jpg&format=jpg&width=1600 1600w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F7%2F7%2F8%2F6329877.jpg&format=jpg&width=1920 1920w"
      ],
      [
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F1%2F8%2F8%2F6329881.jpg&format=webp&width=320 320w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F1%2F8%2F8%2F6329881.jpg&format=webp&width=640 640w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F1%2F8%2F8%2F6329881.jpg&format=webp&width=960 960w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F1%2F8%2F8%2F6329881.jpg&format=webp&width=1280 1280w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F1%2F8%2F8%2F6329881.jpg&format=webp&width=1600 1600w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F1%2F8%2F8%2F6329881.jpg&format=webp&width=1920 1920w"
      ],
      [
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F1%2F8%2F8%2F6329881.jpg&format=jpg&width=320 320w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F1%2F8%2F8%2F6329881.jpg&format=jpg&width=640 640w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F1%2F8%2F8%2F6329881.jpg&format=jpg&width=960 960w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F1%2F8%2F8%2F6329881.jpg&format=jpg&width=1280 1280w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F1%2F8%2F8%2F6329881.jpg&format=jpg&width=1600 1600w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F1%2F8%2F8%2F6329881.jpg&format=jpg&width=1920 1920w"
      ],
      [
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F5%2F8%2F8%2F6329885.jpg&format=webp&width=320 320w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F5%2F8%2F8%2F6329885.jpg&format=webp&width=640 640w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F5%2F8%2F8%2F6329885.jpg&format=webp&width=960 960w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F5%2F8%2F8%2F6329885.jpg&format=webp&width=1280 1280w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F5%2F8%2F8%2F6329885.jpg&format=webp&width=1600 1600w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F5%2F8%2F8%2F6329885.jpg&format=webp&width=1920 1920w"
      ],
      [
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F5%2F8%2F8%2F6329885.jpg&format=jpg&width=320 320w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F5%2F8%2F8%2F6329885.jpg&format=jpg&width=640 640w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F5%2F8%2F8%2F6329885.jpg&format=jpg&width=960 960w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F5%2F8%2F8%2F6329885.jpg&format=jpg&width=1280 1280w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F5%2F8%2F8%2F6329885.jpg&format=jpg&width=1600 1600w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F5%2F8%2F8%2F6329885.jpg&format=jpg&width=1920 1920w"
      ],
      [
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F0%2F9%2F8%2F6329890.jpg&format=webp&width=320 320w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F0%2F9%2F8%2F6329890.jpg&format=webp&width=640 640w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F0%2F9%2F8%2F6329890.jpg&format=webp&width=960 960w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F0%2F9%2F8%2F6329890.jpg&format=webp&width=1280 1280w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F0%2F9%2F8%2F6329890.jpg&format=webp&width=1600 1600w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F0%2F9%2F8%2F6329890.jpg&format=webp&width=1920 1920w"
      ],
      [
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F0%2F9%2F8%2F6329890.jpg&format=jpg&width=320 320w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F0%2F9%2F8%2F6329890.jpg&format=jpg&width=640 640w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F0%2F9%2F8%2F6329890.jpg&format=jpg&width=960 960w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F0%2F9%2F8%2F6329890.jpg&format=jpg&width=1280 1280w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F0%2F9%2F8%2F6329890.jpg&format=jpg&width=1600 1600w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F0%2F9%2F8%2F6329890.jpg&format=jpg&width=1920 1920w"
      ],
      [
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F1%2F9%2F8%2F6329891.jpg&format=webp&width=320 320w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F1%2F9%2F8%2F6329891.jpg&format=webp&width=640 640w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F1%2F9%2F8%2F6329891.jpg&format=webp&width=960 960w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F1%2F9%2F8%2F6329891.jpg&format=webp&width=1280 1280w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F1%2F9%2F8%2F6329891.jpg&format=webp&width=1600 1600w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F1%2F9%2F8%2F6329891.jpg&format=webp&width=1920 1920w"
      ],
      [
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F1%2F9%2F8%2F6329891.jpg&format=jpg&width=320 320w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F1%2F9%2F8%2F6329891.jpg&format=jpg&width=640 640w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F1%2F9%2F8%2F6329891.jpg&format=jpg&width=960 960w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F1%2F9%2F8%2F6329891.jpg&format=jpg&width=1280 1280w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F1%2F9%2F8%2F6329891.jpg&format=jpg&width=1600 1600w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F1%2F9%2F8%2F6329891.jpg&format=jpg&width=1920 1920w"
      ],
      [
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F7%2F9%2F8%2F6329897.jpg&format=webp&width=320 320w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F7%2F9%2F8%2F6329897.jpg&format=webp&width=640 640w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F7%2F9%2F8%2F6329897.jpg&format=webp&width=960 960w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F7%2F9%2F8%2F6329897.jpg&format=webp&width=1280 1280w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F7%2F9%2F8%2F6329897.jpg&format=webp&width=1600 1600w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F7%2F9%2F8%2F6329897.jpg&format=webp&width=1920 1920w"
      ],
      [
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F7%2F9%2F8%2F6329897.jpg&format=jpg&width=320 320w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F7%2F9%2F8%2F6329897.jpg&format=jpg&width=640 640w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F7%2F9%2F8%2F6329897.jpg&format=jpg&width=960 960w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F7%2F9%2F8%2F6329897.jpg&format=jpg&width=1280 1280w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F7%2F9%2F8%2F6329897.jpg&format=jpg&width=1600 1600w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F7%2F9%2F8%2F6329897.jpg&format=jpg&width=1920 1920w"
      ],
      [
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2F9S-ZLTkfPbAODj44cq3njHT_aYBhjA2RTIGaeYumGGs%2F370x265.jpg&format=webp&width=320 320w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2F9S-ZLTkfPbAODj44cq3njHT_aYBhjA2RTIGaeYumGGs%2F370x265.jpg&format=webp&width=640 640w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2F9S-ZLTkfPbAODj44cq3njHT_aYBhjA2RTIGaeYumGGs%2F370x265.jpg&format=webp&width=960 960w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2F9S-ZLTkfPbAODj44cq3njHT_aYBhjA2RTIGaeYumGGs%2F370x265.jpg&format=webp&width=1280 1280w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2F9S-ZLTkfPbAODj44cq3njHT_aYBhjA2RTIGaeYumGGs%2F370x265.jpg&format=webp&width=1600 1600w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2F9S-ZLTkfPbAODj44cq3njHT_aYBhjA2RTIGaeYumGGs%2F370x265.jpg&format=webp&width=1920 1920w"
      ],
      [
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2F9S-ZLTkfPbAODj44cq3njHT_aYBhjA2RTIGaeYumGGs%2F370x265.jpg&format=jpg&width=320 320w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2F9S-ZLTkfPbAODj44cq3njHT_aYBhjA2RTIGaeYumGGs%2F370x265.jpg&format=jpg&width=640 640w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2F9S-ZLTkfPbAODj44cq3njHT_aYBhjA2RTIGaeYumGGs%2F370x265.jpg&format=jpg&width=960 960w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2F9S-ZLTkfPbAODj44cq3njHT_aYBhjA2RTIGaeYumGGs%2F370x265.jpg&format=jpg&width=1280 1280w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2F9S-ZLTkfPbAODj44cq3njHT_aYBhjA2RTIGaeYumGGs%2F370x265.jpg&format=jpg&width=1600 1600w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2F9S-ZLTkfPbAODj44cq3njHT_aYBhjA2RTIGaeYumGGs%2F370x265.jpg&format=jpg&width=1920 1920w"
      ],
      [
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FDYOKyHzuw7r2zRw6VI8yLzkDDpR7qDfaWyQ2cXAHSo4%2F1620x1080.jpg&format=webp&width=320 320w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FDYOKyHzuw7r2zRw6VI8yLzkDDpR7qDfaWyQ2cXAHSo4%2F1620x1080.jpg&format=webp&width=640 640w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FDYOKyHzuw7r2zRw6VI8yLzkDDpR7qDfaWyQ2cXAHSo4%2F1620x1080.jpg&format=webp&width=960 960w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FDYOKyHzuw7r2zRw6VI8yLzkDDpR7qDfaWyQ2cXAHSo4%2F1620x1080.jpg&format=webp&width=1280 1280w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FDYOKyHzuw7r2zRw6VI8yLzkDDpR7qDfaWyQ2cXAHSo4%2F1620x1080.jpg&format=webp&width=1600 1600w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FDYOKyHzuw7r2zRw6VI8yLzkDDpR7qDfaWyQ2cXAHSo4%2F1620x1080.jpg&format=webp&width=1920 1920w"
      ],
      [
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FDYOKyHzuw7r2zRw6VI8yLzkDDpR7qDfaWyQ2cXAHSo4%2F1620x1080.jpg&format=jpg&width=320 320w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FDYOKyHzuw7r2zRw6VI8yLzkDDpR7qDfaWyQ2cXAHSo4%2F1620x1080.jpg&format=jpg&width=640 640w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FDYOKyHzuw7r2zRw6VI8yLzkDDpR7qDfaWyQ2cXAHSo4%2F1620x1080.jpg&format=jpg&width=960 960w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FDYOKyHzuw7r2zRw6VI8yLzkDDpR7qDfaWyQ2cXAHSo4%2F1620x1080.jpg&format=jpg&width=1280 1280w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FDYOKyHzuw7r2zRw6VI8yLzkDDpR7qDfaWyQ2cXAHSo4%2F1620x1080.jpg&format=jpg&width=1600 1600w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FDYOKyHzuw7r2zRw6VI8yLzkDDpR7qDfaWyQ2cXAHSo4%2F1620x1080.jpg&format=jpg&width=1920 1920w"
      ],
      [
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FJYBKU5GEBp7IVKfc-GYP2BN5HExnuSrvGz7bLVOKSlI%2F1620x1080.jpg&format=webp&width=320 320w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FJYBKU5GEBp7IVKfc-GYP2BN5HExnuSrvGz7bLVOKSlI%2F1620x1080.jpg&format=webp&width=640 640w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FJYBKU5GEBp7IVKfc-GYP2BN5HExnuSrvGz7bLVOKSlI%2F1620x1080.jpg&format=webp&width=960 960w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FJYBKU5GEBp7IVKfc-GYP2BN5HExnuSrvGz7bLVOKSlI%2F1620x1080.jpg&format=webp&width=1280 1280w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FJYBKU5GEBp7IVKfc-GYP2BN5HExnuSrvGz7bLVOKSlI%2F1620x1080.jpg&format=webp&width=1600 1600w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FJYBKU5GEBp7IVKfc-GYP2BN5HExnuSrvGz7bLVOKSlI%2F1620x1080.jpg&format=webp&width=1920 1920w"
      ],
      [
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FJYBKU5GEBp7IVKfc-GYP2BN5HExnuSrvGz7bLVOKSlI%2F1620x1080.jpg&format=jpg&width=320 320w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FJYBKU5GEBp7IVKfc-GYP2BN5HExnuSrvGz7bLVOKSlI%2F1620x1080.jpg&format=jpg&width=640 640w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FJYBKU5GEBp7IVKfc-GYP2BN5HExnuSrvGz7bLVOKSlI%2F1620x1080.jpg&format=jpg&width=960 960w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FJYBKU5GEBp7IVKfc-GYP2BN5HExnuSrvGz7bLVOKSlI%2F1620x1080.jpg&format=jpg&width=1280 1280w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FJYBKU5GEBp7IVKfc-GYP2BN5HExnuSrvGz7bLVOKSlI%2F1620x1080.jpg&format=jpg&width=1600 1600w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FJYBKU5GEBp7IVKfc-GYP2BN5HExnuSrvGz7bLVOKSlI%2F1620x1080.jpg&format=jpg&width=1920 1920w"
      ],
      [
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FK8llHmzuD7CEtBt7k8DrESIjUj450ApyyBxy7mLmlEg%2F720x1080.jpg&format=webp&width=320 320w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FK8llHmzuD7CEtBt7k8DrESIjUj450ApyyBxy7mLmlEg%2F720x1080.jpg&format=webp&width=640 640w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FK8llHmzuD7CEtBt7k8DrESIjUj450ApyyBxy7mLmlEg%2F720x1080.jpg&format=webp&width=960 960w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FK8llHmzuD7CEtBt7k8DrESIjUj450ApyyBxy7mLmlEg%2F720x1080.jpg&format=webp&width=1280 1280w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FK8llHmzuD7CEtBt7k8DrESIjUj450ApyyBxy7mLmlEg%2F720x1080.jpg&format=webp&width=1600 1600w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FK8llHmzuD7CEtBt7k8DrESIjUj450ApyyBxy7mLmlEg%2F720x1080.jpg&format=webp&width=1920 1920w"
      ],
      [
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FK8llHmzuD7CEtBt7k8DrESIjUj450ApyyBxy7mLmlEg%2F720x1080.jpg&format=jpg&width=320 320w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FK8llHmzuD7CEtBt7k8DrESIjUj450ApyyBxy7mLmlEg%2F720x1080.jpg&format=jpg&width=640 640w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FK8llHmzuD7CEtBt7k8DrESIjUj450ApyyBxy7mLmlEg%2F720x1080.jpg&format=jpg&width=960 960w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FK8llHmzuD7CEtBt7k8DrESIjUj450ApyyBxy7mLmlEg%2F720x1080.jpg&format=jpg&width=1280 1280w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FK8llHmzuD7CEtBt7k8DrESIjUj450ApyyBxy7mLmlEg%2F720x1080.jpg&format=jpg&width=1600 1600w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FK8llHmzuD7CEtBt7k8DrESIjUj450ApyyBxy7mLmlEg%2F720x1080.jpg&format=jpg&width=1920 1920w"
      ],
      [
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FKX5iHXljDAG47fxKho-DdbLxqii9-fx3jBtLDnQMmO0%2F1620x1080.jpg&format=webp&width=320 320w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FKX5iHXljDAG47fxKho-DdbLxqii9-fx3jBtLDnQMmO0%2F1620x1080.jpg&format=webp&width=640 640w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FKX5iHXljDAG47fxKho-DdbLxqii9-fx3jBtLDnQMmO0%2F1620x1080.jpg&format=webp&width=960 960w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FKX5iHXljDAG47fxKho-DdbLxqii9-fx3jBtLDnQMmO0%2F1620x1080.jpg&format=webp&width=1280 1280w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FKX5iHXljDAG47fxKho-DdbLxqii9-fx3jBtLDnQMmO0%2F1620x1080.jpg&format=webp&width=1600 1600w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FKX5iHXljDAG47fxKho-DdbLxqii9-fx3jBtLDnQMmO0%2F1620x1080.jpg&format=webp&width=1920 1920w"
      ],
      [
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FKX5iHXljDAG47fxKho-DdbLxqii9-fx3jBtLDnQMmO0%2F1620x1080.jpg&format=jpg&width=320 320w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FKX5iHXljDAG47fxKho-DdbLxqii9-fx3jBtLDnQMmO0%2F1620x1080.jpg&format=jpg&width=640 640w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FKX5iHXljDAG47fxKho-DdbLxqii9-fx3jBtLDnQMmO0%2F1620x1080.jpg&format=jpg&width=960 960w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FKX5iHXljDAG47fxKho-DdbLxqii9-fx3jBtLDnQMmO0%2F1620x1080.jpg&format=jpg&width=1280 1280w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FKX5iHXljDAG47fxKho-DdbLxqii9-fx3jBtLDnQMmO0%2F1620x1080.jpg&format=jpg&width=1600 1600w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FKX5iHXljDAG47fxKho-DdbLxqii9-fx3jBtLDnQMmO0%2F1620x1080.jpg&format=jpg&width=1920 1920w"
      ],
      [
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FNyFmbrVK2YzdKTyFpihCXmSnyUUTNlIUG4AoN4iuGzc%2F1620x1080.jpg&format=webp&width=320 320w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FNyFmbrVK2YzdKTyFpihCXmSnyUUTNlIUG4AoN4iuGzc%2F1620x1080.jpg&format=webp&width=640 640w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FNyFmbrVK2YzdKTyFpihCXmSnyUUTNlIUG4AoN4iuGzc%2F1620x1080.jpg&format=webp&width=960 960w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FNyFmbrVK2YzdKTyFpihCXmSnyUUTNlIUG4AoN4iuGzc%2F1620x1080.jpg&format=webp&width=1280 1280w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FNyFmbrVK2YzdKTyFpihCXmSnyUUTNlIUG4AoN4iuGzc%2F1620x1080.jpg&format=webp&width=1600 1600w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FNyFmbrVK2YzdKTyFpihCXmSnyUUTNlIUG4AoN4iuGzc%2F1620x1080.jpg&format=webp&width=1920 1920w"
      ],
      [
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FNyFmbrVK2YzdKTyFpihCXmSnyUUTNlIUG4AoN4iuGzc%2F1620x1080.jpg&format=jpg&width=320 320w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FNyFmbrVK2YzdKTyFpihCXmSnyUUTNlIUG4AoN4iuGzc%2F1620x1080.jpg&format=jpg&width=640 640w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FNyFmbrVK2YzdKTyFpihCXmSnyUUTNlIUG4AoN4iuGzc%2F1620x1080.jpg&format=jpg&width=960 960w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FNyFmbrVK2YzdKTyFpihCXmSnyUUTNlIUG4AoN4iuGzc%2F1620x1080.jpg&format=jpg&width=1280 1280w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FNyFmbrVK2YzdKTyFpihCXmSnyUUTNlIUG4AoN4iuGzc%2F1620x1080.jpg&format=jpg&width=1600 1600w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FNyFmbrVK2YzdKTyFpihCXmSnyUUTNlIUG4AoN4iuGzc%2F1620x1080.jpg&format=jpg&width=1920 1920w"
      ],
      [
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FZtH609iPoTEqATnOTPAarsqW7eOpN_YY64uiXfUD4zo%2F720x1080.jpg&format=webp&width=320 320w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FZtH609iPoTEqATnOTPAarsqW7eOpN_YY64uiXfUD4zo%2F720x1080.jpg&format=webp&width=640 640w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FZtH609iPoTEqATnOTPAarsqW7eOpN_YY64uiXfUD4zo%2F720x1080.jpg&format=webp&width=960 960w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FZtH609iPoTEqATnOTPAarsqW7eOpN_YY64uiXfUD4zo%2F720x1080.jpg&format=webp&width=1280 1280w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FZtH609iPoTEqATnOTPAarsqW7eOpN_YY64uiXfUD4zo%2F720x1080.jpg&format=webp&width=1600 1600w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FZtH609iPoTEqATnOTPAarsqW7eOpN_YY64uiXfUD4zo%2F720x1080.jpg&format=webp&width=1920 1920w"
      ],
      [
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FZtH609iPoTEqATnOTPAarsqW7eOpN_YY64uiXfUD4zo%2F720x1080.jpg&format=jpg&width=320 320w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FZtH609iPoTEqATnOTPAarsqW7eOpN_YY64uiXfUD4zo%2F720x1080.jpg&format=jpg&width=640 640w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FZtH609iPoTEqATnOTPAarsqW7eOpN_YY64uiXfUD4zo%2F720x1080.jpg&format=jpg&width=960 960w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FZtH609iPoTEqATnOTPAarsqW7eOpN_YY64uiXfUD4zo%2F720x1080.jpg&format=jpg&width=1280 1280w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FZtH609iPoTEqATnOTPAarsqW7eOpN_YY64uiXfUD4zo%2F720x1080.jpg&format=jpg&width=1600 1600w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fa.mktgcdn.com%2Fp%2FZtH609iPoTEqATnOTPAarsqW7eOpN_YY64uiXfUD4zo%2F720x1080.jpg&format=jpg&width=1920 1920w"
      ],
      [
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F3%2F6%2F8%2F6329863.jpg&format=webp&width=320 320w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F3%2F6%2F8%2F6329863.jpg&format=webp&width=640 640w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F3%2F6%2F8%2F6329863.jpg&format=webp&width=960 960w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F3%2F6%2F8%2F6329863.jpg&format=webp&width=1280 1280w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F3%2F6%2F8%2F6329863.jpg&format=webp&width=1600 1600w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F3%2F6%2F8%2F6329863.jpg&format=webp&width=1920 1920w"
      ],
      [
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F3%2F6%2F8%2F6329863.jpg&format=jpg&width=320 320w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F3%2F6%2F8%2F6329863.jpg&format=jpg&width=640 640w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F3%2F6%2F8%2F6329863.jpg&format=jpg&width=960 960w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F3%2F6%2F8%2F6329863.jpg&format=jpg&width=1280 1280w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F3%2F6%2F8%2F6329863.jpg&format=jpg&width=1600 1600w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F3%2F6%2F8%2F6329863.jpg&format=jpg&width=1920 1920w"
      ],
      [
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F7%2F7%2F8%2F6329877.jpg&format=webp&width=320 320w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F7%2F7%2F8%2F6329877.jpg&format=webp&width=640 640w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F7%2F7%2F8%2F6329877.jpg&format=webp&width=960 960w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F7%2F7%2F8%2F6329877.jpg&format=webp&width=1280 1280w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F7%2F7%2F8%2F6329877.jpg&format=webp&width=1600 1600w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F7%2F7%2F8%2F6329877.jpg&format=webp&width=1920 1920w"
      ],
      [
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F7%2F7%2F8%2F6329877.jpg&format=jpg&width=320 320w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F7%2F7%2F8%2F6329877.jpg&format=jpg&width=640 640w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F7%2F7%2F8%2F6329877.jpg&format=jpg&width=960 960w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F7%2F7%2F8%2F6329877.jpg&format=jpg&width=1280 1280w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F7%2F7%2F8%2F6329877.jpg&format=jpg&width=1600 1600w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F7%2F7%2F8%2F6329877.jpg&format=jpg&width=1920 1920w"
      ],
      [
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F1%2F8%2F8%2F6329881.jpg&format=webp&width=320 320w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F1%2F8%2F8%2F6329881.jpg&format=webp&width=640 640w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F1%2F8%2F8%2F6329881.jpg&format=webp&width=960 960w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F1%2F8%2F8%2F6329881.jpg&format=webp&width=1280 1280w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F1%2F8%2F8%2F6329881.jpg&format=webp&width=1600 1600w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F1%2F8%2F8%2F6329881.jpg&format=webp&width=1920 1920w"
      ],
      [
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F1%2F8%2F8%2F6329881.jpg&format=jpg&width=320 320w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F1%2F8%2F8%2F6329881.jpg&format=jpg&width=640 640w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F1%2F8%2F8%2F6329881.jpg&format=jpg&width=960 960w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F1%2F8%2F8%2F6329881.jpg&format=jpg&width=1280 1280w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F1%2F8%2F8%2F6329881.jpg&format=jpg&width=1600 1600w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F1%2F8%2F8%2F6329881.jpg&format=jpg&width=1920 1920w"
      ],
      [
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F5%2F8%2F8%2F6329885.jpg&format=webp&width=320 320w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F5%2F8%2F8%2F6329885.jpg&format=webp&width=640 640w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F5%2F8%2F8%2F6329885.jpg&format=webp&width=960 960w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F5%2F8%2F8%2F6329885.jpg&format=webp&width=1280 1280w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F5%2F8%2F8%2F6329885.jpg&format=webp&width=1600 1600w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F5%2F8%2F8%2F6329885.jpg&format=webp&width=1920 1920w"
      ],
      [
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F5%2F8%2F8%2F6329885.jpg&format=jpg&width=320 320w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F5%2F8%2F8%2F6329885.jpg&format=jpg&width=640 640w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F5%2F8%2F8%2F6329885.jpg&format=jpg&width=960 960w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F5%2F8%2F8%2F6329885.jpg&format=jpg&width=1280 1280w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F5%2F8%2F8%2F6329885.jpg&format=jpg&width=1600 1600w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F5%2F8%2F8%2F6329885.jpg&format=jpg&width=1920 1920w"
      ],
      [
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F0%2F9%2F8%2F6329890.jpg&format=webp&width=320 320w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F0%2F9%2F8%2F6329890.jpg&format=webp&width=640 640w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F0%2F9%2F8%2F6329890.jpg&format=webp&width=960 960w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F0%2F9%2F8%2F6329890.jpg&format=webp&width=1280 1280w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F0%2F9%2F8%2F6329890.jpg&format=webp&width=1600 1600w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F0%2F9%2F8%2F6329890.jpg&format=webp&width=1920 1920w"
      ],
      [
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F0%2F9%2F8%2F6329890.jpg&format=jpg&width=320 320w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F0%2F9%2F8%2F6329890.jpg&format=jpg&width=640 640w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F0%2F9%2F8%2F6329890.jpg&format=jpg&width=960 960w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F0%2F9%2F8%2F6329890.jpg&format=jpg&width=1280 1280w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F0%2F9%2F8%2F6329890.jpg&format=jpg&width=1600 1600w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F0%2F9%2F8%2F6329890.jpg&format=jpg&width=1920 1920w"
      ],
      [
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F1%2F9%2F8%2F6329891.jpg&format=webp&width=320 320w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F1%2F9%2F8%2F6329891.jpg&format=webp&width=640 640w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F1%2F9%2F8%2F6329891.jpg&format=webp&width=960 960w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F1%2F9%2F8%2F6329891.jpg&format=webp&width=1280 1280w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F1%2F9%2F8%2F6329891.jpg&format=webp&width=1600 1600w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F1%2F9%2F8%2F6329891.jpg&format=webp&width=1920 1920w"
      ],
      [
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F1%2F9%2F8%2F6329891.jpg&format=jpg&width=320 320w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F1%2F9%2F8%2F6329891.jpg&format=jpg&width=640 640w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F1%2F9%2F8%2F6329891.jpg&format=jpg&width=960 960w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F1%2F9%2F8%2F6329891.jpg&format=jpg&width=1280 1280w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F1%2F9%2F8%2F6329891.jpg&format=jpg&width=1600 1600w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F1%2F9%2F8%2F6329891.jpg&format=jpg&width=1920 1920w"
      ],
      [
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F7%2F9%2F8%2F6329897.jpg&format=webp&width=320 320w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F7%2F9%2F8%2F6329897.jpg&format=webp&width=640 640w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F7%2F9%2F8%2F6329897.jpg&format=webp&width=960 960w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F7%2F9%2F8%2F6329897.jpg&format=webp&width=1280 1280w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F7%2F9%2F8%2F6329897.jpg&format=webp&width=1600 1600w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F7%2F9%2F8%2F6329897.jpg&format=webp&width=1920 1920w"
      ],
      [
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F7%2F9%2F8%2F6329897.jpg&format=jpg&width=320 320w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F7%2F9%2F8%2F6329897.jpg&format=jpg&width=640 640w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F7%2F9%2F8%2F6329897.jpg&format=jpg&width=960 960w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F7%2F9%2F8%2F6329897.jpg&format=jpg&width=1280 1280w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F7%2F9%2F8%2F6329897.jpg&format=jpg&width=1600 1600w",
        "https://images.herold.at/optimize?url=https%3A%2F%2Fwww.herold.at%2FFS%2Fpicture%2F7%2F9%2F8%2F6329897.jpg&format=jpg&width=1920 1920w"
      ]
    ],
    "description": "Ahrens. Ich bin der Schornstein!\nWenn es um eine fachgerechte Kaminsanierung, den Neubau eines Kamines, die Reduktion von Feinstaub oder die Erstellung eines Energieausweises geht - bei uns sind Sie richtig!\nWir können auf mehr als 45 Jahre Erfahrung zurückgreifen.\n250.000 zufriedene Kunden in Österreich können dies bestätigen!",
    "payment_accepted": [
      "Rechnung",
      "Barzahlung",
      "Bar"
    ]
  }, // ... Many other business details
]
```

## How to Make the Most of Data Extracted with Herold.at Business Details Scraper

Unlock the full potential of your **extracted business data** and transform raw information into actionable business intelligence. Here's how successful marketers and businesses are using Herold.at Business Details Scraper data to drive growth:

### Strategic Business Applications

#### 💙 **Brand Positioning & Market Dominance**

Transform extracted insights into **competitive brand positioning** strategies. Analyze competitor presence on Herold to identify market gaps and strengthen your brand's foothold in untapped segments.

#### 📈 **Trend Analysis & Market Intelligence**

Stay ahead with **predictive market analysis**. Discover emerging trends in business categories, seller behaviors, and consumer preferences to make data-driven decisions before your competition.

#### 🔬 **A/B Testing & Business Optimization**

Power your **business experiments** with real-time marketplace data. Test hypotheses, validate business models, and optimize strategies using comprehensive Herold business intelligence.

#### ⭐ **Advanced Sentiment Analytics**

Leverage **review data analysis** to understand market sentiment. Quantify and score authentic customer feedback to build reputation management strategies and improve customer satisfaction.

### Marketing & Sales Excellence

#### 🪧 **High-Converting Campaign Development**

Design **data-driven marketing campaigns** that convert. Use extracted business data to craft targeted campaigns for Herold and cross-platform sales strategies that deliver measurable results.

#### 📚 **Competitive Market Research**

Streamline your **market research process** with actionable business intelligence. Gain deep insights into Bol's marketplace dynamics to inform strategic marketing decisions.

#### 📋 **Lead Generation & Prospecting**

Build **high-quality lead databases** using extracted business information. Create targeted prospect lists for B2B outreach, partnership opportunities, and strategic business development.

### Pro Tips for Maximum Impact

- **Automate regular data extraction** to maintain competitive intelligence
- **Combine multiple data sources** for comprehensive market analysis
- **Set up data monitoring alerts** for real-time market changes
- **Create custom dashboards** to visualize key business metrics

**Ready to transform your business strategy?** Start leveraging Herold.at Business Details Scraper data today and turn information into your competitive advantage!

# Einführung (Österreichische Version)

## Herold.at Business Details Scraper – Fortgeschrittenes Tool zur Geschäftsdatenextraktion

Suchen Sie nach der ultimativen Lösung, um **extract business data** von der Herold-Website effizient zu extrahieren? **Herold.at Business Details Scraper** ist das perfekte Werkzeug, das speziell für Ihren Erfolg entwickelt wurde!

### Zentrale Funktionen & Möglichkeiten

- **Automated Data Extraction** – Holen Sie sich umfassende Geschäftsinformationen von Herold mit nur wenigen Klicks.
- **Multi-Format Export** – Unterstützung u.a. für JSON, CSV, Excel und zahlreiche strukturierte Datenformate.
- **Seamless Integration** – Direkte Anbindung an Ihre Anwendungen und bestehende Systeme – natürlich "plug & play".
- **Custom Report Generation** – Erstellen Sie professionelle Berichte, die exakt auf Ihre Anforderungen zugeschnitten sind.

### Herausragende Vorteile

- **Time-Saving Automation**: 100% automatisierter Ablauf beim Erfassen von Firmendaten.
- **High Accuracy Rate**: Strukturierte und standardisierte Daten sind garantiert.
- **Scalable Performance**: Tausende Geschäftseinträge in einem Durchgang verarbeiten.
- **User-Friendly Interface**: Die Oberfläche ist einfach bedienbar – für Einsteiger wie Profis.

### Warum genau diesen Business Scraper?

Verändern Sie Ihren **data collection workflow** mit unserer fortschrittlichen Scraping-Technologie! Egal, ob Sie eine Lead-Datenbank aufbauen, Marktforschung betreiben oder CRM-Systeme befüllen – unser Tool liefert immer absolut zuverlässige Ergebnisse.

**Start Your Data Extraction Journey Today** – Der Herold.at Business Details Scraper macht das Sammeln von Geschäftsdaten so einfach und effizient wie nie zuvor!

Herold.at Business Details Scraper ermöglicht das Sammeln von detaillierten Geschäftsinformationen wie:

- ID
- URL
- Name
- Breadcrumb
- Aggregate Rating
- Address
- Logo
- Image
- Has Offer Catalog
- Geo
- Reviews
- Opening Hours Specification
- Founding Date
- Telephone
- Email
- Website
- Further Contact Options
- Company Details
- Industries
- Photo And Video
- Description
- Payment Accepted

## Input & Output

Um mit dem Sammeln von Herold-Firmendaten zu starten, füllen Sie einfach das Eingabeformular aus. Der Herold.at Business Details Scraper erkennt dabei folgende Eingabeparameter:

- **URLs** – Links zu Unternehmensseiten. Sie können URLs entweder einzeln einfügen oder im Bulk Edit-Bereich gleich eine vorbereitete Liste hinzufügen.
- **Limit the number of retries** – Maximale Anzahl an Versuchen pro URL bei unerwarteten Fehlern beim Datensammeln.
- **Proxy configuration** – Fügen Sie einen Proxy hinzu, damit Sie beim Scraping nicht als Bot abgestempelt werden.

#### Geschäftsdaten direkt von Unternehmensseiten abholen

Beispiel-URL: [https://www.herold.at/gelbe-seiten/wieselburg/2RWLZ/ahrens-schornsteintechnik-gesmbh/](https://www.herold.at/gelbe-seiten/wieselburg/2RWLZ/ahrens-schornsteintechnik-gesmbh/)

Beispiel-Screenshot einer Unternehmensseite:

![](https://images.apifyusercontent.com/uUm_wEYX335mIYBNhXGdvUoDs9mOoX1uxcQC8NyNPTE/w:1800/cb:1/aHR0cHM6Ly9pLmliYi5jby8zbUptckQxMy9TY3JlZW5zaG90LWZyb20tMjAyNS0wNi0yNS0yMi01OS0zMS5wbmc.webp)

**Input:**

```
{
  "max_retries_per_url": 2,
  "proxy": {
    "useApifyProxy": true,
    "apifyProxyGroups": [
      "RESIDENTIAL"
    ],
    "apifyProxyCountry": "SG"
  },
  "urls": [
    "https://www.herold.at/gelbe-seiten/wieselburg/2RWLZ/ahrens-schornsteintechnik-gesmbh/"
  ]
}
```

**Output:**

Sie erhalten die Ausgabe des Herold.at Business Details Scraper in einem Tab gespeichert. Im Folgenden finden Sie ein Beispiel der Informationsfelder, die nach der Ausführung des Actors gesammelt werden.

**Gleiche englische Version**

## Wie Sie das Maximum aus den mit Herold.at Business Details Scraper extrahierten Daten herausholen

Schalten Sie das volle Potenzial Ihrer **extracted business data** frei und verwandeln Sie Rohdaten in umsetzbare Geschäftseinblicke. So nutzen erfolgreiche Marketer und Unternehmen die Daten des Herold.at Business Details Scraper, um Wachstum zu fördern:

### Strategische Geschäftsanwendungen

#### 💙 **Brand Positioning & Market Dominance**

Verwandeln Sie extrahierte Einblicke in **competitive brand positioning** Strategien. Analysieren Sie die Präsenz von Wettbewerbern bei Herold, um Marktlücken zu erkennen und die Position Ihrer Marke in neuen Marktsegmenten zu stärken.

#### 📈 **Trend Analysis & Market Intelligence**

Bleiben Sie vorne mit **predictive market analysis**. Erkennen Sie neue Trends in Geschäftskategorien, Verkäuferverhalten und Kundenpräferenzen, um Entscheidungen auf Datenbasis zu treffen – noch bevor es Ihre Konkurrenz tut.

#### 🔬 **A/B Testing & Business Optimization**

Nutzen Sie **business experiments** mit Echtzeit-Marktinformationen. Testen Sie Hypothesen, validieren Sie Geschäftsmodelle und optimieren Sie Ihre Strategien, indem Sie umfassende Herold-Businessdaten heranziehen.

#### ⭐ **Advanced Sentiment Analytics**

Nutzen Sie **review data analysis**, um das Marktsentiment zu verstehen. Bewerten und messen Sie authentisches Kundenfeedback, um Reputationsmanagement zu betreiben und die Kundenzufriedenheit zu verbessern.

### Marketing- & Vertriebsexzellenz

#### 🪧 **High-Converting Campaign Development**

Entwickeln Sie **data-driven marketing campaigns**, die konvertieren. Nutzen Sie die extrahierten Geschäftsdaten, um Zielgruppen anzusprechen und plattformübergreifende Vertriebsstrategien mit messbarem Erfolg zu gestalten.

#### 📚 **Competitive Market Research**

Optimieren Sie Ihren **market research process** mit umsetzbaren Geschäftsdaten. Verschaffen Sie sich tiefe Einblicke in die Dynamik des Bol-Marktplatzes und treffen Sie strategische Marketingentscheidungen.

#### 📋 **Lead Generation & Prospecting**

Erstellen Sie **high-quality lead databases** mit den extrahierten Geschäftsinformationen. Erstellen Sie gezielte Interessentenlisten für B2B-Outreach, Partnerschaften und strategische Geschäftsentwicklung.

### Profi-Tipps für maximalen Erfolg

- **Automate regular data extraction** für kontinuierliche Wettbewerbsbeobachtung
- **Combine multiple data sources** für ganzheitliche Marktanalysen
- **Set up data monitoring alerts** für Marktveränderungen in Echtzeit
- **Create custom dashboards** zur Visualisierung wichtiger Geschäftsmetriken

# Related Actors

- [**Herold.at Business Search Scraper**](https://apify.com/ecomscrape/herold-business-search-scraper): Your comprehensive tool for extracting valuable business information from Herold.at's extensive business directory platform.

# Your feedback

We are always working to improve Actors' performance. So, if you have any technical feedback about Herold.at Business Details Scraper or simply found a bug, please create an issue on the Actor's Issues tab in Apify Console.