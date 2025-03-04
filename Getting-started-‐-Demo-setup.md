The goal of this section is to show you how to set up your environment and copy the integration code in order to try out
the Contentful and Composable Storefront Powertools Store demo. Each step will:

* Describe the required actions
* Provide links to the official documentation from Contentful or SAP
* Show an example of the expected output so you can verify that the step is completed.

The assumption is that you will be starting with none of the required tools and applications set up, however, if you
already have an SAP Commerce or a Contentful instance set up, feel free to skip some steps as long as you can verify
that what you have matches the expected output for that particular section.

Before we begin the specifics of the integration between Contentful and Composable storefront, we would like to get to a
state where we have both of those products installed, configured and working independently.

## SAP Commerce Cloud Setup
Since we will be using SAP Composable Storefront and one of the SAP’s default storefronts for product information
(Powertools Store), we need to have an SAP Commerce setup and initialize it with proper data.

We can do this in two ways:

1. Download and install a local copy of SAP Commerce Cloud 2211
2. Use an existing instance of SAP Commerce Cloud 2211 deployed on Commerce Cloud V2

### Installing a local copy of Commerce Cloud 2211
In order to correctly install Commerce Cloud 2211 on your local machine and initialize it with the Powertools Store data,
please follow the official documentation found here:

[Installing SAP Commerce Cloud 2211 for use with Composable Storefront](https://help.sap.com/docs/SAP_COMMERCE_COMPOSABLE_STOREFRONT/cfcf687ce2544bba9799aa6c8314ecd0/6a04941777e242508bdd1dc395a15553.html)

### Using an existing instance of Commerce Cloud 2211 in CCV2
If you already have an instance of SAP Commerce Cloud deployed in SAP CCV2 cloud solution, you will have to set up
additional HTTP response headers in order to let Contentful host the store website in an iframe when using the Live
Preview functionality.

#### Setting up additional HTTP response headers in order to use Live Preview
You can find the required headers in the official Contentful Live Preview setup guide:

[Contentful - Live Preview Setup](https://www.contentful.com/developers/docs/tutorials/preview/live-preview/#:~:text=preview%20SDK.-,Setup,-To%20set%20up)

Refer to the official SAP documentation on how to add HTTP Response header sets:

[SAP Commerce Cloud in the Public Cloud - Creating an HTTP Response Header Set](https://help.sap.com/docs/SAP_COMMERCE_CLOUD_PUBLIC_CLOUD/0fa6bcf4736c46f78c248512391eb467/8d01a3a3c24c4971b5d8f5954ebae714.html?q=headers)

At the time of writing, headers that need to be set up under **Security > HTTP Response Header Sets** in order for Live
Preview to work are the following:

* **Header Name**: `Content-Security-Policy`
* **Header Value**: `frame-ancestors 'self' https://app.contentful.com`
* **Apply Condition**: `ALWAYS`
* **Apply Action**: `SET`

and:

* **Header Name**: `X-Frame-Options`
* **Header Value**:
* **Apply Condition**: `ALWAYS`
* **Apply Action**: `UNSET`

After you create a set containing these headers, you will have to assign the newly created set to the **JS Storefront**
endpoint, please follow the official SAP documentation in order to achieve this:

[SAP Commerce Cloud in the Public Cloud - Assigning an HTTP Response Header Set to an Endpoint](https://help.sap.com/docs/SAP_COMMERCE_CLOUD_PUBLIC_CLOUD/0fa6bcf4736c46f78c248512391eb467/1af7f528f1864e17b8d256704556b5d4.html?q=headers)

### Verifying the installation of SAP Commerce Cloud 2211
After you install your SAP Commerce Cloud 2211 instance, make sure to have access to the following resources:

1. SAP Commerce Backoffice

    a. For local instances, you can access the Backoffice at `https://localhost:9002/backoffice/`

    b. For CCV2 instances, you can find the Backoffice endpoint at **Environments > [environment] > Public**
**Endpoints > Backoffice**

![Screenshot 2025-03-03 at 11 54 20 AM](https://github.com/user-attachments/assets/b773c74d-cd91-4e6e-a5c6-be2636d49ba3)

2. powertools-spa website within the WCMS > Website section of the Backoffice:

![Screenshot 2025-03-03 at 11 55 59 AM](https://github.com/user-attachments/assets/067cbc30-0a30-4c2b-a2b9-2117b6dcb87e)

## SAP Composable Storefront Setup
**Note**: _For the purposes of this demo, we are using the Powertools SPA store which is a B2B store and in order to enable_
_additional functionality such as adding products to cart and creating orders, additional configuration is needed, but for_
_now the scope is narrowed down to a homepage and faq page experience and in order to keep the flow simple we will_
_keep the default configuration from the SAP Composable Storefront installation documentation. Later, expanded versions_
_of this guide will tackle the rest of the functionalities of this B2B store._

Installing a Composable Storefront Angular application should be done by following the official SAP documentation:

[Building the Composable Storefront From Libraries](https://help.sap.com/docs/SAP_COMMERCE_COMPOSABLE_STOREFRONT/cfcf687ce2544bba9799aa6c8314ecd0/5de67850bd8d487181fef9c9ba59a31d.html)

After installing the libraries and running the application you should be greeted with the ability to access two SAP B2C
stores: `electronics-spa` and `apparel-uk-spa`.

![Screenshot 2025-03-03 at 11 56 53 AM](https://github.com/user-attachments/assets/aef663de-9775-46c8-8e48-24df3fbb71e5)

![Screenshot 2025-03-03 at 11 57 20 AM](https://github.com/user-attachments/assets/fa9279e7-fb71-46e2-98a2-1fde818a01f8)

In order to gain access to the Powertools SPA store, that we will be using for the integration demo, you have to edit the
`src/app/spartacus/spartacus-configuration.module.ts` file and change the existing context configuration:

```
provideConfig(<SiteContextConfig>{ 
  context: { 
    urlParameters: ['baseSite', 'language', 'currency'], 
    baseSite: ['electronics-spa','apparel-uk-spa'], 
    currency: ['USD', 'GBP']
  }
})
```

to the following:

```
provideConfig(<SiteContextConfig>{
  context: {
    urlParameters: ['baseSite', 'language', 'currency'],
    baseSite: ['powertools-spa'],
    currency: ['USD', 'EUR'],
    language: ['en', 'de'],
  },
})
```

And after the application reload, you will be able to access the Powertools SPA store.

![Screenshot 2025-03-03 at 12 00 28 PM](https://github.com/user-attachments/assets/9463b0c6-9fff-4f2f-8a68-92cd6cca3fb4)

Additionally, you should edit package.json file’s start script to make sure that the app starts in ssl mode:

`"start": "ng serve --ssl"`

Now, your Powertools SPA store should be available at:

`https://localhost:4200/powertools-spa/en/USD/`

#### Using the example code provided in the repository
If you wish to get to the demo functionality as quickly as possible, we have prepared a demo repository with the sample
code and the integration already in place.

1. Checkout the code in the [composable-storefront-integration-example](https://github.com/contentful/composable-storefront-integration-example) repository

2. Place your [SAP RBSC key](https://help.sap.com/docs/SAP_COMMERCE_COMPOSABLE_STOREFRONT/cfcf687ce2544bba9799aa6c8314ecd0/5de67850bd8d487181fef9c9ba59a31d.html#installing-composable-storefront-libraries-from-the-repository-based-shipment-channel) in the `.npmrc` file

3. Edit the `src/app/contentful/root/config/default-contentful-config.ts` and add the required configuration (as defined in [Contentul Learning - Managing Content with Code](https://training.contentful.com/courses/managing-content-with-code))
   *   Space Id
   *   Access Token
   *   Preview Token

4. Make sure that `src/app/spartacus/spartacus-configuration.module.ts` has `baseUrl` property that points to the API of
your instance of Commerce Cloud.

5. Run `npm install`

6. Run `npm start`

If you’ve gone through the Contentful setup as described in the rest of this guide, the Powertools store that reflects the
Contentful Content Model and Content should be available at

`https://localhost:4200/powertools-spa/en/USD/`

## Contentful Setup
You will also need a Contentful Space for importing the content data we prepared for this demo. Simply by signing up
with Contentful you will receive a single Space and access to everything that you need in order to get started.

For additional info we recommend the official docs:

[https://www.contentful.com/help/getting-started/contentful-101/](https://www.contentful.com/help/getting-started/contentful-101/)

![Screenshot 2025-03-03 at 12 01 10 PM](https://github.com/user-attachments/assets/33c4a3b4-dae8-4470-a987-90b0be3d36a8)

In order to set up Contentful for use with this demo, you will have to set up a couple of access tokens, import content
model and content that we have prepared, install a couple of [Contentful Marketplace Apps](https://www.contentful.com/help/apps/), set up the localization options and the content preview platform for the Live Preview.

### Setting up the Contentful Access Tokens

In order to successfully import the data that we have prepared and later connect to the Composable Storefront
application, you will have to create the following tokens as described in the official documentation [https://www.contentful.com/developers/docs/references/authentication/](Authentication):

[Content Management API](https://www.contentful.com/developers/docs/references/content-management-api/) key. This key will be used during the data import.

[Content Delivery API](https://www.contentful.com/developers/docs/references/content-delivery-api/) and [Content Preview API](https://www.contentful.com/developers/docs/references/content-preview-api/) tokens. These tokens will be used in the Composable Storefront
application in order to fetch the content and during the Live Preview to fetch the edited content.

### Integration Demo Data Import
We have provided a set of data that has been exported from an existing Integration Demo space.

In order to import data:

1. Set up the Space localization to `en`\
    Default localization for a new Space is usually en-US , but for the data that we are importing we specifically need it to
be `en`\
    Check the official docs on how to change the localization of the space: Manage locales | Contentful

2. Extract the provided import files on your local machine and navigate to the
`powertools-demo-data-import` folder. The folder should have the following structure:

```
 1  powertools-demo-data-import/
 2  ├─ import-data/
 3  │ ├─ images.ctfassets.net/
 4  │ │ ├─ .../
 5  │ │ ├─ .../
 6  │ │ ├─ .../
 7  │ ├─ import-data.json
 8  ├─ import-config.json
 9  ├─ README.md
```

Configure the `import-config.json` file by adding your:/
    a. Space ID 
    b. Environment ID ('master' will be used if left empty)
    c. Content Management API key (as defined in [Contentul Learning - Managing Content with Code](https://training.contentful.com/courses/managing-content-with-code))

3. Open the `powertools-demo-data-import` folder in your terminal

4. Follow the instructions from the [Importing and exporting content with the Contentful CLI](https://www.contentful.com/developers/docs/tutorials/cli/import-and-export/) in order to install
contentful library and authenticate

5. Execute the following import command:\
`contentful space import --config import-config.json`

You should expect the following output:
```
 1  ┌──────────────────────────────────────────────────┐
 2  │ The following entities are going to be imported: │
 3  ├────────────────────────────────┬─────────────────┤
 4  │ Content Types                  │       16        │
 5  ├────────────────────────────────┼─────────────────┤
 6  │ Tags                           │        2        │
 7  ├────────────────────────────────┼─────────────────┤
 8  │ Editor Interfaces              │       16        │  
 9  ├────────────────────────────────┼─────────────────┤
10  │ Entries                        │       99        │
11  ├────────────────────────────────┼─────────────────┤
12  │ Assets                         │       41        │
13  ├────────────────────────────────┼─────────────────┤
14  │ Locales                        │        2        │
15  ├────────────────────────────────┼─────────────────┤
16  │ Webhooks                       │        0        │
17  └────────────────────────────────┴─────────────────┘
18  ✔ Validating content-file
19  ✔ Initialize client (1s)
20  ✔ Checking if destination space already has any content and retrieving it (2s)
21  ✔ Apply transformations to source data (1s)
22  ✔ Push content to destination space
23  ✔ Connecting to space (1s)
24  ✔ Importing Locales (1s)
25  ✔ Importing Content Types (3s)
26  ✔ Publishing Content Types (7s)
27  ✔ Importing Tags (1s)
28  ✔ Importing Editor Interfaces (4s)
29  ↓ Uploading Assets [skipped]
30  ✔ Importing Assets (160s)
31  ✔ Publishing Assets (13s)
32  ✔ Archiving Assets (1s)
33  ✔ Importing Content Entries (15s)
34  ✔ Publishing Content Entries (35s)
35  ✔ Archiving Entries (0s)
36  ✔ Creating Web Hooks (0s)
37  Finished importing all data
38  ┌────────────────────────┐
39  │ Imported entities      │
40  ├───────────────────┬────┤
41  │ Locales           │  2 │
42  ├───────────────────┼────┤
43  │ Content Types     │ 16 │
44  ├───────────────────┼────┤
45  │ Tags              │  2 │
46  ├───────────────────┼────┤
47  │ Editor Interfaces │ 16 │
48  ├───────────────────┼────┤
49  │ Assets            │ 41 │
50  ├───────────────────┼────┤
51  │ Published Assets  │ 41 │
52  ├───────────────────┼────┤
53  │ Archived Assets   │  0 │
54  ├───────────────────┼────┤
55  │ Entries           │ 99 │
56  ├───────────────────┼────┤
57  │ Published Entries │ 99 │
58  ├───────────────────┼────┤
59  │ Archived Entries  │  0 │
60  ├───────────────────┼────┤
61  │ Webhooks          │  0 │
62  └───────────────────┴────┘
63  The import took 4 minutes (236s)
64
65  The import was successful.
```
After refreshing your Contentful page, you should see the imported Content Model and Content:

![Screenshot 2025-03-03 at 12 01 54 PM](https://github.com/user-attachments/assets/51b458b5-d76b-4d36-b8aa-9580354bd953)

### Marketplace App - Contentful Connector for SAP Commerce Cloud
In order to choose the products that we want displayed in the carousel component on the homepage, we need an official
SAP Commerce Cloud connector which will make it easier to browse and select the products from our Commerce Cloud
2211 instance.

![Screenshot 2025-03-03 at 12 02 21 PM](https://github.com/user-attachments/assets/772f6874-f386-456a-84b0-7fdc03122c1b)

Without installing the app, in the Best Selling Products carousel component, you should be seeing something similar to
this:

![Screenshot 2025-03-03 at 12 02 51 PM](https://github.com/user-attachments/assets/ef5c2b3e-3ee1-4c51-b8b8-2f31d473151f)

On your Contentful web page go to the **Apps > Marketplace**, then find and install the Contentful Connector for SAP
Commerce Cloud app.

![Screenshot 2025-03-03 at 12 03 23 PM](https://github.com/user-attachments/assets/bc1db540-a46d-4fb5-b011-728bc0533b46)

In order to install, you will have to:
* Provide API endpoint
** For CCV2 Commerce instances, it can be found in the CCV2 panel under\
**Environments > [environment] > Public Endpoints > API**
** For locally installed Commerce instance, you can use the following value:
`https://localhost:9002`
** Select the proper fields to connect:\
**Product Carousel > Products**

After installing the app, you should be able to add new products to the Product Carousel component.

![Screenshot 2025-03-03 at 12 04 00 PM](https://github.com/user-attachments/assets/697402f9-dd9b-4a54-b7b8-d36efa250ce7)

You should be seeing Select Products button and after clicking it, you should see all the products for the selected store
available for selection.

![Screenshot 2025-03-03 at 12 04 26 PM](https://github.com/user-attachments/assets/1628f6d0-c3e7-4e31-a106-21e4ef2db983)

**Note**: _The app is using the URLs to find the data in the Commerce Cloud instance. We have provided data that relies on_
_the local installation of Cloud Commerce but if you’re providing a CCV2 instance data, or it runs on a different port in your_
_local system, the imported url links might not match your environment, thus you would have to reimport the products to_
_get the app to show product name and picture in the Contentful UI. The imported links should still work in the component_
_itself because the product id data is what is being parsed and that should match the powertools-spa initialization data._

### Marketplace App - Flex Fields
Another marketplace app that will be useful to us is Flex Fields.

This app will enable us to conditionally show what page sections are available during page creation. You can read more
about this in the Content Architecture documentation.

![Screenshot 2025-03-03 at 12 04 54 PM](https://github.com/user-attachments/assets/a1649bc3-9db2-49f1-b60b-a5bc49d0b164)

Before the installation (and, more importantly, configuration) of the Flex Fields, when you are creating or viewing a
`CMSPage` entry, you will have all page sections available regardless of the template the page is based upon. This can get
quite chaotic in time with more templates and different section naming schemes, this is why we will import FlexFields
rules in order to show only the needed page sections.

**Note**: _During the installation of the FlexFields app you might have to add a random rule in order for the app to let you_
_proceed with the installation, you can delete the rule as soon as the installation is confirmed._

![Screenshot 2025-03-03 at 12 06 16 PM](https://github.com/user-attachments/assets/4214073b-7183-4cc9-952e-c477db99fd65)

In order to import the prepared rules for FlexFields, you should execute the script that we have provided with the Demo
Sample Data, in the folder `flexfields-demo-data-import`.

Within the script itself you will have to configure the required properties:\
(as defined in [Contentul Learning - Managing Content with Code](https://training.contentful.com/courses/managing-content-with-code))

1. Space ID (SPACEID)

2. Content Management API Token (CMATOKEN)

3. App Installaion ID (APPINSTALLATION) should remain as provided, since every Marketplace App provides their own
unique ID on the app installation info page

![Screenshot 2025-03-03 at 12 08 31 PM](https://github.com/user-attachments/assets/47b17854-907e-47c1-98ea-fec35022045e)

Flex Fields App ID available at **Apps > Installed Apps > Flex Fields > About**

After executing the script you will be seeing three rules configured for the FlexFields app.

![Screenshot 2025-03-03 at 12 10 11 PM](https://github.com/user-attachments/assets/8033c46c-5626-4734-9c8d-c2096d190632)

**Note**: _After import of the FlexFields rules you might have to go into FlexFields Configuration and click Save and reload_
_the Contentful web app in order to update the UI components properly and activate the rules._

After you import the rules, creating a CMSPage with template ContentPage1Template will now hide all the page sections
that are not used by that specific template.

![Screenshot 2025-03-03 at 12 10 43 PM](https://github.com/user-attachments/assets/bb771c49-0872-45cd-afd8-e0a1d22f45d5)

### Check content localization
Demo data that we have provided has two locales: en for English and de for German language. After the import, you
should be able to set up localized versions of content, but in order to see these options you will have to check the
additional locale in the Web UI:

1. Open the `Homepage` `CMSPage` content

2. On the right side you should be seeing `Locales list` and the button `Edit locales list`

![Screenshot 2025-03-03 at 12 12 00 PM](https://github.com/user-attachments/assets/f4636808-2308-454f-813e-884ac202d8e3)

Flex Fields App ID available at
Apps > Installed Apps > FlexFields > About

3. After clicking the button you should be able to add the German language locale to the list

![Screenshot 2025-03-03 at 12 12 47 PM](https://github.com/user-attachments/assets/d2b9f39b-fc09-4081-80ae-6d9cbdeaa818)

4. You should now see the input fields for all the fields that have a German localization

![Screenshot 2025-03-03 at 12 13 17 PM](https://github.com/user-attachments/assets/4aea1abd-6b7a-4530-b4bc-ac8a8bd82007)

### Content preview platform for the Live Preview
Once we set up the integration between Composable Storefront and Contentful you will be able to access Live Preview
functionality directly from the Contentfull app, but you will have to set up the Content Preview settings.
Follow the official documentation [Set up content preview](https://www.contentful.com/developers/docs/tutorials/preview/content-preview/) and set up the live preview URL as follows:

* Content types: `CMS Page`
* Preview URL: `https://localhost:4200/powertools-spa/{locale}/USD/{entry.fields.slug}?preview=true`

And then you should be seeing an Open Live Preview button for the platform you’ve created. This will become useful
after the integration code is copied and installed in the next chapter.

![Screenshot 2025-03-03 at 12 13 57 PM](https://github.com/user-attachments/assets/0515fdfb-dc72-45f3-87f6-6b83e8399595)

## Contentful and Composable Storefront Integration code
In the repository we provided you will find the Composable Storefront Angular code that will be used to connect the
Composable Storefront + Commerce Cloud to our Contentful instance.

The code that we provided should have the following structure:

```
 1  contentful/
 2  ├─ cms/
 3  │ ├─ adapters/
 4  │ │ ├─ converters/
 5  │ │ │ ├─ contentful-cms-component-normalizer.ts
 6  │ │ │ ├─ contentful-cms-page-normalizer.ts
 7  │ │ │ ├─ contentful-cms-normalizers.ts
 8  │ │ ├─ contentful-cms-page.adapter.ts
 9  │ │ ├─ contentful-cms-component.adapter.ts
10  │ ├─ contentful-cms.module.ts
11  ├─ core/
12  │ ├─ decorators/
13  │ │ ├─ contentful-component-decorator.ts
14  │ │ ├─ contentful-slot-decorator.ts
15  │ │ ├─ index.ts
16  │ ├─ services/
17  │ │ ├─ contentful-angular.service.ts
18  │ │ ├─ contentful-live-preview.service.ts
19  │ │ ├─ contentful.service.ts
20  │ ├─ content-types.ts
21  │ ├─ contentful-core.module.ts
22  │ ├─ public_api.ts
23  │ ├─ type-guards.ts
24  ├─ root/
25  │ ├─ config/
26  │ │ ├─ contentful-config.ts
27  │ │ ├─ default-contentful-config.ts
28  │ ├─ contentful-root.module.ts
29  │ ├─ feature-name.ts
30  │ ├─ index.ts
31  │ ├─ public_api.ts
32  ├─ contentful.module.ts
33  spartacus/
34  ├─ features/
35  │ ├─ contentful/
36  │ │ │ ├─ contentful-cms-feature.module.ts
```

In order to integrate Composable Storefront and Contentful you will need to:

1. Install the contentful libraries within your Composable Storefront Angular app
`npm install contentful @contentful/live-preview`

2. Copy the `contentful` folder from the provided codebase to the `src/app` folder within your Composable Storefront
Angular app

3. Copy the `spartacus/features/contentful/contentful-cms-feature.module.ts` module file to the
`src/app/spartacus/features/contentful/` folder within your Composable Storefront Angular app

4. Add the `ContentfulCMSFeatureModule` to the imports array of the `src/app/spartacus/features/spartacus-`
`features.module.ts`:\
    ```
     1  import { NgModule } from '@angular/core';
     2  // ... other imports
     3  import { ContentfulCMSFeatureModule } from './features/contentful/contentful-cms-feature.module';
     4
     5  @NgModule({
     6  declarations: [],
     7  imports: [
     8  AuthModule.forRoot(),
     9  // .. other imports
    10  ProductVariantsFeatureModule,
    11  ProductImageZoomFeatureModule,
    12  ContentfulCMSFeatureModule,
    13  ],
    14  providers: [provideFeatureToggles({
    15  "showDeliveryOptionsTranslation": true,
    16  //... other feature toggles
    17  })]
    18  })
    19  export class SpartacusFeaturesModule { }
    20
    ```
5. Provide the correct configuration in the
`src/app/contentful/root/config/default-contentful-config.ts` file\
**Note**: _You should’ve created accessToken and previewToken (Content Delivery and Content Preview) during the Contentful setup, as described in [Contentul Learning - Managing Content with Code](https://training.contentful.com/courses/managing-content-with-code)_

6. Run the app using
`npm start`

7. Verify that you still see the Powertools Homepage at:
`https://localhost:4200/powertools-spa/en/USD/`

8. Only the homepage and faq/help page should be accessible with this demo, other pages and shop functionality should
follow soon as the demo gets expanded

### Verifying Demo Setup outcome
In this section we will go through a couple of basic usecases to confirm that the demo setup has been completed
successfully.

#### Updating Content Model
We will be updating the footer paragraph that contains copyright information by updating the year:

![Screenshot 2025-03-03 at 12 15 00 PM](https://github.com/user-attachments/assets/790858fa-d43b-4a0c-b61b-138c578f2bb1)

Navigate to your Contentful space, browse the content and find the Notice Text Paragraph component.

![Screenshot 2025-03-03 at 12 15 22 PM](https://github.com/user-attachments/assets/b9e5f438-58f1-40ad-b0e1-d34d8660f39d)

Edit the component’s Content field, change the year from 2024 to 2025 and hit Publish changes.

![Screenshot 2025-03-03 at 12 15 52 PM](https://github.com/user-attachments/assets/aaf2f789-2e35-4211-9026-ae14af9d72bf)

Return to the store page and hit refresh and the new copyright text should be there.

![Screenshot 2025-03-03 at 12 16 21 PM](https://github.com/user-attachments/assets/68e59a75-df1d-4c66-8d67-b32222fa53a3)

### Using Live Preview

Navigate to your Contentful space, browse the content and find the Homepage CMSPage.

![Screenshot 2025-03-03 at 12 16 52 PM](https://github.com/user-attachments/assets/95658127-68d1-49ed-88b8-f1803d470629)

Open the page and click on the Live preview button. A new overlay structure will appear with the page data on the left
and the preview window on the right.

![Screenshot 2025-03-03 at 12 17 23 PM](https://github.com/user-attachments/assets/4c8242e9-a9da-4c13-905d-2fdfb189729a)

Click on the green i on the top right corner of the page and confirm that:
* Inspector Mode is on - this means that all of the components on the page will have an outline around them and you
can click on the corresponding Edit button to quickly jump to the properties of that particular component
* Live Updated is on - this means that the changes will be visible as soon as you make them on the component

![Screenshot 2025-03-03 at 12 17 58 PM](https://github.com/user-attachments/assets/3b34f3dc-6f21-4d9f-88e3-5e50f2f2dc18)

Hover one of the product carousels and click the Edit button that shows above them, the component properties will be
shown on the left side of the Live Preview window. This is the Inspector Mode feature of the Live Preview.

![Screenshot 2025-03-03 at 12 18 29 PM](https://github.com/user-attachments/assets/76192bab-a521-4356-8bb9-d4ec3a83c787)

In the products field, rearrange the positions of the produtcts, swap the first and the second products by dragging one in
front of the other and observe the instant change that occurs on the preview page. This is the Live updates functionality
of the Live Preview.

![Screenshot 2025-03-03 at 12 18 58 PM](https://github.com/user-attachments/assets/bac10e53-cae8-42fc-b81f-0908c0ca9c12)

If you wish, you can click Publish and publish the changes that you’ve created so that they are visible when visiting the
page directly at `https://localhost:4200/powertools-spa/en/USD/`
