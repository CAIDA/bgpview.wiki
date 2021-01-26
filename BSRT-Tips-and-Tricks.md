We can use the BSRT input mode to run the consumers against historical data, e.g. offline processing.

This is fairly well documented in the bgpview README, but here are a few extra tips from when I first tackled the learning curve for BSRT:

 * when setting a time period using `-w`, make sure the starting timestamp aligns with a RIB time, e.g. on a 2-hourly boundary. Without a starting RIB, you won't end up with many prefixes in your views (if any).
 * another time trick: the difference between the start and end timestamps need to at least be one interval long. Especially, don't set start and end to the same time in the hope that you'll process the view at that specific timestamp. If your interval is 300 seconds, then `end` must be at least `start` + 300.
 * make sure you set the `-N` option to cover as many intervals as you need to reach the time period you care about -- _request: is there a way to skip the first X intervals if you don't care about them?_
 * try to use `-c` to pick a specific route collector, e.g. `route-views.sg` when using the routeviews project. Leaving this out will load data from **all** collectors, which will use a ton of memory and probably not help you out much.
 * if you want to use the `geo-visibility` consumer, then make sure that you also use the netacuity data from the appropriate time period (not `latest`). Finding the right data files can be a bit tricky -- check out http://loki.caida.org:3282/netacuity-dumps/Edge-processed/ for a list of available files (CAIDA-net only). Using `curl -s` to fetch this if you're in a browser-less environment.
 * make sure any location you specify in the `-O` option exists :)

### Example command lines

Very basic example using the `test` consumer -- just looks at the first 300s interval starting at 1611338400
```
bgpview-consumer -i "bsrt -i 300 -w 1611338400,1611345600 -p routeviews -p ris -c \"route-views.sg\"
    -O /tmp/%X.deleteme" -N 1 -b ascii -c test
```


More practical example using `per-geo-visibility` with a particular set of netacuity data. Note the `-N 24` to ensure that we look at all 24 300s intervals covered by our time period.

```
bgpview-consumer -i "bsrt -i 300 -w 1611338400,1611345600 -p routeviews -c \"route-views.amsix\" -O /tmp/%X.deleteme"
    -N 24 -b ascii -c "visibility" -c "per-geo-visibility -p \"netacq-edge -c http://loki.caida.org:3282/netacuity-dumps/country_codes.csv
    -l http://loki.caida.org:3282/netacuity-dumps/Edge-processed/2021-01-15.netacq-4-locations.csv.gz 
    -b http://loki.caida.org:3282/netacuity-dumps/Edge-processed/2021-01-15.netacq-4-blocks.csv.gz 
    -p http://loki.caida.org:3282/netacuity-dumps/Edge-processed/2021-01-15.netacq-4-polygons.csv.gz
    -t http://loki.caida.org:3282/natural-earth/polygons/ne_10m_admin_1.regions.v3.0.0.processed.polygons.csv.gz
    -t http://loki.caida.org:3282/gadm/polygons/gadm.counties.v2.0.processed.polygons.csv.gz
    -6 http://loki.caida.org:3282/netacuity-dumps/Edge-processed/2021-01-15.netacq-4-ipv6.csv.gz\""
```
