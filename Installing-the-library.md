This guide will walk you through the steps for adding the Contentful SAP Composable Storefront Library to an existing SAP Composable Storefront application. 

**This guide assumes that you already have access to instances of SAP Commerce Cloud and SAP Composable Storefront, and a Contentful space that has been configured using the provided impex files.**

_Note: The following library structure has been tested with Composable Storefront v2211.43 and v221121.1 - v2211.7._

### Repository Structure
The code repository should have the following structure:

```bash
composable-storefront-integration-library/
├── assets
│   └── translations
│       ├── de
│       │   ├── index.ts
│       │   ├── order.json
│       │   └── product.json
│       ├── en
│       │   ├── index.ts
│       │   ├── order.json
│       │   └── product.json
│       └── translations.ts
├── cms
│   ├── adapters
│   │   ├── contentful-cms-component.adapter.ts
│   │   ├── contentful-cms-component-adpater.spec.ts
│   │   ├── contentful-cms-page-adapter.spec.ts
│   │   ├── contentful-cms-page.adapter.ts
│   │   └── converters
│   │       ├── components
│   │       │   ├── contentful-cms-banner-component-normalizer.spec.ts
│   │       │   ├── contentful-cms-banner-component-normalizer.ts
│   │       │   ├── contentful-cms-navigation-component-normalizer.spec.ts
│   │       │   ├── contentful-cms-navigation-component-normalizer.ts
│   │       │   ├── contentful-cms-product-carousel-component-normalizer.spec.ts
│   │       │   └── contentful-cms-product-carousel-component-normalizer.ts
│   │       ├── contentful-cms-component-normalizer.spec.ts
│   │       ├── contentful-cms-component-normalizer.ts
│   │       ├── contentful-cms-page-normalizer.spec.ts
│   │       └── contentful-cms-page-normalizer.ts
│   └── contentful-cms.module.ts
├── core
│   ├── decorators
│   │   ├── contentful-component-decorator.spec.ts
│   │   ├── contentful-component-decorator.ts
│   │   └── index.ts
│   ├── services
│   │   ├── contentful-angular.service.spec.ts
│   │   ├── contentful-angular.service.ts
│   │   ├── contentful-live-preview.service.spec.ts
│   │   ├── contentful-live-preview.service.ts
│   │   ├── contentful-restrictions.service.spec.ts
│   │   ├── contentful-restrictions.service.ts
│   │   └── contentful.service.ts
│   ├── content-types.ts
│   ├── contentful-core.module.ts
│   ├── helpers.ts
│   ├── public_api.ts
│   ├── type-guards.spec.ts
│   └── type-guards.ts
├── import-export
│   ├── flexfields-demo-data-export
│   │   └── ...
│   ├── flexfields-demo-data-import
│   │   └── ...
│   ├── powertools-demo-data-export
│   │   └── ...
│   └── powertools-demo-data-import
│       └── ...
├── root
│   ├── config
│   │   ├── contentful-config.ts
│   │   └── default-contentful-config.ts
│   ├── contentful-root.module.ts
│   ├── feature-name.ts
│   ├── index.ts
│   └── public_api.ts
├── schematics
|   ├── add-contentful
|   └── collection.json
├── contentful-cms-feature.module.ts
├── contentful.module.ts
├── LICENSE.txt
├── ng-package.json
├── NOTICE.txt
├── package.json
├── public_api.ts
├── README.md
├── renovate.json
├── tsconfig.eslint.json
└── tsconfig.json
```

### Integrating Composable Storefront and Contentful

1.  Install the contentful libraries within your Composable Storefront Angular app  
    `npm install contentful @contentful/live-preview`
    
2.  In the `src/app` folder within your Composable Storefront application, create a `contentful` folder and place copies of the following items from `composable-storefront-integration-library` within it.

    - `assets` directory
    - `cms` directory
    - `core` directory
    - `root` directory
    - `contentful.module.ts` file

3.  Create a `contentful` folder in the `src/app/spartacus/features` folder in your app and place a copy of the `contentful-cms-feature.module.ts` file from `composable-storefront-integration-library` within it.
    
4.  In the `src/app/spartacus/features/spartacus-features.module.ts` file, add the following imports and update the module configuration as shown below.
    ```js
    import { NgModule } from '@angular/core';
    // ... other imports
    import { ContentfulCmsModule } from '../../../contentful/cms/contentful-cms.module';
    import { ContentfulCoreModule } from '../../../contentful/core/contentful-core.module';
    import { contentfulTranslationChunksConfig, contentfulTranslations } from '../../../contentful/assets/translations/translations';
    import { CONTENTFUL_FEATURE, ContentfulRootModule } from '../../../contentful/root';
    ```
    ```
    @NgModule({
      declarations: [],
      imports: [
        AuthModule.forRoot(),
        // .. other imports
        ContentfulRootModule, 
        ContentfulCmsModule,
        ContentfulCoreModule,
      ],
      providers: [
        provideConfig(<CmsConfig>{
          featureModules: {
            [CONTENTFUL_FEATURE]: {
              module: () => import('../../../contentful/contentful.module').then((m) => m.ContentfulModule),
            },
          },
          cmsComponents: {}, // custom components
        }),
        provideConfig(<I18nConfig>{
          i18n: {
            resources: contentfulTranslations,
            chunks: contentfulTranslationChunksConfig,
          },
        }),
      ],
    })
    export class SpartacusFeaturesModule { } 	
    ```

7.  In the `src/app/spartacus/spartacus-configuration.module.ts` file, import `ContentfulConfig` and add the following configuration to the `providers` array .
    ```js
    import { ContentfulConfig } from '../contentful/root/config/contentful-config';
    ```
    
    ```js
    provideConfig(<ContentfulConfig>{
      contentful: {
        spaceId: {{YOUR_SPACE_ID}},
        accessToken: {{YOUR_ACCESS_TOKEN}},
        previewAccessToken: {{YOUR_PREVIEW_ACCESS_ID}},
        environment: {{YOUR_ENVIRONMENT}},
        deliveryApiUrl: 'cdn.contentful.com',
        previewApiUrl: 'preview.contentful.com',
        slugMapping: {
          '^organization/units/[a-zA-Z0-9]+$': 'organization/units',
          '^organization/account-summary/details/[a-zA-Z0-9]+$': 'organization/account-summary/details',
          '^my-account/saved-cart/[a-zA-Z0-9]+$': 'my-account/saved-cart',
          '^my-account/order/[a-zA-Z0-9]+$': 'my-account/order',
          '^my-account/order/cancel/confirmation/[a-zA-Z0-9]+$': 'my-account/order/cancel/confirmation',
          '^my-account/order/cancel/[a-zA-Z0-9]+$': 'my-account/order/cancel',
          '^my-account/support-ticket/[a-zA-Z0-9]+$': 'my-account/support-ticket',
          '^my-account/unitLevelOrderDetails/[a-zA-Z0-9]+$': 'my-account/unitLevelOrderDetails',
          '^my-account/order/return/confirmation/[a-zA-Z0-9]+$': 'my-account/order/return/confirmation',
          '^my-account/order/return/[a-zA-Z0-9]+$': 'my-account/order/return',
          '^my-account/return-request/[a-zA-Z0-9]+$': 'my-account/return-request',
          '^my-account/quote/[a-zA-Z0-9]+$': 'my-account/quote',
        },
      },
    }),
    ```
    
    - Fill in `YOUR_SPACE_ID`, `YOUR_ACCESS_TOKEN`, `YOUR_PREVIEW_ACCESS_ID` and `YOUR_ENVIRONMENT`  
        **Note:** *You should’ve created accessToken and previewToken (Content Delivery and Content Preview) during the Contentful setup, as described in [Setting up the Contentful Access Tokens](#setting-up-the-contentful-access-tokens)*
    - Observe the slug map  
        In Composable Storefront, pages with dynamic paths (e.g., Order Details pages) include a page ID in the URL. To fetch the correct page from Contentful, a slug map is used to match the dynamic page paths to their corresponding slugs. You can extend the slug mapping configuration by adding custom mappings for your own dynamic pages. This allows you to correctly fetch pages from Contentful that follow a unique URL pattern.
    
8.  Edit the following `tsconfig.json` file settings to enable module compatibility between Angular 21 and the Contentful JavaScript libraries: 
    - Set `compilerOptions/isolatedModules` to `false` 
    - Set `compilerOptions/moduleResolution` to `bundler` 
    
9.  Run the app using  
    `npm start`

10. Log in to your Contentful account and navigate to the space you configured for this integration. Open the homepage for your site and click the button labeled "Open Live Preview" in the panel on the right side of the screen.

11. Update the page, or one of the components on the page, and publish the change. Navigate to the "live" version of the page in a separate browser tab or window and verify that your change is visible on the page.