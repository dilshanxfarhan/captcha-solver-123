# Captcha Solver Demo (Client-Side)

This project provides a simple, client-side web application demonstrating a basic Captcha solver interface. It allows users to view a captcha image and enter their solution. For a provided sample image, it offers a hardcoded verification. For external captcha images loaded via URL parameters, it simulates a submission process.

## Features

*   **Responsive Design:** Built with Tailwind CSS, ensuring a pleasant experience across various devices.
*   **Dynamic Image Loading:** Supports loading captcha images from external URLs via the `?url=` query parameter.
*   **Default Captcha:** Displays a local `sample.png` image by default.
*   **Client-Side Verification:** For the default `sample.png`, a hardcoded answer ("ADURS") is used for demonstration purposes.
*   **Simulated Submission:** For external images, the application simulates the submission of a user's input, acknowledging that actual server-side verification would be required in a real-world scenario.

## Usage

1.  **Open `index.html` in your web browser.**
    *   By default, it will display the `sample.png` image.
    *   Enter "ADURS" (case-insensitive) into the text field and click "Submit" to see a "Correct!" message.
    *   Enter any other text to see an "Incorrect!" message.

2.  **Load an External Captcha Image (for demonstration):**
    *   Append `?url=` followed by the URL of your desired image to the `index.html` URL in your browser.
    *   **Example:** `file:///path/to/your/index.html?url=https://www.example.com/some-captcha-image.png`
    *   When an external image is loaded, enter any text and submit. The application will acknowledge your submission, as real-time verification of arbitrary external captchas is beyond the scope of a client-side demo.

## Technologies Used

*   **HTML5:** For the page structure.
*   **Tailwind CSS:** For utility-first styling and responsive design.
*   **JavaScript:** For dynamic content, URL parameter handling, and captcha submission logic.

## License

This project is open-source and available under the MIT License. See the `LICENSE` file for more details.