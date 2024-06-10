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

--models {

    |--laws.js
   
    |--uslaws.js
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

  Consts:
   * handleItemClick

To edit:

Adjusting logic in handelItemClick can modify how many accordian items can be opened at a given time. More properties can be passed to AccordionItem. Styling changes may be made in the css.

# AdminDialog.js:

  Props:
   * setAdmin

  State:
   * input_value

  Const:
   * handleAuth

  Effects:
   * useEffect  

To edit:

To include additional information to be sent for authentication handleAuth can be edited for this purpose, the respective state should reflect any of these changes. Any styling changes may be done through the css.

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

  Const:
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
   * setFilterOpen

  State:
   * showConsumerRightsOptions
   * showBuisnessObligationsOptions
  
  Consts:
   * handleOptionClick
   * toggleConsumerRights
   * toggleBusinessObligationsOptions

To edit:
 
To add or remove any filter options from the filter component, either a new category can be created, or another subcategory can be created. The css will have to be changed to reflect these changes in filter options. To add or remove highlighted regions from the filter options the selectedRegions.json file in Map.js should be modified. In addition, any removal or addition of options should be reflected in the selectedRegions.json file. 

# Map:

  Props:
   * isUS
   * filterOption
   * comparing
   * setComparing
   * admin
   * setAdmin
   * setFilterOpen

  State:
   * currCode
   * modal
   * currRegion
   * modalInfo
   * selectedRegions
   * regionsConfig
   * prevStateList
   * regionsConfig

  Hooks:
   * useWindowDimensions

  Effects:
   * useEffect  

  Consts:
   * getRegionName
   * addRegion
   * addRegionToConfig
   * clearRegionsConfig
   * handleCloseModal
   * handleRegionSelected
   * handleCompareClicked

  Style:
   * regionStyles

  Map Import:
  * VectorMap

  Integration:
   * handleSingleStateRetrieval
   * handleCompareCall

To Edit:

Editing to the Map component should be done with care. Additional features may be added by adjusting regionStyles and regionConfig. Additionally, states and regions to be highlighted from the filter component can be adjusted by editing the stateMap.json file inside the Map component.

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

  Const: 
   * handleSetIsUS
   * handleSetComparing
   * handleetEditable

To edit:

Additional new React components to handle different user interactions may be added. If additional user interaction controls are added the state and handler consts must reflect these changes to be operational. 

# MapToggle.js:
  
  Props:
   * isUS
   * handleSetIsUS
   * comparing
 
  Const:
   * handleClick

To edit:

Additional toggle options may be added. Each new toggle option requires updating the conditional rendering and event handling.

# Modal.js

  Props:
   * openModal
   * closeModal
   * handleCompareClicked
   * comparing
   * modalInfo
   * admin
   * setAdmin

  State:
   * editable

  Consts:
   * handleSetEditable
   * displayEditableObject

  Children Components:
   * LawTabs
   * ComprehensiveLaw
   * OtherLaws

To Edit:

Any edits done to the Modal component should be done with care, as it is integral in displaying information about the various privacy laws. Any styling changes that are desirable may be made either inside the modal.js or the various files inside of Modal. Changes may be made to dynamically load content, improvement on the interfact, and performance optimizations may be adjusted.

# useWindowDimensions.js:

  Functionality:
   * Dynamic Window Dimensions:

     Provides window size (width and length) to components that use the hook

  State:
   * windowDimensions

  Effects:
   * useEffect

To edit:

Additional information and more responsive behaviors could be adjusted by editing the windowDimensions object. To extend functionality of the hook, caching may be utilized to minimize the been for reinitialization. 

# API.js:
  
   * handleSingleStateRetrieval

     Generates detailed information on laws for specific jurisdictions. Takes a jurisdiction name and setter function for updating the parent component as well as the modal information. Initiates a GET request to an API endpoint, passing the query parameter as the jurisdiction name. Updates modal information or logs error.

   * handleCompareCall
     
     Compares laws between two jurisdictions with a request. It takes in the two names of the jurisdictions and a setter function for the information to be displayed on the modal. Sends a GET request to an API endpoint to retrieve comparative data. If response is successful the modal information is updated, otherwise the errors are logged.   

To edit:

Editing can be made to the API.js code to account for any changes in laws as well as jurisdictions. Any changes made to the API.js code must be methodically and account for the various requests and fetching of data that takes place

# mongodb.js:

  Functionality:
   * Database Connection Setup:
     Initializes connection to the MongoDB from a URI. Provides console output to verify success or failure.

  Config:
   * URI
   * MongoDB Options

     Utilizes useNewURLParser and useUnifiedTopology to ensure no deprecated feature during connection.


# laws.js:

  Schema:
   * jurisdiction
   * filterCategories
   * privacyLaws
   * otherPrivacyLaws

  Creation:

The code checks if the law model exists, if it does not exist a new model is created utilizing lawSchema.
 
To edit:

Additional fields may be added to the lawChema for expansion and new data. 

# uslaws.js:

  Schema:
   * jurisdiction
   * filterCategories
   * privacyLaws
   * otherPrivacyLaws

  Creation:

The code checks if the law model exists, if it does not exist a new model is created utilizing usLawSchema.
 
To edit:

Additional fields may be added to the usLawChema for expansion and new data. 

