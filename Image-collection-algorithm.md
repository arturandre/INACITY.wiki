# Node
A node is a spatial indexed point. Some urban features like hospitals, pharmacies, bus stops, etc. can be described as a node. The steps taken to collect an image from a node is:

1. Get the node(*N*) coordinates (i.e. latitude (*LAT*) and longitude(*LNG*))
2. Search inside a radius(*R*), centered at the node coordinates, for available panoramas (i.e. Google Street View Panoramas).
3. Select arbitrarily for an panorama(*P*).
4. Get an image from the panorama *P* heading towards the node *N*, that is, with the heading property pointing from the panorama coordinates towards the node *N* coordinates.


# Segments
Segments are an ordered sequence of nodes