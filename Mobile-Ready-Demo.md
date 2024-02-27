
<img width="719" alt="Screenshot 2024-02-26 180346" src="https://github.com/JustinDodemaide/CS351-Project1/assets/103222511/af238e48-66d5-4327-82d5-67ebf5eacc0c">
<img width="719" alt="Screenshot 2024-02-26 180413" src="https://github.com/JustinDodemaide/CS351-Project1/assets/103222511/7a285851-7503-4194-8c23-691b037f1356">
<img width="719" alt="Screenshot 2024-02-26 180323" src="https://github.com/JustinDodemaide/CS351-Project1/assets/103222511/56c63212-a777-4177-a4f9-e8b449dcc746">

Screenshots demonstrating the effect different resolutions have on the Navbar element display.
Normally, the Navbar has only 3 elements that fit comfortably on the screen in the same row even at 500% zoom. I added additional elements ("Filler for Bootstrap Demo") to demonstrate it conforms to a vertical format on a lower resolution.
The responsive collapsing is enabled by the HTML sub-components provided by Bootstrap, specifically the .collapse.navbar-collapse and .navbar-nav, which allow for the grouping and styling of navbar elements. Refer to https://getbootstrap.com/docs/4.0/components/navbar/ for more information.

![IMG_1114](https://github.com/JustinDodemaide/CS351-Project1/assets/103222511/8a1e6935-08a7-4037-a4fb-eb99e5b75ad5)
<img width="828" alt="Screenshot 2024-02-26 210114" src="https://github.com/JustinDodemaide/CS351-Project1/assets/103222511/f7d3996e-5483-419e-8336-a928c6c6a703">
<img width="953" alt="image" src="https://github.com/JustinDodemaide/CS351-Project1/assets/103222511/4955af4c-1a3e-4b1d-a584-a42fda852c8c">


Screenshots demonstrating Bootstrap's grid collapsing grid within a fluid container. It uses center justified rows, each with 5 md-2 columns for displaying the product cards. Decreasing the resolution causes it to collapse vertically into a single column.
<div class="row justify-content-center">
    <div class="col-md-2">
        <div class="product-container">