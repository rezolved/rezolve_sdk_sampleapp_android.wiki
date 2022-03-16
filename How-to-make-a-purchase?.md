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

There are couple steps required before we can checkout a `Product`. In the most simple form we create a `CheckoutProduct` object which allows us to make a request for payment and delivery options and then checkout and buy:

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
Which means you should present "Size" option to the user with possible values to select: "red" or "blue". If user selects "red" you should add it to the `CheckoutProduct` using:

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
- `dropdown` - user should select single value from possible values, similar to configurable product
- `date` - user should provide a date in "YYYY-MM-DD HH:mm:ss" format, for example "2022-02-28 00:00:00"
- `field` - user can type their own text



## Payment and delivery options[](#payment-and-delivery-options)

## Checkout[](#checkout-product)

## Buy[](#buy-product)

## Add product to cart[](#cart)

### Get cart product[](#get-cart-product)

## Checkout cart[](#checkout-cart)

## Buy cart[](#buy-cart)