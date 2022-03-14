### Prerequisites[](#prerequisites)

To be able to navigate Mall you need to finish [integration and initialization](https://github.com/rezolved/rezolve_sdk_sampleapp_android/wiki/Core-SDK-Integration) of core sdk module.

### Getting merchants[](#merchants)

First step is to create Mall is to get list of Merchants:

```java
MerchantManager merchantManager = RezolveSDK.peekInstance().getRezolveSession().getMerchantManager();
        
merchantManager.getMerchants(context, MerchantManager.MerchantVisibility.VISIBLE, new MerchantCallback() {
    @Override
    public void onGetMerchantsSuccess(List<Merchant> merchants) {
                
    }

    @Override
    public void onError(@NonNull RezolveError error) {
                
    }
});
```

Sometimes, when the Merchant is no longer active it might be hidden. If user has bought something from such merchant you might still need it's details to give your user better experience. In Such case you can use `MerchantManager.MerchantVisibility.HIDDEN` or `ALL`.

`Merchant` object contains bunch of parameters which can be used to show it to the user. For reference please visit our SDK Doxygen documentation.

### Search merchants[](#search-merchants)

As an alternative you can get `Merchant` object by using the search feature:

```java
RezolveLocation rezolveLocation = new RezolveLocation(latitude, longitude);

MerchantSearchData merchantSearchData = new MerchantSearchData(
        "search phrase",
        MerchantSearchOrderBy.LOCATION,
        SearchDirection.ASC,
        page,
        itemsPerPage,
        rezolveLocation
);

merchantManager.searchMerchants(context, merchantSearchData, new MerchantSearchInterface() {
            @Override
            public void onSearchMerchantsSuccess(MerchantSearchResult merchantSearchResult) {
                List<Merchant> merchants = merchantSearchResult.getMerchants()
            }

            @Override
            public void onError(@NonNull RezolveError rezolveError) {

            }
        });
```

### Getting root category[](#root-category)

Next step is to [get selected Merchant's root category](https://github.com/rezolved/rezolve_sdk_sampleapp_android/blob/develop/app/src/main/java/com/rezolve/sdk_sample/ProductListActivity.java#L186):

```java
ProductManager productManager = RezolveSDK.peekInstance().getRezolveSession().getProductManager();

productManager.getProductsAndCategories(
    merchant.getId(),
    null,
    PageNavigationFilter.getDefault(-1),
    PageNavigationFilter.getDefault(-1), 
    new ProductCallback() {
        @Override
        public void onGetProductsAndCategoriesSuccess(Category category) {
                                
        }

        @Override
        public void onError(@NonNull RezolveError error) {
                                
        }
    }
);
```