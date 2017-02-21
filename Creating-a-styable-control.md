## Declaring Visuals to be used in your control as Properties

Visuals are the resources you use to build your control, they are defined in a style sheet and can be images, solid colors, models or text.

To link the Visual defined in the style sheet to your control you need to create a Property for it in your control.

Visual registration is done like regular Dali::Property registration, below example registers a visual called ICON_VISUAL with the control we are making; MyControl.  

Extract from header file and implementation cpp file.

The string name "iconVisual" is used by the style sheet.

The type for all Visuals is MAP

my-control.h

    namespace Property
    {
      enum Type
      {
        /**
         * @brief name "iconVisual", map
         * @details Sets the icon visual in MyControl
         */
        ICON_VISUAL,
        ...
      }
    }

my-control-impl.cpp

    DALI_DEVEL_PROPERTY_REGISTRATION( Toolkit, MyControl, "iconVisual", MAP, ICON_VISUAL  )

## Using the style sheet to provide Visuals for MyControl.

Now that the Visual is declared in the source code the style sheet can be used to supply the required Visual.

Below we provide an PNG to be used as the iconVisual in MyControl

my-style.json

    {
      "constants":
      {
        "STYLE_DIR":"{APPLICATION_RESOURCE_PATH}/style"
      },
      "styles":
      {
        MyControl":
        {
         "iconVisual":{
          "visualType":"IMAGE",
          "url":"{APPLICATION_RESOURCE_PATH}/images/Logo-for-dali.png"
          }
        }
      }
    }
If another Visual was defined in MyControl, for example some Text, another Property would be defined and another entry added to style sheet.

my-control.h 

    namespace Property
    {
      enum Type
      {
        /**
         * @brief name "iconVisual", map
         * @details Sets the icon visual in MyControl
         */
        ICON_VISUAL,

         /**
         * @brief name "nameVisual", map
         * @details Sets the name visual in MyControl
         */
        NAME_VISUAL,
      }
    }

my-control-impl.cpp

    DALI_DEVEL_PROPERTY_REGISTRATION( Toolkit, MyControl, "iconVisual", MAP, ICON_VISUAL  )
    DALI_DEVEL_PROPERTY_REGISTRATION( Toolkit, MyControl, "nameVisual", MAP, NAME_VISUAL  )

my-style.json


    {
      "constants":
      {
        "STYLE_DIR":"{APPLICATION_RESOURCE_PATH}/style"
      },
      "styles":
      {
        MyControl":
        {
         "iconVisual":{
            "visualType":"IMAGE",
            "url":"{APPLICATION_RESOURCE_PATH}/images/Logo-for-dali.png"
          },
         "nameVisual":{
            "visualType":"TEXT",
            "text":"Start",
            "pointSize":20,
            "horizontalAlignment":"END",
            "textColor":[1,1,1,1],
          },
        }
      }
     }

## Adding Visuals to your control which change with NORMAL to FOCUSED states.

All Controls can have 3 states NORMAL, FOCUSED and DISABLED.

The visuals defined above apply to all states but states can have their own exclusive Visuals.

A set of Visuals can be provided for the NORMAL state and another set for the FOCUSED state.

When the control moves from NORMAL to FOCUSED the Visuals are changed depending on what is defined in the style sheet.

    "MyControl":
    {
      "states":
      {
        "NORMAL":
        {
          "visuals":
          {
            "image":
            {
              "url":"{APPLICATION_RESOURCE_PATH}/images/demo-tile-texture.9.png",
            }
          }
        },
        "FOCUSED":
        {
          "visuals":
          {
            "image":
            {
            }
          }
        }
      }
    }
## Adding a transition to a Visuals with a style sheet 