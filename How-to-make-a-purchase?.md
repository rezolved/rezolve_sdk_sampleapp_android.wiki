## Products[](#products)
### Simple product[](#simple-product)

There are couple steps required before we can checkout a `Product`. In the most simple form we create a `CheckoutProduct` object which allows us to make a request for payment and delivery options and then checkout and buy:

```java
CheckoutProduct checkoutProduct = new CheckoutProduct();
checkoutProduct.setId(product.getId());
checkoutProduct.setQty(quantity);
```

### Complex Product[](#complex-product)
Product might have two types of options: configurable and custom. 

Configurable options like size or color are pre-determined, based on RCE Product setup. These options might affect price.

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