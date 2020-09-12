## Step 0.

Install spago command-line tool.
```shell
go get -u github.com/nobonobo/spago/cmd/spago
```

## Step 1.

Make Go Project.
 
```shell
mkdir project1
cd project1
go mod init project1
```

## Step 2.

Generate Top Component Template

```shell
spago new Top
```

You can see that the two files have been created.

1. top.go
2. top.html

## Step 3.

You should edit top.html and add body-tag.

top.html
```html
<body>
  <h1>Hello world!</h1>
</body>
```

## Step 4.

You should create main.go.

main.go
```shell
package main

import "github.com/nobonobo/spago"

func main() {
  spago.RenderBody(&Top{})
  select{}
}
```

## Step 5.

Run develeopment server and open http://localhost:8080/

```shell
spago server
```

You can see Web Page: "Hello world!".

## Edit and Reload.

If you edit top.html then reload browser.
You can see updated top-view.

## Finally Step.

Run deploy sub command.

```shell
spago deploy dist
```

You can see files that exported static files on `dist` folder.

For example, if these static files are provided by the AWS-S3 service, you can see your front-end application.

## That's All!

You can develop your frontend application, Enjoy!
