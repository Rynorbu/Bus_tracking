# Test Plan

## Smart City Bus Tracking and Passenger Occupancy Monitoring System for Thimphu

Software Engineering Capstone Project II, Computing Technologies Department

Prepared by: Ranjung Yeshi Norbu (Group Lead), Tshewang Dorj, Pema Dolker

Version 1.0, December 27, 2026

## 1. Introduction

### 1.1 Purpose

This document describes how the Smart City Bus Tracking and Passenger Occupancy Monitoring System will be tested. It defines what is tested, how, in which environment, who is responsible, and when testing is considered complete.

### 1.2 System Overview

The system tracks a city bus in real time and counts the passengers on board. A bus unit built around an ESP32 microcontroller reads a GPS receiver and infrared sensors at the bus doors. It sends the bus location and passenger count over a 4G connection to a backend server. The backend stores the data in a PostgreSQL database and serves it to a web dashboard that shows the bus on a map together with how full it is.

The backend and database run in Docker containers managed by Docker Compose. Source code is kept in a Git repository on GitHub, and a GitHub Actions pipeline runs automated checks on every change.

### 1.3 References

- Capstone project proposal (Smart City Bus Tracking and Passenger Occupancy Monitoring System)
- Procurement Plan for the one-bus prototype
- Project repository README and docker-compose.yml
- GitHub Actions workflow file (.github/workflows/ci.yml)

## 2. Scope

### 2.1 Items to Be Tested

| Component | Description |
| --- | --- |
| Bus unit firmware | ESP32 code for GPS reading, door-sensor counting, display, SD logging and data upload |
| Passenger counting logic | The rule that turns two door-sensor triggers into one person boarding or alighting |
| Backend API | Server that receives location and occupancy data and returns it to the dashboard |
| Database | PostgreSQL storage of locations, occupancy records and buses |
| Dashboard | Web page showing the live bus position and occupancy level |
| Docker Compose stack | The multi-container setup that runs the backend and database |
| CI pipeline | The GitHub Actions workflow that builds and tests the code automatically |
| Hardware unit | The assembled device installed on one bus |

### 2.2 Features to Be Tested

- Live GPS location reporting
- Passenger boarding and alighting counting
- Occupancy level indication (seats free, filling up, full)
- Offline data storage and later upload when the 4G signal returns
- Backend API data handling and validation
- Dashboard map and occupancy display
- Running the whole system with one Docker Compose command
- Automatic checks on every push and pull request
- Power stability of the bus unit, including the backup battery

### 2.3 Features Not Tested

- Performance with a full city fleet (only one bus is built)
- Security penetration testing
- Accuracy of the mobile network provider’s coverage across all routes
- Long-term hardware durability beyond the project testing period
- Passenger identification or ticketing (outside the project scope)

## 3. Test Approach

Testing is done at five levels. Each level has a different goal and is run at a different point in the project.

### 3.1 Unit Testing

Small pieces of logic are tested on their own, with no hardware and no network. This includes the passenger counting function, GPS sentence parsing, and the backend request handlers. Unit tests are automated and run in the CI pipeline on every push.

### 3.2 Integration Testing

The parts are tested working together: backend with database, and firmware data format with the backend API. These tests run against the Docker Compose stack, using a small simulator script that posts fake GPS and occupancy data in place of a real bus unit.

### 3.3 System Testing

The complete assembled bus unit is tested together with the backend and dashboard, first on a desk, then on a real bus. This checks the full path from a passenger passing a sensor to the number appearing on the dashboard.

### 3.4 Non-Functional Testing

| Area | What is checked |
| --- | --- |
| Reliability | Behaviour when the 4G signal is lost and restored |
| Power | Behaviour during bus power drops and engine start |
| Performance | Time between an event on the bus and its appearance on the dashboard |
| Usability | Whether the driver display and dashboard are readable and clear |
| Portability | The stack starts correctly on a clean machine through Docker Compose |

### 3.5 Acceptance Testing

The finished prototype is checked against the requirements in the project proposal and demonstrated to the supervisor.

### 3.6 Tools

| Purpose | Tool |
| --- | --- |
| Version control and issue tracking | Git and GitHub |
| Automated checks | GitHub Actions |
| Containers | Docker and Docker Compose |
| Backend unit tests | Node.js test runner or Jest |
| API testing | Postman or curl |
| Firmware build and logic tests | PlatformIO |
| Electrical checks | Digital multimeter |

## 4. Test Environment

| Environment | Details |
| --- | --- |
| Development machines | Team laptops running Windows with Docker Desktop and Node.js 20 |
| Automated test environment | GitHub Actions runner (Ubuntu) |
| Backend stack | Docker Compose with Node.js backend and PostgreSQL 16 containers |
| Bench hardware | ESP32 DevKit, NEO-6M GPS module, 4G LTE module, IR door sensors, OLED display, SD card module |
| Field environment | One city bus on a Thimphu route, with a prepaid local SIM and data pack |
| Data | Simulated GPS and occupancy data, plus real data from field runs |

Secrets such as database passwords are kept in a local .env file that is not committed to Git. An .env.example file lists the required variables.

## 5. Roles and Responsibilities

| Member | Responsibility |
| --- | --- |
| Ranjung Yeshi Norbu (Group Lead) | Test plan ownership, CI pipeline, final acceptance testing, test reporting |
| Tshewang Dorj | Backend, database and Docker Compose tests |
| Pema Dolker | Firmware, hardware and field tests |

Every team member reviews pull requests and may run any test.

## 6. Entry and Exit Criteria

### 6.1 Entry Criteria

Testing of a level begins when:

- The code for the feature is committed and merged through a reviewed pull request
- The Docker Compose stack starts without errors
- The test environment for that level is ready
- Test cases for the feature are written

### 6.2 Exit Criteria

Testing is considered complete when:

- All high-priority test cases have passed
- At least 90 percent of all test cases have passed
- No critical or high-severity defect remains open
- The CI pipeline shows a passing result on the main branch
- At least one successful field test has been completed on a real bus

### 6.3 Suspension and Resumption

Testing is paused if the stack fails to start, the main branch build is broken, or a critical hardware fault is found. It resumes once the fault is fixed and the CI pipeline is green again.

## 7. Test Cases

Priority: H = high, M = medium, L = low. Status is filled in as tests are run.

### 7.1 Passenger Counting (Unit)

| ID | Test | Steps | Expected result | Priority | Status |
| --- | --- | --- | --- | --- | --- |
| TC-01 | Passenger boards | Trigger the outer sensor, then the inner sensor | Count increases by 1 | H |  |
| TC-02 | Passenger alights | Trigger the inner sensor, then the outer sensor | Count decreases by 1 | H |  |
| TC-03 | Count cannot go below zero | Trigger an alighting event when the count is 0 | Count stays at 0 | H |  |
| TC-04 | Single sensor trigger | Trigger only one sensor and nothing else | Count does not change | M |  |
| TC-05 | Sensor bounce | Send rapid repeated triggers from one sensor within the debounce time | Counted as one event only | M |  |
| TC-06 | Two people at once | Trigger both sensors for two people passing close together | Count increases by 2 | M |  |

### 7.2 GPS and Firmware (Unit and Bench)

| ID | Test | Steps | Expected result | Priority | Status |
| --- | --- | --- | --- | --- | --- |
| TC-07 | Parse valid GPS sentence | Feed a valid NMEA sentence to the parser | Correct latitude, longitude and speed | H |  |
| TC-08 | Reject invalid GPS sentence | Feed a corrupted sentence | Sentence is ignored, no crash | H |  |
| TC-09 | GPS fix indicator | Power up with the antenna covered, then uncovered | Display shows no fix, then fix | M |  |
| TC-10 | Occupancy level thresholds | Set the count to low, medium and full capacity | Indicator shows green, yellow, red | H |  |
| TC-11 | Firmware compile check | Build the firmware project | Build completes without errors | M |  |

### 7.3 Backend API and Database (Integration)

| ID | Test | Steps | Expected result | Priority | Status |
| --- | --- | --- | --- | --- | --- |
| TC-12 | Health check | Send a GET request to /health | Response status ok | H |  |
| TC-13 | Post valid location | Send a location with a valid bus ID, latitude and longitude | Record is stored, success response | H |  |
| TC-14 | Post invalid location | Send latitude outside the valid range or missing fields | Request is rejected with an error message | H |  |
| TC-15 | Post occupancy update | Send a valid passenger count for a bus | Count is stored and returned by the API | H |  |
| TC-16 | Latest bus status | Request the latest status of a bus | Most recent location and count returned | H |  |
| TC-17 | Database persistence | Restart the containers, then request data | Previously stored data is still present | M |  |
| TC-18 | Empty state | Request status for a bus with no data | Clear empty response, no server error | L |  |

### 7.4 Dashboard (Integration and System)

| ID | Test | Steps | Expected result | Priority | Status |
| --- | --- | --- | --- | --- | --- |
| TC-19 | Map shows bus | Send a location through the API | Marker appears at the correct place on the map | H |  |
| TC-20 | Marker updates | Send a new location | Marker moves without reloading the page | M |  |
| TC-21 | Occupancy display | Send different passenger counts | Dashboard shows the matching occupancy level | H |  |
| TC-22 | Full bus alert | Set the count to capacity | Dashboard shows a full status | M |  |
| TC-23 | Mobile browser view | Open the dashboard on a phone | Page is readable and usable | L |  |

### 7.5 Docker Compose and CI

| ID | Test | Steps | Expected result | Priority | Status |
| --- | --- | --- | --- | --- | --- |
| TC-24 | Clean start | On a fresh clone, copy .env.example to .env and run docker compose up --build | All services start and stay running | H |  |
| TC-25 | Database health check | Check the container status after startup | Database reports healthy | M |  |
| TC-26 | Stack shutdown | Run docker compose down | All containers stop cleanly | L |  |
| TC-27 | CI passes on push | Push a valid change to a branch | GitHub Actions workflow shows a green result | H |  |
| TC-28 | CI catches a failure | Push a change that breaks a test | Workflow fails and blocks the merge | H |  |
| TC-29 | No secrets in repository | Search the repository for the .env file | .env is not tracked by Git | H |  |

### 7.6 System and Field Tests

| ID | Test | Steps | Expected result | Priority | Status |
| --- | --- | --- | --- | --- | --- |
| TC-30 | End-to-end desk test | Trigger door sensors on the bench unit | Count appears on the dashboard within 10 seconds | H |  |
| TC-31 | Offline buffering | Disconnect the 4G for 2 minutes, then reconnect | Buffered data is uploaded and none is lost | H |  |
| TC-32 | Power drop | Briefly cut the bus supply | Unit stays on through the backup battery | H |  |
| TC-33 | Voltage check | Measure the supply into the unit with a multimeter | Stable 5 V output with the bus running | M |  |
| TC-34 | GPS accuracy on route | Drive a known route in Thimphu | Dashboard track matches the real route | H |  |
| TC-35 | Roof antenna effect | Compare GPS fix time with and without the external antenna | Faster and steadier fix with the antenna | M |  |
| TC-36 | Counting on a real bus | Board and alight a known number of people | Count matches the real number, within 10 percent error | H |  |
| TC-37 | Network coverage | Run the full route | Gaps in coverage are recorded and data is recovered afterwards | M |  |
| TC-38 | Continuous run | Leave the unit running for a full operating day | No reboots, no data loss | M |  |

## 8. Defect Management

Defects are logged as GitHub Issues using the labels below.

| Severity | Meaning | Example | Target response |
| --- | --- | --- | --- |
| Critical | System unusable or data lost | Backend will not start | Fix before any further testing |
| High | Main feature fails | Passenger count is wrong | Fix before the next test round |
| Medium | Feature works with a flaw | Marker updates slowly | Fix if time allows |
| Low | Cosmetic issue | Label misaligned | Fix if time allows |

Each issue records the steps to reproduce, expected and actual results, and the test case ID. A fixed issue is retested and closed only after the related test passes.

## 9. Risks and Mitigation

| Risk | Mitigation |
| --- | --- |
| Door sensors miscount in crowded conditions | Test with different crowd sizes and tune the sensor placement and debounce time |
| Hardware delivery is delayed | Test logic with the simulator while waiting for parts |
| Weak 4G signal on parts of the route | Offline SD logging with upload when the signal returns |
| Bus power is unstable | Fuse, buck converter and backup battery, checked in TC-32 and TC-33 |
| Limited time for field testing | Complete all bench and automated tests first so that field time is used only for real-world checks |
| Different team machines behave differently | Docker Compose gives every member the same environment |

## 10. Schedule

| Week | Activity |
| --- | --- |
| 1 | Set up Git, Docker Compose and CI; write the test plan |
| 2 | Unit tests for counting logic, GPS parsing and backend handlers |
| 3 | Integration tests with the simulator and the Docker Compose stack |
| 4 | Bench system tests with the assembled hardware |
| 5 | Field tests on a real bus |
| 6 | Retesting of fixes, results summary and acceptance demonstration |

## 11. Deliverables

- This test plan
- Automated tests and the CI workflow in the repository
- Test results with screenshots of passing CI runs
- Defect log (GitHub Issues)
- Final test summary report

## 12. Approval

| Role | Name | Signature | Date |
| --- | --- | --- | --- |
| Group Lead | Ranjung Yeshi Norbu |  |  |
| Team Member | Tshewang Dorj |  |  |
| Team Member | Pema Dolker |  |  |
| Supervisor |  |  |  |
