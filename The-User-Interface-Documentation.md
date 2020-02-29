# Unbrew
## A web application for coffee lovers by coffee lovers
### Alyssa Cooper & Joonpyo Jun

**To Run** <p></p>
- Clone Unbrew to your computer by running `git clone https://github.com/Alyssa-Cooper/unbrew.git`
- CD into Unbrew `cd unbrew`
- To start the UI run `npm start`

**About the UI** <p></p>
The UI for Unbrew was created in [React](https://reactjs.org/) and the [Material-UI component](https://material-ui.com/) library. The UI design can be attributed to Material UI having a phenomenal library of reusable components readily available with example pages live. In fact, I began with a [Material-UI template](https://github.com/mui-org/material-ui) and I was able to modify it and learn a plethora from this process. 

Each page is using the `<Form>` and `<Grid>`APIs to construct the page properly. This helps in positioning the pages properly and ensuring that each component (Textfield, button, etc) is styled separately allowing for max customization ability. The most exciting feature of React is in-line styling, which enables developers to input CSS code directly into a JavaScript file. I was able to style the pages accordingly without the use of an additional CSS file per page. Instead, I was able to use a block of code directly in the file such as <p></p>
``    const stylePage = {
      styleHead : {
        marginLeft: "37%",
        fontFamily: "Verdana",
        fontWeight: "bold",
        paddingBottom: "2%",
        paddingTop: "2%"
      }
``

