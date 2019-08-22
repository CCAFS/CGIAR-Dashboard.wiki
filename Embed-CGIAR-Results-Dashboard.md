## Setup
Create a new element of the dashboard where you’d like to embed in the `<body>`.
```html
<div id="dashboard-embed"></div>
```

Before close the `</body>` include the following script
```html
<!-- CGIAR Results Dasboard Widget Script -->
<script src="{{ BASE_URL }}/widget/main.js" charset="utf-8"></script>
<script type="text/javascript">
  // Init Widget
  resultsDashboardWidget.init({
    el: 'dashboard-embed'
  });
</script>
```
## Options

| Parameter     | Default Value |
| ------------- |:-------------:|
| currentSection      | '' |
| displayNav      | false |

## Methods