# The Three Pillars of Responsive Design

**Flexible Layouts**
* Building the layout of a website with a flexible grid that will dynamically resize to any width, as needed.
* Best practices calls for the use of relative length units (percentages or em units), not fixed measurement units (pixels or inches).
* Insufficient as a stand-alone technique as it may break on smaller viewports 

**Media Queries**
* Provides the ability to specify different styles for individual browser and device circumstances
* Using the @media rule inside of an existing style sheet avoids any additional HTTP requests.
* Specify the desired media type, or the media query will default the media type to screen.
* A media query expression includes different media features and values, which then allocate to be true or false. Styles are ignored with 'False'.

**Flexible Media**
* Images, videos, and other media types also need to be scalable, as the size of the viewport changes.
* Using the max-width property with a value of 100% is an effective way to render media scalable. This technique does not work for all situations, such as iframes.