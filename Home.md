# About

This library was created to develop solutions in the field of integrating the external environment of users into the ecosystem of their digital assistants. The library consists of several modules:

 - **pes_env** - for obtaining data on the psychoemotional state of the user from the physical environment
 - **pes_digenv** - for obtaining data on the psychoemotional state of the user from the digital environment
 - **env_manage** - for controlling the parameters of the external environment
 - **hygiene** - for provide filtering of negative manifestations of the physical (projected) and digital external environment of users

During the development of this library, integrations with open APIs of various services were used. Conceptually , the library can be divided into four modules interacting with each other: 
- The first module is able to receive and analyze information about a person's psychoemotional state using the Google Fit API. This module allows you to monitor physical activity, heart rate and other parameters that may be indirect indicators of emotional state.
- The second module analyzes text messages received from external digital sources. This module has the ability to interpret the content of texts and determine the emotional color in them. Such an analysis of textual data makes it possible to better understand the psycho-emotional state of a person based on his communications and interactions in the digital space.
- The third module manages the external physical environment of a person through the Yandex Smart Home API based on data from the first two modules. This module is able to influence the external physical environment in order to improve the psycho-emotional state of a person. This may include adjusting the lighting, atmosphere, background sound and other parameters that can have a positive effect on the emotional state.
- The fourth module interacts with the data obtained from the first two modules and provides recommendations for maintaining psycho-emotional balance through filtering text messages and recommendations for managing external devices.
This approach allows a personalized approach to improving the psychological state of each user based on their individual needs.

# Getting started

## Prerequisites

[**env_manage**] Before you start, you need to register your application with
the [yandex authentication system](https://oauth.yandex.ru)
After that, using the received token, following
the [instruction](https://yandex.ru/dev/id/doc/dg/oauth/concepts/about.html), you need to get the client_token to work
with the API

[**pes_env**] Before you start, you also need to register your application with
the [google o2 authentication system](https://developers.google.com/identity/protocols/oauth2?hl=en). After that, using
the received token for `GoogleFitApi` using

## Installation

  ```sh
  pip install git+ssh://github.com/digital-external-env/envintegration.git
  ````
  or 
  ```sh
  pdm add git+ssh://github.com/digital-external-env/envintegration.git
  ```