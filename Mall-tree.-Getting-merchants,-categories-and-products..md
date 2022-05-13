### Prerequisites[](#prerequisites)

To be able to navigate Mall you need to finish [integration and initialization](https://github.com/rezolved/rezolve_sdk_sampleapp_android/wiki/Core-SDK-Integration) of core sdk module.

### Getting merchants[](#merchants)

First step is to create Mall is to get list of Merchants:

```java
MerchantManager merchantManager = RezolveSDK.peekInstance().getRezolveSession().getMerchantManager();
        
merchantManager.getMerchants(context, MerchantManager.MerchantVisibility.VISIBLE, new MerchantCallback() {
    @Override
    public void onGetMerchantsSuccess(List<Merchant> merchants) {

                // you can now access list of Merchants
                Merchant merchant = merchants.get(0);
                String name = merchant.getName();
                List<String> bannerThumbs = merchant.getBannerThumbs();
                String currencyCode = merchant.getCurrencyCode();
                String currencySymbol = merchant.getCurrencySymbol();
    }

    @Override
    public void onError(@NonNull RezolveError error) {
                
    }
});
```

Sometimes, when the Merchant is no longer active it might be hidden. If user has bought something from such merchant you might still need it's details to give your user better experience. In such case you can use `MerchantManager.MerchantVisibility.HIDDEN` or `ALL`.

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

### Getting categories[](#categories)

Next step is to [get selected Merchant's root category](https://github.com/rezolved/rezolve_sdk_sampleapp_android/blob/develop/app/src/main/java/com/rezolve/sdk_sample/ProductListActivity.java#L186). Since results are paginated you need to define your `PageNavigationFilter` for both categories and products returned from this endpoint:

```java
ProductManager productManager = RezolveSDK.peekInstance().getRezolveSession().getProductManager();

PageNavigationFilter pageNavigationCategoryFilter= new PageNavigationFilter();
pageNavigationFilter.setSortBy(PageNavigationFilter.SortBy.NAME);
pageNavigationFilter.setSortDirection(PageNavigationFilter.SortDirection.ASC);
pageNavigationFilter.setItemsPerPage(PageNavigationFilter.ItemLimit.LIMIT_30);
pageNavigationFilter.setPageNumber(4);

PageNavigationFilter pageNavigationProductFilter = PageNavigationFilter.getDefault(-1); // you can also use default filter like this

productManager.getProductsAndCategories(
    merchant.getId(),
    null,
    pageNavigationCategoryFilter,
    pageNavigationProductFilter, 
    new ProductCallback() {
        @Override
        public void onGetProductsAndCategoriesSuccess(Category category) {
             Category parentCategory = category;
             List<Category> childCategories = category.getCategoryPageResult().getItems();
             List<DisplayProduct> childProducts = category.getProductPageResult().getItems();
        }

        @Override
        public void onError(@NonNull RezolveError error) {
                                
        }
    }
);
```

To get to the next level of category tree you need to make the same call, but replace second argument with selected `category.getId()`.

### Getting products[](#products)

To get `Product` details use `ProductManager.getProduct(...)` method:

```java
productManager.getProduct(
    this,
    merchant.getId(),
    category.getId(),
    selectedProduct.getId(),
    new ProductCallback() {
        public void onGetProductSuccess(Product product) {
            String title = product.getTitle();
            float price = product.getPrice();
        }

        public void onError(@NonNull RezolveError error) {
        
        }
    }
);
```

Similar as with Merchants, you can use `ProductManager.searchProducts(@NonNull final Context context, @NonNull ProductSearchData searchData, @NonNull final ProductSearchInterface productSearchInterface)` to search products by key phrase.