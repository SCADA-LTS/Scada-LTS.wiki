# Vue.js additional components for Scada-LTS Graphical Views

Graphical View is a page where user can define the custom "panels" that can represent some real-life scenarios. Adding "Simple Points Components" user is able to monitor specific point values. Most of the components could be added using "select-box" and just adding them to the View but there is a second type of the components. Those are the Vue.js components that could be attached to Graphical View using specific HTML tag ID. If Vue renderer find that specific tag it will try to embed related component into that place. To do that just add HTML component and type one of the following examples:

## List of components:

| Component | HTML Tag | Description |
| --- | --- | --- |
| [IsAlive](https://github.com/SCADA-LTS/Scada-LTS/wiki/IsAlive-component) | <div id="app-isalive" .../> | Check the connection to Scada-LTS server |
| [IsAlive2 (WatchDog)](https://github.com/SCADA-LTS/Scada-LTS/tree/release/2.6.12/scadalts-ui/src/components/graphical_views/watchdog) | <div id="app-isalive2" .../> | Advanced condition check of Scada-LTS application |
| AutoManual CMP | <div id="app-cmp-X" .../> | Render state based on the provided configuration |
| [AutoManual v2](https://github.com/SCADA-LTS/Scada-LTS/blob/release/2.6.10/scadalts-ui/src/components/graphical_views/cmp2/README.md) | <div id="app-cmp2-X" .../> | Improved CMP component  |
| [Modern Chart](https://github.com/SCADA-LTS/Scada-LTS/blob/develop/scadalts-ui/src/components/amcharts/readme.md) | <div id="chart-line-X" .../> | Renponsive AmChart JavaScript chart |
| [Modern Range Chart](https://github.com/SCADA-LTS/Scada-LTS/blob/develop/scadalts-ui/src/components/amcharts/readme.md) | <div id="chart-range-X" .../> | Chart for browsing point values from specific time period |
| [SVG Synoptic Panel](https://github.com/SCADA-LTS/Scada-LTS/blob/develop/scadalts-ui/src/views/SynopticPanel/README.md), [User manual](https://github.com/SCADA-LTS/Scada-LTS/wiki/Synoptic-Panel-%5BSVG%5D) | Not applicable | Creating views based on SVG graphic files|


## Example project
If you want to see how to configure specific component you can open the following [Tutorial Scenario](https://github.com/SCADA-LTS/Scada-LTS/tree/examples/doc/examples/components) with ready to use examples. 


