# SauceDemo QA Bug Report

**Test account:** `problem_user`  
**Page tested:** Products and Checkout: Your Information

## BUG-01: The same image appears for different products

**Severity:** Medium

**Steps to reproduce:**
1. Log in with the test account.
2. Open the Products page.
3. Compare the images for Sauce Labs Backpack, Sauce Labs Bike Light, and Sauce Labs Bolt T-Shirt.

**Expected result:** Each product displays its own relevant image.

**Actual result:** Different products display the same dog image.

## BUG-02: Product sorting does not change the order

**Severity:** Medium

**Steps to reproduce:**
1. Open the Products page.
2. Open the sorting menu.
3. Select a different sort option, such as Name (Z to A).
4. Check the product order.

**Expected result:** Products are reordered according to the selected option.

**Actual result:** The product order does not change.

## BUG-03: Only the first two products can be added to the cart

**Severity:** High

**Steps to reproduce:**
1. Open the Products page.
2. Add the first two products to the cart.
3. Try to add each remaining product.

**Expected result:** Every product can be added to the cart.

**Actual result:** Only the first two products can be added.

## BUG-04: Products cannot be removed from the Products page

**Severity:** Medium

**Steps to reproduce:**
1. Open the Products page.
2. Add a product to the cart.
3. Click Remove for that product on the Products page.

**Expected result:** The product is removed from the cart.

**Actual result:** The product can only be removed from the Cart page.

## BUG-05: Last Name field does not accept text during checkout

**Severity:** High

**Steps to reproduce:**
1. Add a product to the cart.
2. Open the cart and click Checkout.
3. Enter a first name.
4. Try to enter a last name.
5. Enter a postal code.

**Expected result:** The First Name, Last Name, and Zip/Postal Code fields all accept text.

**Actual result:** First Name and Zip/Postal Code accept text, but Last Name does not.