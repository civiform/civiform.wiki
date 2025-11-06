# Table of Contents
- [Manual accessibility testing](#manual-accessibility-testing)  
  - [Keyboard Input](#keyboard-input)  
  - [Touch Input](#touch-input)  
  - [Visual Presentation](#visual-presentation)  
  - [Alternative Text](#alternative-text)  
  - [Semantics and Document Structure](#semantics-and-document-structure)
  - [Forms](#forms)  
  - [Dynamic Content](#dynamic-content)  
  - [Custom Widgets](#custom-widgets)  
  - [Screen Reader Behavior](#screen-reader-behavior)  

# Manual accessibility testing

For any UI changes on the applicant side or for new features on the admin side, please perform some manual accessibility tests.  Here is a recommended list of things to test, followed by more detailed instructions.  Choose to follow the instructions below or use this checklist if you prefer:  [Developer checklist](https://docs.google.com/document/d/15wtS8rbZjAvTUhbTr827NculTlImFLOqNsu4D3tiCuE/edit?usp=sharing)

Once you've finished going through this list, you can additionally go through the component-specific tests that are recommended by USWDS.  Here is an example for radio buttons:  [USWDS radio button accessibility tests](https://designsystem.digital.gov/components/radio-buttons/accessibility-tests/).

## Keyboard Input
- [ ] Check that you can tab forward and backward (Shift-tab) to all the focusable elements, including links, form fields and buttons. Make sure there are no actions or options that you cannot get to because they are only available with the mouse.
- [ ] Check that the tab order is intuitive.  It should usually follow the reading order (left to right, top to bottom).
- [ ] For elements such as select boxes, sliders, or menu bars, check that you can move within the elements using the up and down arrows. (Make sure that you can navigate within the elements without causing a change in context, such as highlighting the first item in a drop down menu automatically selects that item.)
- [ ] Be sure you can select a specific item within an element.  This is generally through the **Enter** key or **Space bar**.  See [this WebAIM table](https://webaim.org/techniques/keyboard/#testing) for element-specific controls.
- [ ] Check that you can tab away from all the elements that you can tab into. A common problem is keyboard focus getting caught in controls and custom widgets and you cannot get out; it's called the "keyboard trap."
- [ ] Check to see that focusable elements have a clear, visible indicator that identifies visual focus.
- [ ] If images are used as links or if there are other types of active images, make sure they also have a visual focus indicator.
- [ ] When a text field receives focus, focus should be identified. This can be through a vertical bar or text highlighted in the field to let users know they can type. 

## Touch Input
- [ ] Check that touch target size is 44px or more for all interactive elements.
- [ ] On your phone or tablet, check that all functionality is available through touch.
- [ ] Turn the phone screen reader on and make sure that all functional elements can still be accessed.  Note that you'll need to use gestures and taps that are specific to the device you're on (see screen-reader cheat sheets below).

## Visual Presentation
- [ ] Identify any instances on the web page where color is being used to convey meaning.  If there any, check that an equivalent text-based method is used as well to convey meaning.
- [ ] Check the color contrast of text, graphics, images and interactive elements.  If a color doesn't stand out, check that the contrast is at least 3:1 (4.5:1 for small text) with [the WebAim contrast checker](https://webaim.org/resources/contrastchecker/).

## Alternative Text
- [ ] Check that alternative text exists for any images or icons.
- [ ] Alt text should be descriptive.  It needs to be an adequate substitute for the image.
- [ ] Alt text should be concise.  There is no official limit, but a limit of approximately 150 characters is considered best.
- [ ] For complex images, there should be a long description either on the same page, near the image or available through a link. 

## Semantics and Document Structure
_Note:  It is easier to test semantics with the screen reader.  That will allow you to get a list of headings, landmarks and links._
- [ ] Make sure there is a method to skip over repetitive content.  This can be a "Skip to main content" link, semantic headings or landmarks.  Landmarks can be added to a web page either by using the HTML 5 elements `<header>`, `<footer>`, `<main>`, and `<nav>`; or by using the corresponding ARIA attributes role="banner", role="contentinfo", role="main", and role="navigation".
- [ ] Make sure that there is only one instance of `<header>/role="banner"`, `<footer>/role="contentinfo"`, and `<main>/role="main"` on the web page.
- [ ] Real headings:  Make sure headings use heading markup (h1, h2, h3, etc)
- [ ] No misuse of headings:  If the text isn't really serving the purpose of a heading, it shouldn't be marked as a heading.
- [ ] Check that heading hierarchy doesn't skip levels.
- [ ] Link text should clearly describe the purpose or destination of a link.
- [ ] Each link should have unique text.

## Forms
### Form labels
_Note: The screen reader can be helpful in testing forms_
- [ ] The label for the form element should be visible and near its form element.
- [ ] Placeholders should not be used as labels.
- [ ] All form labels should be descriptive and instructive. When an icon is used as a label, check for the text alternative.
- [ ] For form elements that are related to each other, they not only need individual labels, but they also need a group label.
### Form Instructions
- [ ] Any instructions for the form should be visible and appear **before** users interact with form elements.
- [ ] Instructions should be programmatically associated with form elements (check this in the screen reader tests below).
### Form Validation
- [ ] Check that feedback regarding errors is provided immediately after submission.
- [ ] Make sure that error messages are informative and actionable (users should know what to do to fix the error).
- [ ] Any success messages should be provided immediately after form submission.

## Dynamic Content
- [ ] When an element receives focus, no major change of context should be automatically triggered.
- [ ] When a user interacts with a component, no major change of context should be triggered unless they have been notified beforehand.

## Custom Widgets
- [ ] Custom widgets should have a name or label.
- [ ] They should have an aria role.  For example, if using a custom modal, it should be conveyed to users through their assistive technology that they are interacting with a dialog.
- [ ] If the state of the component changes due to user interaction, assistive technologies need to convey that change. For example, if the user expands a region, the state would be "expanded".
- [ ] If the widget has properties associated with it, the properties and their values must be conveyed.  For example, for a slider, there is a minimum value and a maximum value that must be conveyed to users.  

## Screen reader behavior
Please test with at least one screen reader.  The easiest is the built-in screen reader (see below for shortcuts). We recognize that not all screen readers behave alike, so this is not thorough testing.  The goal is to find any obvious screen reader issues.

- On MacOS:  Turn on VoiceOver with the 'Command + F5' shortcut.
- On Windows:  Turn on Narrator with the 'Ctrl + Windows key + Enter' shortcut.

- For feature-specific checklists:  [Accessibility checklists](https://drive.google.com/drive/folders/1HvVxTsJ15D1nvOnVvJCGgjgApOtONhgT)
- For screen-reader commands cheat sheets:  [Cheat sheets](https://drive.google.com/drive/folders/1lgdVpuxRNyrBTdLeHkMMSxi9MSZSCtVL)

### Here are most important things to test with the screen reader:
- [ ] All content must be presented in text (e.g., alt text for images or other non-text 
objects).
- [ ] All functionality must be available using only the 
keyboard (Note: there are subtle 
differences in keyboard behaviors when the screen 
reader is on).
- [ ] Users must receive immediate feedback after all 
actions (Examples of feedback: Expanded/collapsed region, 
value changed on a control (e.g., on a slider, 
successful/unsuccessful form submission, etc.), page content changes. 
- [ ] When there are errors in the form, navigating to the error input field triggers an error message for that particular field.
- [ ] Users must be able to navigate by landmarks and headings.
- [ ] Any related form inputs have group labels. Place the focus on the first form element in the group. Both the group label and the individual label for the form element should be rendered by the screen reader. 
- [ ] Any form instructions are announced by the screen reader either when you tab into the form group or when you tab to the first form input.
- [ ] The screen reader announces the role of interactive elements (e.g. a text field, a tab panel widget, a tree view, a button, a link, a graphic, a dialog, etc.). 
