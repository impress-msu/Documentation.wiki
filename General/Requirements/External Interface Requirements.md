**_TODO: Fill in with required user interface abilities, nonfunctional requirements, and error handling_**

---
### Drone launch
- **Type:** `Impact`
- **Agent:** Drone
- **The agent requires the Nest software to** invoke the correct provided flight script and monitor the flight's data output. 
- **Glossary**:
  * **Correct** - various flight scripts may be available so the desired/expected one must be the ones invoked
  * **Provided** - the flight scripts are not within the Nest software; they are instead written and uploaded by external users
  * **Flight script** - a python file that controls a drone for the take-off, flight path, and beginning the landing sequence, but it does not control the landing sequence
  * **Output** - the stdout and stderr streams from the flight script
  * **Landing sequence** - the designated procedure to make the drone touch down safely on a Nest landing pad; it is run on the drone's onboard computer and is separate from the flight script
- **Explanation:**
The Nest software will be able to invoke a particular flight script given that it knows which one is desired. This flight script is considered a part of the Nest software's environment since the Nest project does not have control over how these scripts are written. The flight script had data output, and the Nest software must be able to view and monitor the output for data, drone status, and error messages.

---