## Description

The gis-distance library allows you to calculate geographic distance between
two points using the formula of your choice.

As of version 1.0.2 you have your choice of either the Haversine formula or the Law of cosines.

## Installation

`gem install gis-distance`

## Synopsis
```ruby
require 'gis/distance'

# New York to Los Angeles
gis = GIS::Distance.new(40.47, 73.58, 34.3, 118.15)

# Choose your formula. The default is Haversine.
gis.formula = 'haversine'
gis.formula = 'cosines'

# Modify the Earth's radius, within reason
gis.radius = 6367.45 # default

p gis.distance    # Kilometers
p gis.distance.mi # Miles
```

## License

Artistic-2.0

## Authors
* Daniel Berger
* Ardith Falkner