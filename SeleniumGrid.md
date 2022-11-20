## Custom node config

File = chromeonly.json
```
{
  "capabilities":
  [
    {
      "browserName": "chrome",
      "maxInstances": 10,
      "seleniumProtocol": "WebDriver"
    }
  ]
}
```

Run
```
$java -jar selenium-server-standalone-4.0.0-alpha-2.jar -role node -hub http://127.0.0.1:4444/grid/register/ -nodeConfig chromeonly.json
```

## Call from Robotframework
```
*** Keywords ***
Open with selenium grid
    Open Browser   ${URL}  
    ...  browser=${BROWSER}
    ...  remote_url=http://localhost:4444/wd/hub
    ...  desired_capabilities=browserName:chrome
```

## Working with Docker :: [Selenium Grid](https://github.com/SeleniumHQ/docker-selenium)