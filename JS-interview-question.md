1. What is the result of the following code? Explain your answer.

    ````javascript
var fullname = 'John Doe';
var obj = {
   fullname: 'Colin Ihrig',
   prop: {
      fullname: 'Aurelio De Rosa',
      getFullname: function() {
         return this.fullname;
      }
   }
};
 
console.log(obj.prop.getFullname());
 
var test = obj.prop.getFullname;
 
console.log(test());

    ````

1. Fix the previous question’s issue so that the last console.log() prints `Aurelio De Rosa`.

1. What’s the result of executing this code and why.

    ````javascript
function test() {
   console.log(a);
   console.log(foo());
    
   var a = 1;
   function foo() {
      return 2;
   }
}
 
test();
    ````

1. Consider the following code:
    ````javascript
(function() {
   var a = b = 5;
})();
 
console.log(b);
    ````
    What will be printed on the console?


1. Define a repeatify function on the String object. The function accepts an integer that specifies how many times the string has to be repeated. The function returns the string repeated the number of times specified. For example:

    ````js
console.log('hello'.repeatify(3));
    ````
    Should print `hellohellohello`.

1. Code Design: Create a photo widget

    - Feed endpoint: https://api.flickr.com/services/feeds/photos_public.gne?format=json
    - You have 30 mins to work on it, if you need longer time please let us know.
    - You choice of any framework to use, such as jQuery, AngularJS, etc. You don't have too if you prefer not.
    - The application needs to display the image, title, description of each item.
    - You can use bootstrap CSS if you'd like, but it is not required.
    - You can use [JS fiddle](http://jsfiddle.net/) or any other text editor of your choice to demonstrate your code
    - User can click on each item and they will be brought to the `link` URL of each item.