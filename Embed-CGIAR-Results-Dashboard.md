# Setup
Create a `div` element of the dashboard where you’d like to embed
```html
<div id="dashboard-embed"></div>
```

To initialize, include the following script at the end of the `body`. 
The `BASE_URL` for the testing environment is `http://52.45.180.6/resultsDashboardDev/public`

```html
<script src="{{ BASE_URL }}/widget/main.js" charset="utf-8"></script>
<script type="text/javascript">
  var widget = new ResultsDashboardWidget('dashboard-embed');
</script>
```
# Options
It can be initialised with the following options.

```javascript
var widget = new ResultsDashboardWidget('dashboard-embed', {
  currentSection: 'publications', // Default ''
  displayNav: true // Default false
});
```

# Methods

**getSections** Get CGIAR Results Dashboard available sections
```javascript
widget.getSections();
```
_Output example:_  `["home","innovations","partnerships","capDev","publications","policies","altmetrics"]`


**changeSection {String}** Change CGIAR Dashboard section
```javascript
widget.changeSection('publications');
```


**displayNav {Boolean}** Display horizontal navigation main menu
```javascript
widget.displayNav(true);
````
