# JS
This page use [nuka carousel](https://github.com/FormidableLabs/nuka-carousel) and  custom hook useWindowWidth witch provide window width. 

### setBreakpoints()
In this function are declared breakpoints which decided how many slides will display.
Return breakpoint object depend on width provided by useWindowWidth
renderCenterLeftControl() and renderCenterRightControl() are functions build in nuka which provides arrow buttons to control carousel.
### returned jsx
Component Carousel have a few props. Learn more in documentation.
Inside Carousel array people provided by json is mapped to AboutUsCard component.

***

# SCSS
* .slider-slide center whole gallery. Height is required, because this allow to center vertical.
* .slider-btn is an arrow button
* for screens larger than 1024px slider is centralized and frame size is decreased to fit arrows