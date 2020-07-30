https://cran.r-project.org/doc/manuals/R-admin.html 

# Gallery
https://shiny.rstudio.com/gallery/

# shiny and ui.R
https://shiny.rstudio.com/articles/layout-guide.html 

### 'Tabsets' - får tabbar eller flikar
### Fluid Grid System 

# load data

1. read.table
2. read.csv

# chris beely page
https://chrisbeeley.net/?p=696

# base graphics and ggplot2
https://cran.r-project.org/web/views/Graphics.html

## ggplot2 , will use the mpg dataset the comes with the ggplot2-package
1. install.packages("ggplot2")
2. library(ggplot2)

### datasets
1. mpg -> cars
2. longley (us only ?)


**mpg** 
```
# A tibble: 234 x 11
   manufacturer model      displ  year   cyl trans      drv     cty   hwy fl    class  
   <chr>        <chr>      <dbl> <int> <int> <chr>      <chr> <int> <int> <chr> <chr>  
 1 audi         a4           1.8  1999     4 auto(l5)   f        18    29 p     compact
 2 audi         a4           1.8  1999     4 manual(m5) f        21    29 p     compact
 3 audi         a4           2    2008     4 manual(m6) f        20    31 p     compact
 4 audi         a4           2    2008     4 auto(av)   f        21    30 p     compact
 5 audi         a4           2.8  1999     6 auto(l5)   f        16    26 p     compact
 6 audi         a4           2.8  1999     6 manual(m5) f        18    26 p     compact
 7 audi         a4           3.1  2008     6 auto(av)   f        18    27 p     compact
 8 audi         a4 quattro   1.8  1999     4 manual(m5) 4        18    26 p     compact
 9 audi         a4 quattro   1.8  1999     4 auto(l5)   4        16    25 p     compact
10 audi         a4 quattro   2    2008     4 manual(m6) 4        20    28 p     compact
```

we will use the table() command to count the number of each type of car ('class'). <p>

`table(mpg$class)` <p>
`2seater    compact    midsize    minivan     pickup subcompact        suv `
         5         47         41         11         33         35         62 

`barplot(table(mpg$class), main="Base graphics")`

```
plot(x = 1947 : 1962, y=longley$GNP, type="l", 
     xlab = "Year" ,main = "Base graphics")
```

?plot -> "l" for lines,

```
ggplot(longley, aes(x=1947:1962,y=GNP))+geom_line()+xlab("Year")+ggtitle("ggplot2")
```

# installing shiny

```
library(shiny)
runExample("01_hello")
```

alla exempel -> runExample() 

## tutorials 
1. http://rstudio.github.io/shiny/tutorial/ (deprecated)
2. https://shiny.rstudio.com/


# Interactive Shiny documents in RMarkdown 

## problems related to pandoc?
For more on installing Pandoc onLinux, Windows, or Mac, go to pandoc.org/installing.html. <p>

https://gist.github.com/ChrisBeeley/ab916ac1cf19cb144194 


## Shiny , ui.R and server.R

### ui.R (1)
```
library(shiny) #load shiny at beginning of both scripts

fluidPage(
  titlePanel("Minimal Application"),
  sidebarLayout(
    sidebarPanel(
      textInput(inputId = "comment",
                label ="Say something",
                value ="")),
    mainPanel(
      h3("This is you saying it"),
      textOutput("textDisplay")
    )
    )
  )
```

### ui.R (2)
```
shinyUI(fluidPage( # flexible layout function
  
  # Title
  titlePanel("Minimal application"),
  
  sidebarLayout(  # standard inputs on sidebar, outputs in main area layout
    sidebarPanel( # sidebar configuration
      textInput(inputId = "comment",      # this is the name of the
                # variable- this will be passed to server.R
                label = "Say something?", # display label for the variable
                value = ""                # initial value
                
      )),
    
    # Show a plot of the generated distribution
    mainPanel( # main output configuration
      h3("This is you saying it"), # title with HTML helper
      textOutput("textDisplay")    # this is the name of the output
      # element as defined in server.R
    )
  )
))
```
### server.R (1) 

```
library(shiny) #load shiny at beginning of both scripts

function(input, output) {
  output$textDisplay = renderText({
    paste0("You said '", input$comment,
           "'.There are ", nchar(input$comment),  
           " characters in this.") })     
}
```

### server.R (2) 

```
library(shiny) #load shiny at beginning of both scripts

shinyServer(function(input, output) { # define application in here
  
  output$textDisplay <- renderText({ # mark function as reactive
    # and assign to output$textDisplay for passing to ui.R
    
    paste0("You said '", input$comment,           # from the text
           "'. There are ", nchar(input$comment), # input control as
           " characters in this.")                # defined in ui.R
    
  })
  
})
```

## ChrisBeeley , gist
https://gist.github.com/ChrisBeeley 

### dataload
https://gist.github.com/ChrisBeeley/488c3a8fa35b57d8b40232d70e1dfdc9

# shiny , html-tags
https://shiny.rstudio.com/articles/html-tags.html


# fetching from internet

gist.github.com/ChrisBeeley/6571951

```
library(shiny)  
runGist(6571951)

Downloading https://gist.github.com/6571951/download
```

This is one of the several built-in functions of Shiny that allow you to run codehosted on the internet


# Gapminder
```
install.packages("devtools")
library(devtools)
devtools::install_github("dkahle/ggmap")
```

https://github.com/ChrisBeeley/gapminder

runGitHub("gapminder", "ChrisBeeley")