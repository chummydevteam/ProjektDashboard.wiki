## Welcome all wallpaper themers!

In this tutorial I will be explaining how to create wallpaper packs for use with dashboard. 

Wallpaper packs are links to JSON files to a showcase of your own wallpapers. At the end of this tutorial, you will pass the link to Nicholas and he will add them into the database.

This is how a typical JSON looks like. As you can see it is pretty much self explanatory for "author", "url" and "name" - but PLEASE use http://imgur.com for image links, and ONLY direct links will work. 

This file MUST be uploaded to http://pastebin.com and MUST be set to NEVER EXPIRE. From now on this file is YOURS and you will add your own wallpapers inside.

    {
    "wallpapers":
        [
            {
                "author": "Jay Rod",
                "url": "http://i.imgur.com/qBZzBNS.png",
                "name": "Akzent Futuristic 1"
            },
            {
                "author": "Jay Rod",
                "url": "http://i.imgur.com/NFVX4kN.png",
                "name": "Akzent Futuristic 2"
            }
        ]
    }

Finally, please check the file for lint, meaning check the file structure and whether it forms a valid JSON output. This site allows you to paste your JSON code inside to validate it: http://jsonlint.com/