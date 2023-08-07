**1. Groups**
> * Create
> > * Create Group
> > > * Any logged-in user will be able to see a button to create a group event in the Nav Bar at all times. After a form is filled out with all the correct information, it will route the user to their newly created group page. This will add the new group to the DB, immediately shows up in the View All groups page, if criteria is met able to create new events for it, delete, edit it 

> * Read
> > * View all groups
> > > * Any user logged in or not, is able to access and view all groups from either the landing page or if logged in, the menu dropdown. The groups are all listed out, showing their name, brief description, location, how many events they have, and if they are a public or private group
> > * View group details
> > > * Any user logged in or not, is able to access and view any specific group from the View all groups page, 
However, if a user is logged in they will also see a button to join the group, if a user is logged in and the creator of the event they can also see a button to delete the event. Also, the user will be able to see all of the upcoming/past events this group has hosted, All the events are sorted by date from closest to starting to farthest, with the exception of expired events appearing at the bottom of the list. If clicked the user is routed to that specific event details page

> * Update
> > * Update specific group
> > > * The creator of the group is able to edit the group information via a button on the group details page, this will route the user to a form that is populated with all the current information, and editable, if no errors, the user can press the button and submit the form, and then automatically routed to the groups page again, with updated details.

> * Delete
> > * Delete group by id
> > > * A user that is both logged in and is the owner of the group is able to delete the group,
by clicking the delete button, this DOES NOT delete the group yet. Then a popup confirmation appears,
if yes is clicked the group is deleted, removed from DB, and user is instantly routed back to the View all groups page


**2. Events**
> * Create
> > * Create Event
> > > * A logged in user that is part of the group, when viewing the group details page will be able to see a button to create a new event
after a form is filled out with all the correct information, it will route the user to their newly created event page. This will add the event into the DB, show up and sort correctly into the View all events page and be associated with the group it was created by.


> * Read
> > * View all events
> > > * Any user logged in or not, is able to access and view all events from either the landing page or if logged in, the menu dropdown. All the events are sorted by date from closest to starting to farthest, with the exception of expired events appearing at the bottom of the list. Every event includes its name, image, start date with time, its location and a brief description of what the event is
> > * View event details
> > > * Any user logged in or not, is able to access and view any specific event from the View all events page, however, if a user is logged in and the creator of the event they can also see a button to delete the event. The information displayed about each group is the organizer of the event, the group that it belongs to(if clicked routes user to group details page), the price of the event, whether its an online or in person event and the start and end dates for the event

> * Delete
> > * Delete event by id
> > > * A user that is both logged in and is the creator of the event is able to delete the event,
by clicking the delete button, this DOES NOT delete the event yet. Then a popup confirmation appears,
if yes is clicked the event is deleted, removed from DB, and user is instantly routed back to the Groups page that created that event
ex) if CSGO group created an event, they could delete it and it will route them to the CSGO group page
