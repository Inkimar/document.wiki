install.packages("leaflet")
library(leaflet)

install.packages("dplyr")
library(dplyr)

# basemaps -> https://leaflet-extras.github.io/leaflet-providers/preview/ 

# File=lat-long-tisdag.csv has 3 columns= 'lat','lng' and 'type'
ct0 <- read.csv("/home/ingimar/Documents/2019-NRM-Julia_stigenberg/R-code/lat-long-tisdag.csv",stringsAsFactors=FALSE)

# File=latlong.csv has 2 columns= 'lat','lng'
#ct <- read.csv("/home/ingimar/Documents/2019-NRM-Julia_stigenberg/R-code/latlong.csv",stringsAsFactors=FALSE)
#ct

# dark_all , light_all , light_only_labels
m <- leaflet(ct0) %>% addTiles('http://{s}.basemaps.cartocdn.com/dark_all/{z}/{x}/{y}.png', 
                              attribution='Map tiles by <a href="http://nrm.se">Julia Stigenberg</a>, <a href="http://creativecommons.org/licenses/by/3.0">CC BY 3.0</a> &mdash; Map data &copy;
                              <a href="http://www.openstreetmap.org/copyright">OpenStreetMap</a>')


m %>% addCircles(~lng, ~lat, popup=ct0$type, weight = 3, radius=40, 
                 color="#ffa500", stroke = TRUE, fillOpacity = 0.8) %>% 
  addLegend("bottomright", colors= "#ffa500", labels="Julia Stigenberg", title="NRM Entomology")

