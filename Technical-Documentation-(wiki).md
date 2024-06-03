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

  Const: 
   * handleSetIsUS
   * handleSetComparing
   * handleetEditable

To edit:


# MapToggle.js:
  
  Props:
   * isUS
   * handleSetIsUS
   * comparing
 
  Const:
   * handleClick

To edit:

# useWindowDimensions.js:

  Functionality:
   * Dynamic Window Dimensions:

     Provides window size (width and length) to components that use the hook

  State:
   * windowDimensions

  Effects:
   * useEffect

To edit:
//empty for now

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
