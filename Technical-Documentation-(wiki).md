Technical Documentation
Structure of the Project (Component focused):

***
src {

---Components {

     |--Accordion

     |--AdminDialog

     |--App
  
     |--Compare

     |--Filter

     |--Map

     |--Modal

     |--Title
}

---hooks {

    |--useWindowDimensions.js
}

---js {
 
    |--API.js
}

---lib {

    |--mongodb.js
}

}


# Accordion.js:

  Props:
   * category
   * info
   * isOpen
   * onClick
   * children

  State:
   * activeIndex

  Functions:
   * handleItemClick

To edit:

Adjusting logic in handelItemClick can modify how many accordian items can be opened at a given time. More properties can be passed to AccordianIdem. Styling changes may be made in the css.

# AdminDialog.js:

  Props:
   * setAdmin

  State:
   * input_value

  Functions:
   * handleAuth

  Effects:
   * useEffect  

To edit:

# App.js:

  State:
   * isUS
   * filter
   * comparing
   * admin
   * filterOpen

  Child Components:
   * AdminDialog
   * MapToggle
   * Title
   * Filter
   * Map

  Functions:
   * handleSetIsUS
   * handleSetComparing
   * handleSetAdmin
   * handleSetFilterOpen

To edit:

# Filter.js:

  Props:
   * filterOption
   * hendelSetFilterOption
   * filterOpen
   *setFilterOpen

  State:
   * showConsumerRightsOptions
   * showBuisnessObligationsOptions
  
  Functions:
   * handleOptionClick
   * toggleConsumerRights
   * toggleBusinessObligationsOptions

To edit:
  
# Map:

//empty for now

# MapContainer.js:

  State:
   * isUS
   * filter
   * comparing
   * editable
 
  Child Components:
   * AdminDialog
   * MapController
   * MapView

  Functions: 
   * handleSetIsUS
   * handleSetComparing
   * handleetEditable

To edit:


# MapToggle.js:
  
  Props:
   * isUS
   * handleSetIsUS
   * comparing
 
  Functions:
   * handleClick

To edit:

# useWindowDimensions.js:

  Functionality:
   * Dynamic Window Dimensions:

     Provides window size (width and length) to components that use the hook