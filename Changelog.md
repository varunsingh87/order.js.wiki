## _1/16/19_

Today, I made it a goal to fix the bug where when you order the price is always 0 (the one I created because of an enhancement). At first, it was one price for every order, **regardless of quantity**. Now, I am trying to change that. I started off by creating a reduce function, but the functions had no return values, so I could not manipulate them. Then I tried return `mealCount` or `sideCount`. This would also not work, but I was getting closer. Finally, I used ES6 [short-hand property values](http://2ality.com/2014/06/es6-multiple-return-values.html) by turning every return value into an object with the meal-type and the count and I would use an if statement. But I wanted to make it even smaller. I made two reduce statements like so

	const mealCount = orders.reduce((av, cv) => {
		cv.sideCount = 0;
		return cv.mealCount + av;
	});
	const sideCount = orders.reduce((av, cv) => {
		cv.mealCount = 0;
		return cv.sideCount + av;
	});

The only difference in the real code is that `av` and `cv` are switched. I did not notice this mistake, so I checked out the Array.reduce method documentation. I realized I had them switched!!

## _1/29/19_

I have made a few notable changes. 
* All console.log statements have been replaced with the `print()` function so I don't redefine the method - this separates the production messages from the debugging and developer messages. 
* I have solved the bug that was identified on <a href = "#11619">1/16/2019</a>
   - For each Food Ordering Function, an object is returned assigning the quantity passed in to the `mealCount`, `sideCount`, or `drinkCount` property, like so:
```
return {mealCount: quantity};
```
   - Outside, the `Array.prototype.reduce()` method is used on the `orders` parameter of `groupOrder()` 3 times (for each counter). Inside this, an object is returned that accumulates the values. This is finally passed into the `getTotal()` function which in turn passes it into the `getSubTotal()` and `getTax()` function. 
```
if (typeof orders === 'object') { // If the array is initialized, do this
	let mealCount = orders.reduce((av, cv) => {
		if (cv.hasOwnProperty('mealCount')) {
			return {mealCount: av.mealCount + cv.mealCount};
		}
		return {mealCount: av.mealCount + 0};
	}, {mealCount: 0}).mealCount;
	mealCount = isNaN(mealCount) ? 0 : mealCount;
	let sideCount = orders.reduce((av, cv) => {
		if (cv.hasOwnProperty('sideCount')) {
			return {sideCount: cv.sideCount + av.sideCount};
		}
		return {sideCount: av.sideCount + 0};
	}, {sideCount: 0}).sideCount;
	sideCount = isNaN(sideCount) ? 0 : sideCount;
	let drinkCount = orders.reduce((av, cv) => {
		if (cv.hasOwnProperty('drinkCount')) {
			return {drinkCount: cv.drinkCount + av.drinkCount};
		}
		return {drinkCount: av.drinkCount + 0};
	}, {drinkCount: 0}).drinkCount;
	drinkCount = isNaN(drinkCount) ? 0 : drinkCount;
	const total = getTotal(mealCount, sideCount, drinkCount);
	print(`\nYour total is \$${total}. \nEnjoy your meal!\n\n`);
}
```

## _2/15/19_

Introducing discounts! Now, there are three new functions: `giveDiscount()`, `showDiscountPicture()`, and `findSeason()`. 
`findSeason()` is a function taken from a stack overflow question that determines the equinox. 
`giveDiscount()` returns 80% of the first argument passed.
`showDiscountPicture()` uses the DOM to manipulate the HTML into showing the picture. It is only called when the season is winter

## _2/19/19_

I added a disclaimer. Hopefully, I will release by the end of the week. For the disclaimer, because I could not access the footer, and none of the scripts matched the relevance of the task I was trying to complete, I made a new file called `unaccessibleContent.js`. Right now, it only has three lines of code:
- The window.onload method
- Inside the block of this property function, I accessed the only element with class 'site-footer,' which was the footer tag. Then, I used a binary operation on the `innerHTML` property of the element. I added a `<span>` tag with a class of 'site-footer-disclaimer,' following the pattern. 

Then, I added a CSS rule for `.site-footer-disclaimer` in additions.css:
```
.site-footer-disclaimer {
    display: block;
}
```
TTFN