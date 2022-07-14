# Script tags

The general layout of a script tag is as follows

1. Imports
    1. Stores
    1. External Components
    1. Custom Components
    1. Functions
1. Variables purely used for the UI
1. Variables
1. Functions
1. Lifecycle hooks

# Getting stuff from the API

The actual function responsible for making the HTTPS requests should be in a separate typescript file. The result should be stored in a variable or store as a promise, an {#await} block should be used to display it in the UI.