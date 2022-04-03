# Overview

This file contains the definitions for the HeliumBalloon Templates.

You must define the Balloon Templates, which you want to use in the egg definitions, here at this point. You cannot use the balloons defined elsewhere or published in the directory.

Please see the HeliumBalloon Plugin for more information: https://github.com/Kirastur/HeliumBalloon/wiki/templates .

A more in-depth description can be found on the integration page [[HeliumBalloon]].

# Example
The following example creates a balloon with a pumpkin _falling block_ as content. The name you can reference this ballon in the egg definition is "demoegg1".

    templates:
        demoegg1:
            elements:
                egg:
                    material: PUMPKIN
