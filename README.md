
# Smart India Hackathon Workshop

## Date: 04/12/2026

## Register Number: 212225040308

## Name: PRADEEPA B

## Problem Title

**SIH 1710: Enhancing Navigation for Railway Station Facilities and Locations**

## Problem Description

Railway stations contain several platforms, ticket counters, waiting halls, food courts, restrooms, lifts and other facilities. Passengers who are unfamiliar with a station may find it difficult to identify the correct route and reach their destinations on time.

The proposed system aims to develop an intelligent railway station navigation platform that uses QR codes, smart route planning and crowd-aware navigation to guide passengers. It allows users to scan QR codes placed at important station locations and receive directions from their current checkpoint to their selected destination.

The system also provides alternative routes during congestion, voice-based instructions and accessibility-friendly navigation for elderly passengers and persons with disabilities.

## Problem Creator's Organization

Ministry of Railways

## Idea

To develop an intelligent railway navigation system called **RailQR – Smart QR-Based Railway Navigation System**.

1. **QR-Based Indoor Navigation:** Passengers scan QR codes placed at station entrances, platforms and important junctions to identify their current location and receive directions.

2. **Crowd-Aware Route Planning:** The system identifies crowded paths using available occupancy sensors or authorized staff updates and suggests alternative routes.

3. **Smart Digital Signboards:** Display platform directions, facility locations and temporary route changes.

4. **Emergency and Quick Exit Assistance:** Provide directions to emergency exits, medical centres and help desks.

5. **Personalized Navigation Assistant:** Provide multilingual voice instructions and simple navigation support.

6. **Offline Navigation Support:** Allow passengers to access downloaded station maps and basic facility information without internet connectivity.

## Proposed Solution / Architecture Diagram

The proposed RailQR architecture consists of:

- Passenger Mobile Application
- QR Code Scanning Module
- Station Map and Checkpoint Database
- Crowd Monitoring Module
- Intelligent Route Calculation Engine
- Voice Navigation Module
- Railway Administrator Dashboard
- Digital Information Display System

**System Architecture Flow:**
<img width="1016" height="606" alt="image" src="https://github.com/user-attachments/assets/5384a120-d620-4a01-b327-3bbf28918e04" />

Passenger → Mobile Application → QR Code Scanning → Location Identification → Station Database → Smart Route Calculation → Crowd and Accessibility Analysis → Navigation Instructions.

## Use Cases

1. Passengers can scan QR codes to identify their current station location.
2. Users can search for platforms, ticket counters, restrooms and food courts.
3. Passengers can receive step-by-step navigation instructions.
4. Users can receive alternative routes when paths are crowded or temporarily closed.
5. Wheelchair users can find routes using verified lifts and ramps.
6. Visually impaired passengers can access voice-guided navigation.
7. Passengers can access downloaded station maps offline.
8. Users can locate emergency exits and medical assistance centres.
9. Railway administrators can update station checkpoint information.
10. Administrators can monitor reported congestion and publish route updates.

## Technology Stack

**Frontend:**
- HTML
- CSS
- JavaScript
- React.js

**Backend:**
- Python
- Flask or Django

**Database:**
- PostgreSQL
- MySQL

**Mapping and Navigation:**
- OpenStreetMap
- Leaflet.js
- SVG Indoor Maps
- Dijkstra's Shortest Path Algorithm

**QR Code Integration:**
- QR Code Generator
- QR Scanner API

**Voice Assistance:**
- Web Speech API
- Text-to-Speech (TTS)

**Crowd Monitoring:**
- Occupancy Sensors
- Administrator Updates
- Real-Time API Integration

**Development Tools:**
- Visual Studio Code
- Git
- GitHub
- Postman

## Dependencies

1. QR Code Placement and Checkpoint Mapping – 7 Days
2. Station Facility Data Collection – 8 Days
3. Indoor Map Development – 10 Days
4. QR Code Scanning Integration – 5 Days
5. Smart Route Calculation – 7 Days
6. Crowd Monitoring Integration – 8 Days
7. Voice Assistance and Accessibility – 5 Days
8. Testing and Deployment – 7 Days

**Estimated Development Time: 57 Days**

## Expected Outcome

The proposed RailQR system will provide an affordable and user-friendly railway navigation solution. It will reduce passenger confusion, improve accessibility, support navigation during crowded conditions and help passengers reach their destinations efficiently.

The QR-based approach identifies known station checkpoints and provides location-based directions without depending entirely on indoor GPS.
