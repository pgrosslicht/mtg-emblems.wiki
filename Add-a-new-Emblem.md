To add a new Emblem, edit `app/data/emblems.json`. You will find a JSON Array consisting of several Objects. Just add your Emblem as an Object to the Array.

The Object is comprised of the following attributes:

* `difficulty:` *(required)* How strong the effects of this emblem are. See [[Difficulty|difficulty]] for more information.
* `text:` *(required)* The content of the Emblem. Please make sure to follow Magic: the Gathering rules when writing Emblems. You can use mana symbols like {1}, {R}, {T}. Highlight flavor text with the appropriate tag (\*Flavor Text\*).
* `drawOthers:` *(optional)* How many new Emblems this Emblem should draw automatically when it comes into play.
* `drawOthersAsPermanent:` *(optional)* How many new Emblems this Emblem should draw as permanent Emblems when it comes into play.

