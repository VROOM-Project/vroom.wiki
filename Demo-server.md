## Frontend demo

To try the solver through a simple user interface, check out the [demo frontend](http://map.vroom-project.org/).

## Demo server

The demo server at `http://solver.vroom-project.org` is hosted by [ens2m](https://www.ens2m.fr/). For testing purposes, you're welcome to hand your requests there, provided you respect the following policy.

### Usage policy

- Any commercial usage is strictly prohibited.
- Problem sizes are strictly limited to 100 jobs per query.
- Excessive use in number of queries is prohibited and will get users blocked.
- There is absolutely **no guarantee** of availability at any time.
- There is absolutely **no guarantee** regarding the quality, validity and consistence of the provided solutions. The demo server might (and will) run potentially unstable code under development.
- Firing requests on the whole planet *should* usually be fine, yet there is absolutely **no guarantee** regarding the geographical coverage. 
- The appropriate attributions should be clearly mentioned
    * [OpenStreetMap](http://www.openstreetmap.org/) data under ODbL.
    * [VROOM](http://vroom-project.org/) for optimization. 
    * [OSRM](http://project-osrm.org/) for travel times and routes.

### Usage example

See the [API documentation](https://github.com/VROOM-Project/vroom/blob/release/1.2/docs/API.md) for input syntax.

```
curl --header "Content-Type:application/json" --data '{"vehicles":[{"id":0,"start":[2.3526,48.8604],"end":[2.3526,48.8604]}],"jobs":[{"id":0,"location":[2.3691,48.8532]},{"id":1,"location":[2.2911,48.8566]}],"options":{"g":true}}' http://solver.vroom-project.org
```

The `"options":{"g":true}` in the above request will act as the command-line `-g` flag. Omitting it will result in solutions without detailed geometry and distance and duration indicators.

## Setting up your own local demo

1. Install [VROOM](https://github.com/VROOM-Project/vroom/wiki/Building) and [OSRM](https://github.com/Project-OSRM/osrm-backend/wiki/Building-OSRM) v5.0.0 or later.
2. Run [vroom-express](https://github.com/VROOM-Project/vroom-express) to expose VROOM's API over http requests.
3. Serve [vroom-frontend](https://github.com/VROOM-Project/vroom-frontend).