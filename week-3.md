I haven't started to looking at the implementation of bonus part for this assignments
but seems this works very well
it has used loadindicator
https://thejoejames.github.io/coursera-spwa-angjs-asgn/assignments/assignment3/solution/index.html


I see a cleaner implementation here
``` javascript
//it will return a promise
  service.getMatchedMenuItems = function (searchTerm) {
    return $http({
      method: "GET",
      url: (ApiBasePath + "/menu_items.json"),
    })
    .then(function (response) {
      var menuItems = response.data.menu_items;
      var foundItems = [];
      var i;
      for (i in menuItems){
      	if (menuItems[i].description.includes(searchTerm)) {
      	  foundItems.push(menuItems[i]);
      	}
      }

      return foundItems;
    })
  };

//use the promise
      var promise = MenuSearchService.getMatchedMenuItems(list.searchTerm);

      promise.then(function (result) {
        list.found = result;
      })
      .catch(function (error) {
        console.log(error);
      });


```

I also want to div into the implementation of this code. it is very user friendly, when searching, it will notify the customer the busy status.
https://hhomar.github.io/single-page-web-apps-angularjs/assignment3/

