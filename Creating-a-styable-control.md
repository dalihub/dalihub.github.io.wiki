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

## Using the style sheet to provide Visuals for those defined in your control.

Now that the Visual is declared in the source code the style sheet can be used to supply the required Visual.

Below we provide an PNG to be used as the iconVisual in MyControl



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

## Adding Visuals to your control which change with NORMAL to FOCUSED states.

## Adding a transition to a Visuals with a style sheet 