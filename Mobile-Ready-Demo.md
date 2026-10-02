## Mobile Validation

The navbar I used did not give me any issues in any of the listed mobile device resolutions listed in the Developer Tools in Firefox, so I did not need to update anything in that. I simply used the Bootstrap 5 navigation bar classes and it handled the navigation bar by itself.

However, I did have lots of issues with scrolling, which is why I included so many scrolling images in my testing. I had to make sure that only on mobile, when you scroll in the cart view(since it takes up the whole screen), it would disable scrolling in the main page but not in the cart. The solution was to make the cart view scrollable but disable scrolling for the main page on mobile. I decided to make the cart view take up the whole page rather than be a popup on mobile because it was too much information in too small of an area, and it might have made it difficult for those with slightly blurry vision.

<br />Testing the home page:<br />
<img src="https://raw.githubusercontent.com/LakkieRicardo/CS351_Project1/refs/heads/main/documentation/mobile/home-test.jpg" alt="Home Page Test" height="400">
<br />Testing that the home page scrolls:<br />
<img src="https://raw.githubusercontent.com/LakkieRicardo/CS351_Project1/refs/heads/main/documentation/mobile/home-scroll-test.jpg" alt="Home Page Scroll Test" height="400">
<br />Testing the shop page:<br />
<img src="https://raw.githubusercontent.com/LakkieRicardo/CS351_Project1/refs/heads/main/documentation/mobile/shop-test.jpg" alt="Shop Page Test" height="400">
<br />Testing that the shop page scrolls:<br />
<img src="https://raw.githubusercontent.com/LakkieRicardo/CS351_Project1/refs/heads/main/documentation/mobile/shop-scroll-test.jpg" alt="Shop Page Scroll Test" height="400">
<br />Testing that I can see the item I added to my cart:<br />
<img src="https://raw.githubusercontent.com/LakkieRicardo/CS351_Project1/refs/heads/main/documentation/mobile/cart-add-test.jpg" alt="Cart Add Test" height="400">
<br />Testing that if I add lots of items to my cart I can still scroll without scrolling the background page:<br />
<img src="https://raw.githubusercontent.com/LakkieRicardo/CS351_Project1/refs/heads/main/documentation/mobile/cart-scroll-test-1.jpg" alt="Cart Scroll Test 1" height="400">
<br />One more test:<br />
<img src="https://raw.githubusercontent.com/LakkieRicardo/CS351_Project1/refs/heads/main/documentation/mobile/cart-scroll-test-2.jpg" alt="Cart Scroll Test 2" height="400">
<br />Testing the account page:<br />
<img src="https://raw.githubusercontent.com/LakkieRicardo/CS351_Project1/refs/heads/main/documentation/mobile/account.jpg" alt="Account Page" height="400">
<br />Testing the create account page:<br />
<img src="https://raw.githubusercontent.com/LakkieRicardo/CS351_Project1/refs/heads/main/documentation/mobile/create-account.jpg" alt="Create Account Page" height="400">