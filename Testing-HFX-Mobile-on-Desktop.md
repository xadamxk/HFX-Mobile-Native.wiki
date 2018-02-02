Because I never set up a proxy to bypass CORS, it is required to run a browser with disabled web security.
After the web security is disabled, you can then run local host and test the application.

Example:
`Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome --disable-web-security --user-data-dir=/Users/xadamxk`

Build: ionic cordova build ios
Run: ionic serve