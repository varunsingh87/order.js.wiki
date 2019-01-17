_1/16/19_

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

