# GeoSpy API Basic Application

Analyzes a collection of local images with the [GeoSpy API](https://dev.geospy.ai/docs/routes#overview) and presents the resulting location metadata through an interactive visualization in the browser.

## Application Overview

The Python backend scans an `images` directory, converts each supported file to base64 and submits it to the API for location analysis. It then collects the returned data, including the predicted city, country, coordinates as well as explanatory context and saves those responses into a JSON file.

The frontend allows a user to upload the generated JSON file and review results in a browser. For each image, it displays the inferred location details alongside the photo and renders an interactive Leaflet map with a marker pinpointing the predicted location.

## Basic Setup Instructions

Below are the required software programs and instructions for installing and using this application on a Linux machine.

### Programs Needed

- [Git](https://git-scm.com/downloads)

- [Python](https://www.python.org/downloads/)

### Steps For Use

1. Install the above programs

2. Open a terminal

3. Clone this repository: `git clone git@github.com:devbret/geospy-api-basic-app.git`

4. Navigate to the repo's directory: `cd geospy-api-basic-app`

5. Create a virtual environment: `python3 -m venv venv`

6. Activate your virtual environment: `source venv/bin/activate`

7. Install the needed dependencies: `pip install -r requirements.txt`

8. Add your photos to the `images` directory

9. Open the `app.py` script in a text editor and enter your `API_TOKEN` value

10. Run the program: `python3 app.py`

11. Launch an HTTP server: `python3 -m http.server`

12. View the frontend in a browser: `http://localhost:8000`

13. Upload the generated `api_responses.json` file in the browser interface

14. When finished, close the HTTP server: `CTRL + c`

15. Exit the virtual environment: `deactivate`

## Other Considerations

The sections below cover everything to know about this repo outside of setup and use. They explain the current maintenance status of the repo, specific abilities this project is meant to demonstrate, terms of the license it is released under and how to get in touch with the maintainer.

### Abilities Demonstrated

This project repo is intended to demonstrate an ability to do the following:

- Process a folder of images, send each image to the GeoSpy API and save the predicted location data in a JSON file

- Display GeoSpy results for each photo, including the predicted city, state, country, explanation, latitude and longitude

- Let users upload the generated JSON file in the browser and visually review the location analysis for each image

- Show each geolocated image on an interactive OpenStreetMap map with a marker at the predicted coordinates

### No Longer Maintained

This repo is not being actively maintained because the GeoSpy API is no longer available to the general public. If you do decide to clone and use this application, you do so at your own risk.

### License Information

This repo is distributed under the MIT License. Which lets anyone use, modify, merge, publish, sublicense or sell the software free of charge, including in commercial work, so long as the copyright and permission notices are kept in all copies or substantial portions of the software. The code is otherwise provided as is, without warranty of any kind and the copyright holder is not liable for any claim or damages arising from its use.

If you have any questions or would like to collaborate, please reach out either on GitHub or via [my website](https://bretbernhoft.com/).
