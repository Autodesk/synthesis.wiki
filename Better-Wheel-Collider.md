#####```public void``` Start()
This function sets the drag and angular drag as well as gets the mesh from the wheels to get data from

#####```public void``` OnCollisionStay(Collision collisionInfo)
When colliding with something, this method runs collision code preventing the robot from falling through the floor or something
  * Step-By-Step
    * Gets direction of contact force
    * Gets the robot rotation specs
    * Gets the velocity of the rigidbody and sets it to zero
    * Find the force the robot needs to go
    * Adds force to body