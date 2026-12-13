# Ex08 Event Registration Web Application
## Date:

## AIM:
To design, develop and deploy a web application for event registration using Figma UI tool.

## UI DESIGN TOOL:
Figma

## DESIGN STEPS:

### Step 1:
Use frames to represent screens or sections.

### Step 2:
Add column grids for consistent spacing and alignment.

### Step 3:
Insert shapes, text, buttons, and icons.

### Step 4:
Use Auto Layout for flexible, responsive design.

### Step 5:
Define color, text, and effect styles globally for consistency.

### Step 6:
Name layers logically and group related elements.

### Step 6:
Link frames to show navigation or interactions.

### Step 7:
Select the specific frame while generating code using Anima plugin.

## CODE:
```

    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="registration" ><div class="event-details" ><div class="event-category" ><div class="category" >A COMMUNITY EVENT</div></div>
<div class="event-title" >Good ideas start<br/>with people.</div>
<p class="introduction" >Join us for an inspiring evening of fresh ideas, meaningful conversations, and new connections.</p>
<div class="event-information" ><div class="details-heading" >THE DETAILS</div>
<div class="div" ><div class="div-2" ><div class="detail-label" ><div class="short-label" >DATE</div></div>
<div class="detail-text" ><div class="primary-detail" >Thursday, October 15</div>
<p class="secondary-detail" >6:00 PM – 8:30 PM</p></div></div>
<div class="div-2" ><div class="detail-label" ><div class="short-label" >PLACE</div></div>
<div class="detail-text" ><div class="primary-detail" >The Workshop</div>
<p class="secondary-detail" >123 Main Street, San Francisco</p></div></div></div></div></div>
<div class="registration-form" ><div class="div-3" ><div class="form-heading" >Save your spot</div>
<p class="form-description" >Fill in your details to register for the event.</p></div>
<div class="div" ><div class="div-3" ><label class="field-label" for="input-1">Full name</label>
<input class="input" placeholder="Enter your full name" type="text" id="input-1" /></div>
<div class="div-3" ><label class="field-label" for="input-2">Email address</label>
<input class="input" placeholder="you@example.com" type="email" id="input-2" /></div>
<div class="div-3" ><div class="field-label" >Ticket type</div>
<div class="input-2" ><div class="placeholder" >General admission · Free</div>
<div class="dropdown-indicator" >⌄</div></div></div></div>
<div class="register-button" ><div class="button-label" >Register for free</div></div>
<p class="confirmation-note" >You’ll receive a confirmation email after registering.</p></div></div>
</body>
</html>
```
```
@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Bold", "weight": "700", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-Bold";
  src: local("Inter-Bold");
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-Regular";
  src: local("Inter-Regular");
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-SemiBold", "weight": "600", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-SemiBold";
  src: local("Inter-SemiBold");
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Medium", "weight": "500", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-Medium";
  src: local("Inter-Medium");
}
```

## OUTPUT:


## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
