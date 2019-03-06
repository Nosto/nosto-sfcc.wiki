This document outlines adding the Nosto tagging into SiteGenesis store front. Below you can find a list of template files and a code snippet what to add to a specific template file. The paths for template files given below are based on SiteGenesis so you must make sure they to add the code snippets in their relevant cartridge.

### htmlhead.isml
Adds the Nosto include script to all pages (html head). 

Path: `SiteGenesis_core/cartridge/templates/default/components/header/htmlhead.isml`

```
<iscomment>NOSTO Script Tag</iscomment>
<isinclude template="nostoHeaderScript"/>
``` 
![image](https://user-images.githubusercontent.com/15191701/53884422-385b0400-4024-11e9-91d6-ea9b06ca0a0d.png)

### pt_storefront.isml
Adds the page type tagging to the home page / front page of a store. 

Path: `SiteGenesis_core/cartridge/templates/default/content/home/pt_storefront.isml`

```
<isscript>
    var nostoHelper = require('int_nosto/cartridge/scripts/helpers/nostoHelper').getNostoHelper();
</isscript>
<isprint value="${nostoHelper.getHomePageTypeTag()}" encoding="off"/>
``` 

![image](https://user-images.githubusercontent.com/15191701/53884650-c636ef00-4024-11e9-9d15-83bf03982b3a.png)

### pt_cart.isml
Adds the page type tagging to the cart page. 

Path: `SiteGenesis_core/cartridge/templates/default/checkout/cart/pt_cart.isml`

``` 
<isscript>
    var nostoHelper = require('int_nosto/cartridge/scripts/helpers/nostoHelper').getNostoHelper();
</isscript>
<isprint value="${nostoHelper.getCartPageTypeTag()}" encoding="off"/>
``` 
![image](https://user-images.githubusercontent.com/15191701/53884769-fed6c880-4024-11e9-971f-081fe14b5c89.png)

### footer.isml
Adds cart tagging to all pages. 

Path: `SiteGenesis_core/cartridge/templates/default/components/footer/footer.isml`

```
<isscript>
	var nostoHelper = require('int_nosto/cartridge/scripts/helpers/nostoHelper').getNostoHelper();
</isscript>
<isprint value="${nostoHelper.getCustomerTags(pdict.currentCustomer)}" encoding="off"/>
<isprint value="${nostoHelper.getCartTag()}" encoding="off"/>
```

![image](https://user-images.githubusercontent.com/15191701/53884907-3b0a2900-4025-11e9-933b-3e4190d54eb9.png)

### pt_productdetails.isml
Adds product tagging to product detail pages. 

Path: `SiteGenesis_core/cartridge/templates/default/product/pt_productdetails.isml`

``` 
<isscript>
	var nostoHelper = require('int_nosto/cartridge/scripts/helpers/nostoHelper').getNostoHelper();
</isscript>
<isprint value="${nostoHelper.getProductTags(pdict.Product)}" encoding="off"/>
```

![image](https://user-images.githubusercontent.com/15191701/53884977-5e34d880-4025-11e9-90c7-42e43fb4d446.png)

