here I will list out all the good solutions I found during peer review
### week 1
below achieved all the function required with all the bonus.
using regexp to filter out empty.

https://mhdslm.github.io/coursera-angularjs/mod1-solution/index.html

and another one I like, and its implementation is rather simple and clean

https://ducngtuan.github.io/coursera-fs5/module1-solution/

``` javascript
     var items = $scope.lunchMenu.split(",");
     var validItems = items.filter(function(item) { return !isEmpty(item); }); //filter out empty

```
``` html

     <input id="lunch-menu" type="text" ng-model="userInput"
             placeholder="list comma separated dishes you usually have for lunch"
             ng-class="{'green-border': isEnjoyOrTooMuch(), 'red-border': isEmpty() }"
             class="form-control">
     <p class="text-info">Empty item is <u>NOT</u> considered.</p>

   <div ng-class="{'text-success': isEnjoyOrTooMuch(), 'text-danger': isEmpty() }" class="form-group message">
     {{message}}
   </div>
```