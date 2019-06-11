Welcome to the ocunited2 wiki!

- Routing is done through the 'react-router-dom' 
- Simple error handling on monetary values (on Donation Modal), as well as required fields. 
 * NEED TO DO: 
  1. Add specific error messages for respective input fields to help guide the user experience. Currently only displays 'Please input the required fields' or something along those lines. 
  2. Add separate Google event maps to each registration event on the UpcomingEvents page.
  3. Fix "Connect With Us" container in the Upcoming Events page footer so that it is dynamic with multiple view ports.
  4. Finish styling the registration modal on UpcomingEvents page.
- Donation values are gathered when the user hits the next button and cleared if the user hits the previous button, should they decide to change their minds. 
- When the user is in the 3rd step of the Donation Modal and is ready to process the payment, if successful it will take them to the summary page. However, if unsuccessful there is no feedback displayed or any code to handle that for that matter. Please refer to the [Stripe API](https://stripe.com/docs/recipes/elements-react)and its [error page](https://stripe.com/docs/api/errors) for each different error's meaning 

