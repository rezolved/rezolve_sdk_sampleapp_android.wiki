## Prerequisites[](#prerequisites)

Buying products or carts requires payment module dependency:

```java
dependencies {
    def rezolveSdkVersion = "3.2.0"
    implementation "com.rezolve.sdk:payment-android:$rezolveSdkVersion"
    // ...
}
```

## Simple product[](#simple-product)

There are couple of steps required before we can checkout a `Product`. In the most simple form we create a `CheckoutProduct` object which allows us to make a request for payment and delivery options and then checkout and buy:

```java
CheckoutProduct checkoutProduct = new CheckoutProduct();
checkoutProduct.setId(product.getId());
checkoutProduct.setQty(quantity);
```

## Complex Product[](#complex-product)
Product might have two types of options: configurable and custom. 

### Configurable options[](#configurable-options)
Configurable options like size or color are pre-determined, based on RCE Product setup. These options might affect price.

```java
List<Option> options = product.getOptions();

Option option = options.get(0);

String optionCode = option.getCode();
String optionLabel = option.getLabel();
List<OptionValue> values = option.getValues();
```

The payload for configurable options might look like this:

```json
"options": [
        {
            "code": "color",
            "extra_info": "",
            "label": "Color",
            "values": [
                {
                    "label": "red",
                    "value": "227"
                },
                {
                    "label": "blue",
                    "value": "228"
                }
            ]
        }
    ]
```
Which means you should present option label "Color" to the user with possible values to select: "red" or "blue". If user selects "red" you should add it to the `CheckoutProduct` using:

```java
checkoutProduct.addConfigurableOption(code, value);
```

so in the example above it means:

```java
checkoutProduct.addConfigurableOption("color", 227);
```

If `Product` has more than one configurable option, for example "size" and "color" it gets a little bit more complicated. For example, if you have created product "shoes" with sizes: "7 UK" and "8 UK" and colors: "red" and "blue" in reality you have 4 different products:
- Shoes 7 UK, red
- Shoes 8 UK, blue
- Shoes 7 UK, red
- Shoes 8 UK, blue

These combinations can be looked up in `product.getOptionsAvailable();`.

Each of these variants can have different price. Prices for each variant are provided in `product.getPriceOptions();`.

### Custom options[](#custom-options)
Custom options don't affect the price. There are 3 types:
- `drop_down` - user should select single value from possible values, similar to configurable product
- `date` - user should provide a date in "YYYY-MM-DD HH:mm:ss" format, for example "2022-02-28 00:00:00"
- `field` - user can type their own text

When user has selected custom option, you should provide it to the `CheckoutProduct` object:

```java
CustomConfigurableOption cco = new CustomConfigurableOption();
cco.setOptionId(customOption.getOptionId());
cco.setValue(selectedValue);

checkoutProduct.addCustomConfigurableOption(product, cco);
```

## Payment and delivery options[](#payment-and-delivery-options)

Once you have your `CheckoutProduct` it's time to get delivery and payment methods.

```java
RezolveSDK.peekInstance().getRezolveSession().getPaymentOptionManager().getProductOptions(checkoutProduct, merchantId, new PaymentOptionCallback() {
            @Override
            public void onProductOptionsSuccess(PaymentOption paymentOption) {
                List<SupportedDeliveryMethod> supportedDeliveryMethods = paymentOption.getSupportedDeliveryMethods();
                List<SupportedPaymentMethod> supportedPaymentMethods = paymentOption.getSupportedPaymentMethods();
            }

            @Override
            public void onError(@NonNull RezolveError error) {
                
            }
});
```

First, let's talk about payment methods.

```java
SupportedPaymentMethod supportedPaymentMethod = supportedPaymentMethods.get(index);
String type = supportedPaymentMethod.getType();
```

`type` parameter describes payment provider configured for certain `Merchant`. For some, multiple types are available. Some virtual products might be available for free and some stores might allow paying in cash with store pickup. In most basic scenario it will be simple credit card payment, but it can also contain external payment providers.

When user has selected payment method you can display related delivery methods. Some methods are not possible with certain methods of payment. List of available delivery options for payment method are listed here:

```java
List<String> supportedDelivery = supportedPaymentMethod.getPaymentMethodData().getSupportedDelivery(); // 'flatrate' for delivery to certain address. 'storepickup' for pickup in store.
```

Sometimes, even though certain delivery method is enabled for payment provider, it might be possible for a Merchant to execute it. To check what delivery methods are available for a Merchant you can check `SupportedDeliveryMethod`'s carrier codes:

```java
SupportedDeliveryMethod supportedDeliveryMethod = supportedDeliveryMethods.get(index);
ShippingMethod shippingMethod = supportedDeliveryMethod.getShippingMethod();
String carrierCode = shippingMethod.getCarrierCode(); // 'flatrate' or 'storepickup'
```

If user has selected `flatrate` delivery they should now select one of their [previously created addresses](https://github.com/rezolved/rezolve_sdk_sampleapp_android/wiki/Adding-phones,-delivery-and-payment-methods). With that you can create `DeliveryUnit` object required for checkout:

```java
DeliveryUnit deliveryUnit = new DeliveryUnit(supportedPaymentMethod, addressId);
```

If user has selected `storepickup` delivery you should display list of available stores, where user can pick up their order. Storedetails can be found here:

```java
StoreDetails storeDetails = supportedDeliveryMethod.getShippingDetails().getStoreDetails();
```

If user has selected a store, you should create `DeliveryUnit` with store id:

```java
DeliveryUnit deliveryUnit = new DeliveryUnit(supportedPaymentMethod, Integer.valueOf(shippingMethod.getExtensionAttributes().get(0).getValue()));
```

## Checkout[](#checkout-product)

To checkout product you need to create `CheckoutBundleV2` object:

```java
CheckoutBundleV2 checkoutBundleV2 = CheckoutBundleV2.createProductCheckoutBundleV2(
                        merchantId,
                        paymentOption.getId(),
                        checkoutProduct,
                        supportedPaymentMethod,
                        deliveryUnit,
                        phoneId
);

CheckoutManagerV2 checkoutManagerV2 = RezolveSDK.peekInstance().getRezolveSession().getCheckoutManagerV2();

checkoutManagerV2.checkoutProductOption(checkoutBundleV2, new CheckoutV2Callback() {
            @Override
            public void onProductOptionCheckoutSuccess(Order order) {
                String orderId = order.getOrderId();
                float finalPrice = order.getFinalPrice();
                List<PriceBreakdown> priceBreakdowns = order.getBreakdowns();
            }

            @Override
            public void onError(@NonNull RezolveError error) {
                
            }
});
```

`Order` object will contain final price and price breakdown, for example:

```json
"price_breakdown": [
        {
            "amount": 30,
            "type": "unit"
        },
        {
            "amount": 10,
            "type": "shipping"
        },
        {
            "amount": 0,
            "type": "tax"
        },
        {
            "amount": 0,
            "type": "discount"
        }
    ]
```

## Buy[](#buy-product)

If user decided to pay with credit card, create payment request. `PaymentCardId` was assigned to each payment card [created earlier](https://github.com/rezolved/rezolve_sdk_sampleapp_android/wiki/Adding-phones,-delivery-and-payment-methods). `Cvv` security code will be encrypted before sending it to Rezolve backend. If user has selected other payment method, the `PaymentRequest` should be `null`.

```java
PaymentRequest paymentRequest = checkoutManagerV2.createPaymentRequest(paymentCardId, cvv);

checkoutManagerV2.buyProduct(
                paymentRequest,
                checkoutBundleV2,
                orderId,
                rezolveLocation,
                new CheckoutV2Callback() {
                    @Override
                    public void onProductOptionBuySuccess(OrderSummary orderSummary) {
                        String orderId = orderSummary.getOrderId();
                    }

                    @Override
                    public void onError(@NonNull RezolveError error) {
                        
                    }
                }
);
```

At this point the request to purchase a product was placed. But, since some of the payment methods are asynchonous, some require more interaction from the user (confirmation of 3ds payments, payments via external systems, etc) we advise to check the transaction status by requesting latest orders with `UserActivityManager`. **//TODO: add relevant link when RR-5765 is done**

## Add product to cart[](#cart)

```java
checkoutManagerV2.addProductToCart(checkoutProduct, merchantId, new AddProductToCartInterface() {
            @Override
            public void onAddProductsToCartSuccess(@NonNull CartDetails cartDetails) {
                
            }

            @Override
            public void onError(@NonNull RezolveError rezolveError) {

            }
        });
```

### Get cart product[](#get-cart-product)

Each `Merchant` will have separate cart. You can get list of carts with `getCarts` method:

```java
checkoutManagerV2.getCarts(new GetCartsInterface() {
            @Override
            public void onGetCartsSuccess(@NonNull List<CartDetails> list) {
                CartDetails cartDetails = list.get(index);
                String merchantId = cartDetails.getMerchantId();
                List<CheckoutProduct> checkoutProducts = cartDetails.getProducts();
            }

            @Override
            public void onError(@NonNull RezolveError rezolveError) {

            }
        });
```

If you want to get details of a product from the cart you can use `ProductManager.getCartProduct()` method:

```java
RezolveSDK.peekInstance().getRezolveSession().getProductManager().getCartProduct(
                merchantId,
                checkoutProduct.getId(),
                new ProductCallback() {
                    @Override
                    public void onGetProductSuccess(Product product) {
                        
                    }

                    @Override
                    public void onError(@NonNull RezolveError error) {
                        
                    }
                }
);
```

## Checkout cart[](#checkout-cart)

Cart checkout is very similar to product checkout, but instead of `CheckoutProduct` you need to provide `cartId`. First get payment and delivery options for your cart, then select relevant options and checkout cart:

```java
RezolveSDK.peekInstance().getRezolveSession().getPaymentOptionManager().getCartOptions(
                merchantId,
                cartId,
                new PaymentOptionCallback() {
                    @Override
                    public void onCartOptionsSuccess(List<PaymentOption> paymentOptions) {
                        PaymentOption paymentOption = paymentOptions.get(0);
                    }

                    @Override
                    public void onError(@NonNull RezolveError error) {
                        
                    }
                }
        );

CheckoutBundleV2 checkoutBundleV2 = CheckoutBundleV2.createCartCheckoutBundleV2(
                merchantId,
                paymentOption.getId(),
                cartId,
                phoneId,
                supportedPaymentMethod,
                deliveryUnit
);

checkoutManagerV2.checkoutCartOption(checkoutBundleV2, new CheckoutV2Callback() {
            @Override
            public void onCartOptionCheckoutSuccess(Order order) {
                String orderId = order.getOrderId();
            }

            @Override
            public void onError(@NonNull RezolveError error) {
                
            }
        });
```

## Buy cart[](#buy-cart)

```java
checkoutManagerV2.buyCart(
                paymentRequest,
                checkoutBundleV2,
                orderId,
                rezolveLocation,
                new CheckoutV2Callback() {
                    @Override
                    public void onProductOptionBuySuccess(OrderSummary orderSummary) {
                        
                    }

                    @Override
                    public void onError(@NonNull RezolveError error) {
                        
                    }
                }
);
```

## Abort purchase[](#abort-purchase)

If payment method selected by the user requires additional steps, user might fail to complete the purchase. When you're notified of such event, use `abortPurchase` method to let Rezolve systems know that the payment has failed.

```java
checkoutManagerV2.abortPurchase(
                orderId,
                new CheckoutV2Callback() {
                    @Override
                    public void onPurchaseAbortSuccess() {
                        
                    }

                    @Override
                    public void onError(@NonNull RezolveError error) {
                        
                    }
                }
);
```