![bip4cast](https://pixabay.com/static/uploads/photo/2015/03/08/17/37/complex-664440_960_720.jpg)

# Homepage

Welcome to the bip4cast wiki! 

## What is bip4cast?
The main goal of [bip4cast](www.bip4cast.org) is to detect and prevent crises in patients with bipolar disorder. This project is supported by [Our Lady of the Peace Mental Hospital](http://www.nuestraseñoradelapaz.es/) (part of the [Brothers Hospitallers of Saint John of God](http://www.sjd.es/)) and [Complutense University of Madrid](http://www.ucm.es) and is part of my University Degree Final Project.

To achieve this, bip4cast is composed of:
- An actigraph, weared by the patient 24/7. This actigraph collects data such as position, luminosity, activity,... of the patient.
- An [Android app](https://github.com/Ana06/medical-data-android) also used to collect subjective data from patients such as level of concentration and motivation, time to go to bed and time to wake up, number of cigarettes consumed per day, etc.
- This web app, based on Node.js, to manage all the collected data by the Android app and the actigraph and it's used by psychiatrists and other professionals. With this app, him or her could prescribe medicines, send messages to the patients' Android app, and allows him or her testing patients' status using these standardized test:
    * GAF (_Global Assessment of Functioning_).
    * HDRS (_Hamilton Depression Rating Scale_).
    * YMRS (_Young Mania Rating Scale_).
    * PANSS (_Positive and Negative Syndrome Scale_).
    
## Getting started
Things you need to use bip4cast:
- [Node.js](http://nodejs.org/) (version 0.10.25 or higher)
- That's it! Just clone this repository wherever you want.

Then, install bip4cast using [npm](https://www.npmjs.com/): `npm install`. npm will install all needed dependencies to run bip4cast. After that, you only need to run bip4cast using `node app.js`.