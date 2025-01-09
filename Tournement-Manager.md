# Goal

The goal of the tournament manager is multiple:

* to have an overview al all tournaments in Belgium, independent of the pairing system (Swar, pair2, ...) 
* to make a single interface to the FIDE rating server, independent of the pairing system
* to use as a source for Belgian rating calculation and the FIDE rating calcuation
* to generate tournament results in a common FRB-KBSB layout, independent of the pairing system.

In a later phase, the system can be used to hanlde tournament registrations

# Architecture

The system will be built on the same infrastructure as the Club Manager and Interclub Manager, namely a Python based webapi running on the Google Cloud Platform

