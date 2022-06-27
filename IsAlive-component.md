## IsAlive component 

IsAslive component that is able to detect the server Scada is requests. 

### Configuration

Example:
```
<div
        id='app-isalive'
        plabel='Server is alive'
        ptime-warning=7000
        ptime-refresh=3000
        ptime-error=11000 >
</div>
```
* _plabel_ - display name
* _ptime-warning_ - in case of no reply, the time after which it shows the warning status
* _ptime-refresh_ - how often it checks if the server is responding
* _ptime-error_ - in case of no reply, the time after which it shows the error status

### API

_`{http://scadalts:8080/}api/is_alive/time`_ - checks the time from the server which is then compared by the component to the local time in the browser
