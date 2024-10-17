Welcome to the React-Calendar wiki!

Presenting to you a simple calendar you can use in your applications to mark holidays and special days.

You can use this as an organizational calendar.

Calendar pages are available through [npm](https://www.npmjs.com/package/react-calendar-pages). 

Installation can be done using npm command.

`npm i react-calendar-pages`

Once installed please import the required modules.

`import CalendarMonth from 'react-calendar-pages'`

After this the calendar month can be used to render the current month.

`<CalendarMonth 
        defaultnotifications={defaultnotifications} 
        customnotifications={customnotifications} />`


defaultnotification and customnotifications can be passed as JSON objects. Here is a sample.

`const defaultnotifications = {
    "January": {
      "26": {
        "notifications": ["Republic Day"],
        "isholiday": true
      }
    },
    "February": {
      "14": {
        "notifications": ["Valentine's day"],
        "isholiday": false
      }
    },
    "October": {
      "11": {
        "notifications": ["Pooja", "Pooja 2", "Pooja", "Pooja 2"],
        "isholiday": true
      }
    },
  }

  const customnotifications = {
    "2024": {
      "January": {
        "10": {
          "notifications": ["John's Birthday"],
          "isholiday": false
        }
      },
      "February": {
        "13": {
          "notifications": ["Jack on leave"],
          "isholiday": false
        }
      },
      "October": {
        "11": {
          "notifications": ["Darwy's Birthday","Aby's birthday"],
          "isholiday": false
        },
        "14": {
          "notifications": ["Jim's Birthday","Tom on leave","Harley on leave"],
          "isholiday": false
        },
        "16": {
          "notifications": ["David's Birthday","David on leave"],
          "isholiday": false
        }
      }
    }
  }`
