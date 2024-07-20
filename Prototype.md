Welcome to the southern-railways wiki!

## Tasks

UI Library: Tailwindcss 
Only use tailwind utility classnames

 1. Layout
	 - Defined in layout.tsx
	 - Defines base for three panel layout
	 - Follows Material You (Material design v3) look and feel, reference shall be the shared figma file.
	 - Navigation panel will be within the three panel layout (layout.tsx), but defined as a separate component.
 2. Gantt chart Component
	 - Refer the figma file for the ui rough
	 - A chart should get all the booked slots for a particular station
	 - Identify the clashes and represent it in a way that is differentiated from the rest.
	 - Non-overlapping slot shall be in the same line
	 - Overlapped slot should go below the initial row
	 - Hovering/clicking the slot should show a tooltip that displays all the details related to that slot.
