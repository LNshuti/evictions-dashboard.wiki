# Working with Spatial Objects in R for Visualizing Income Distribution by Geography

Welcome to the R spatial data visualization wiki page! This guide will introduce you to working with spatial objects in R to visualize income distribution by geography. We will provide a step-by-step example of creating a simple Shiny app using `leaflet`, `sf`, `dplyr`, `tidycensus`, and `kable`.

## Prerequisites

Before we begin, ensure that you have the following packages installed:

```R
install.packages(c("leaflet", "sf", "dplyr", "tidycensus", "kableExtra", "shiny"))
```

## 1. Fetching Census Data

First, we need to fetch income distribution data using the `tidycensus` package. Set your Census API key and specify the variables you want to retrieve.

```R
library(tidycensus)
library(dplyr)

# Set your API key
census_api_key("YOUR_API_KEY")

# Fetch income data
income_data <- get_acs(
  geography = "tract", 
  variables = c("median_income" = "B19013_001"), 
  state = "NY", 
  county = "New York",
  geometry = TRUE, # Get spatial data
  year = 2019
)
```

## 2. Data Wrangling

Now that we have our income data, let's clean it up and join it with the spatial data.

```R
library(sf)

# Clean up income data
income_data_clean <- income_data %>%
  select(GEOID, median_income, geometry) %>%
  filter(!is.na(median_income)) # Remove missing values

# Set the CRS (coordinate reference system)
income_data_clean <- st_transform(income_data_clean, 4326)
```

## 3. Creating a Shiny App

Next, we'll create a Shiny app to visualize our income distribution data using `leaflet`.

```R
library(shiny)
library(leaflet)

ui <- fluidPage(
  titlePanel("Income Distribution in New York County"),
  leafletOutput("income_map")
)

server <- function(input, output, session) {
  output$income_map <- renderLeaflet({
    leaflet() %>%
      addProviderTiles(providers$CartoDB.Positron) %>%
      addPolygons(data = income_data_clean, 
                  fillColor = ~colorQuantile("YlOrRd", median_income)(median_income),
                  fillOpacity = 0.7,
                  weight = 1,
                  color = "white",
                  label = ~paste("Median Income:", median_income))
  })
}

shinyApp(ui = ui, server = server)
```

## 4. Interpreting the Shiny App

Our Shiny app displays a choropleth map, with each census tract colored based on median income. Lighter colors represent lower median incomes, and darker colors represent higher median incomes. Hover over each area to see the exact median income.

## Summary

In this wiki page, we introduced you to working with spatial objects in R to visualize income distribution by geography. We demonstrated how to create a simple Shiny app using `leaflet`, `sf`, `dplyr`, `tidycensus`, and `kable`.

Now, you should have a good foundation for working with spatial data in R and creating interactive web applications to visualize income distribution. Feel free to expand upon this example and explore more complex visualizations or additional data sources. Happy coding!