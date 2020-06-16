![example](/misc/gif.gif)

# SwedenInsiderDB

This is a project I started to work on during the Python beginner course "Programming & Systems Design" at Nackademin in Stockholm 2018, but I've expanded on it since then.
The intention was to provide an information platform for people inclined to relocate inside of Sweden, and for foreigners who plan to move here.
It aims to collect information about a place from different sources and present them in a neat way, giving the user an overview of a place they might be interested in.

To be completely honest though, it's probably best suited as a prop in an 80's action movie, when someone needs to hack into a Police intel database.

It might also be somewhat inspired by the Hitchhiker's Guide to the Galaxy... Anyway, you can see it in action below.


<b>First run (building db etc, not super exciting):</b>![](/misc/firstRun.mp4)

<b>Just browsing around:</b>![](/misc/browsing.mp4)

## Prerequisites

* The project is developed and tested under macOS 10.14.6 & Python 3.7.0. It might be fine to run it pretty much as-is in Linux, but to run it in Windows will definitely need some tinkering.
* It uses a bunch of modules (weighing in at about 300MiB), installed inside a virtual environment in ./tmp/.
* You will need an XTerm compatible terminal emulator capable of showing 256 colors, such as iTerm2 for macOS.
* A MapBox API key, which you can get for free on mapbox.com. The program runs without it, but you won't see the map.
* Everything is in English, except for the police reports that are in Swedish. If you know about a nice, free API for translating SE -> EN, please let me know!

#### Recommended terminal settings:
* Terminal size: 118 * 57
* Font: PT Mono Regular 12p (or any font that displays things correctly, you'll see what looks good)

## Usage
Clone the repository and put your MapBox API key on line 13 of 'project.py':
```
mapBoxApiKey = "YOUR-MAPBOX-API-KEY-GOES-HERE"
```

'cd' into the directory, make 'run.sh' executable and execute it.
```
$ chmod u+x run.sh
$ ./run.sh
```

This will create the dir /tmp/VirtEnv/ inside the dir from which the shell script is executed, activate the environment and then run the main script, 'project.py', which installs the necessary modules from 'requirements.txt' inside the venv, then uses data from geodata.txt combined with current info from postnummeruppror.nu to build a geolocation "database" (a pickled dictionary, really).

When all things are in place, the script will pick some random place, call the API's and present you with some basic stats on a random municipality in Sweden along with a crude map and the municipality's coat of arms.
You will also see a menu with the following options:
* #### [G]eneral
An extract of the municipality's Wikipedia entry. (Data source: https://sv.wikipedia.org/w/api.php)
* #### [P]olitics
An overview of the results from the latest Municipal Assembly elections. The 8 largest parties on the national level are color-coded, the rest are shown in white. Red=the left/social democrats, Green=treehuggers/farmers, Blue=conservatives/neo-liberals, Yellow=Stay away (their words, not mine!). (Data source: http://api.scb.se)
* #### [D]ating
Let's you input the preferred sex(es) and age spans of potential partners, and bluntly lays out your statistical chance of success (well, kinda) in the municipality. Protip if you're into women over 95: In Älvkarleby, 7.1% are divorced and the rest of them are widows! (Data source: http://api.scb.se)
* #### [C]rime
Prints the latest public police report from the area. (Data source: https://brottsplatskartan.se/api)
* #### [N/S/W/E]
Move around on the map.
* #### Zoom [+/-]
ENHANCE!
* #### [R]andom
Picks a random place.
* #### [I]nput
Search for Town / Municipality / County / Postal code / Latitude + Longitude.
* #### [E]xit
Quits the application.

## Built With

* [img_term](https://github.com/JonnoFTW/img_term) - Jonathan Mackenzie's 'img-term.py' converts the images to ANSI color codes. Thanks for sharing it, those ANSI graphics are just so incredibly satisfying :)
#### For a complete list of dependencies, please see /misc/requirements.txt.

### API:s
* [Brottsplatskartan](https://brottsplatskartan.se/) - Offers a free API for police reports.
* [MapBox: Static Images API](https://docs.mapbox.com/help/glossary/static-images-api/) - Spits out an image of a map (50.000 free requests per month!).
* [Wikipedia](https://en.wikipedia.org/) - Gives us an extract of municipality Wikipedia pages, coats of arms, area and population data.
* [SCB: Statistikdatabasen](http://www.statistikdatabasen.scb.se/) - A true goldmine of Swedish statistics! Used in the Dating and Politics sections.
* [Postnummeruppror: Insamling](https://insamling.postnummeruppror.nu/nightly/samples-with-coordinates.osm.xml) - User submitted geo-data, because postal codes are not public information (for some strange reason).

## Author

**johsoderi** - Graduated in 2020 from the DevOps Engineer program at Nackademin in Stockholm
