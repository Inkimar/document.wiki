## Shiny app, read from csv
1. https://github.com/Inkimar/russia_timelines/wiki/Russia,-Composers-Timeline 

## Shiny app

Fetching in Russian classical composers, their lifetime <p>
Question:
1. reading the composer+startDate+endDate from a csv-file or json or sql
2. how to fetch the data from the file and put them the form `id`,`content`,`start`,`end` ?

```
library(shiny)
library(timevis)

data <- data.frame(
    id      = 1:10,
    content = c("Michail Glinka", "Modest Musorgskij","Pjotr Tchaikovsky", "Nikolaj Rimsky-Korsakov","Aleksandr Glazunov","Aleksandr Skrjabin","Sergej Rachmaninov","Igor Stravinskij","Sergej Prokofjev","Dmitrij Sjostakovitj"),
    start   = c("1804-06-01", "1839-03-21", "1840-05-07", "1844-03-18","1865-08-10","1872-01-06","1873-04-01","1882-06-17","1891-04-23","1906-09-25"),
    end     = c("1857-02-15", "1881-03-28", "1893-11-06", "1908-06-21","1936-03-21","1915-04-27","1943-03-28","1971-04-06","1953-03-05","1975-08-09")
)

ui <- fluidPage(
    timevisOutput("timeline")
)

server <- function(input, output, session) {
    output$timeline <- renderTimevis({
        timevis(data)
    })
}

shinyApp(ui = ui, server = server)

```