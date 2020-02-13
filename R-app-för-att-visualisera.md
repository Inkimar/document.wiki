# rStudio

```
install.packages("leaflet")
library(leaflet)

install.packages("dplyr")
library(dplyr)

# basemaps -> https://leaflet-extras.github.io/leaflet-providers/preview/ 

# File=lat-long-tisdag.csv has 3 columns= 'lat','lng' and 'type'

# här -> decimallatitude,decimallongitude 
public <- read.csv("/home/ingimar/Documents/000_seqdb/2020-databasen/vw_public_arctos_cleaned.csv",stringsAsFactors=FALSE)



# dark_all , light_all , light_only_labels
m <- leaflet(public) %>% addTiles('http://{s}.basemaps.cartocdn.com/dark_all/{z}/{x}/{y}.png', 
                               attribution='Map tiles by <a href="http://nrm.se">NRM-CGI</a>, <a href="http://creativecommons.org/licenses/by/3.0">CC BY 3.0</a> &mdash; Map data &copy;
                              <a href="http://www.openstreetmap.org/copyright">OpenStreetMap</a>')
#m

m %>% addCircles(~decimallongitude, ~decimallatitude, popup=paste(public$city, public$city, sep ="-"), weight = 3, radius=40, 
                 color="#ffa500", stroke = TRUE, fillOpacity = 0.8) %>% 
  addLegend("bottomright", colors= "#ffa500", labels="NRM-CGI", title="bears")


```