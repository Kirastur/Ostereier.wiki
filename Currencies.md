# Overview
This is a multilanguage feature. You can use more than one currency to award the player for collecting eggs. For example you have normal [[eggs]] which rewards the player with one normal point. And you have golden eggs with a lower spawn rate, they should award the player with one golden point. Then "normal points" and "golden points" are _currencies_. 

To display the currency name in the player's language, you must have a translation for it. These translated strings are stored in the **currencies.yml** file.

# Singular / Plural
The file contains two sections named "singular" and "plural". The singular is used if the amount is exact "1", otherwise the plural form is used. You should use the _findCurrency_ API-function to get the right one for you.

# Multilanguage
We use the normal [[Multilanguage]] naming convention here.

# Example
In the following example we use the both currencies "Points" and "GoldenPoints" from the example above. If we need normal english and german translation, we would use:

    singular:
        Points: "Point"
        Points_de: "Punkt"
        GoldenPoints: "Golden Point"
        GoldenPoints_de: "Goldpunkt"

    plural:
        Points: "Points"
        Points_de: "Punkte"
        GoldenPoints: "Golden Points"
        GoldenPoints_de: "Goldpunkte"
