Bot Programming
===============

To program the bot the player will have to use the generic frame API, all the functions and listeners available as well as basic use is explained

**1. CPU**
--------
The bot CPU is comprised of a single Javascript ES6 file containing a class that inherits BotOS class. In this class you will extend the basic functionalities of BotOS by overriding and improving the default features of the bot. A raw prototype of the BotOS class next in pseudo code would look like this

**class BotOS** {

  **protected Frame** frame;

  **protected Shoulder** leftShoulder;

  **protected Shoulder** rightShoulder;

  **protected Arm** leftArm;

  **protected Arm** rightArm;

  **protected BackPack** backPack;

  **protected Radar** radar;  

  **Gets called when match starts, only once. Can initialise variables**
  - void onBootstrap() {}
  
  **Gets called on every computing cycle of the OS, roughly 60 times per second**
  - void onCycle() {}

  **When the frame collides against an obstacle, projectile, beam, other bot, etc.**
  - void onCollision(object, metadata) {}
  
  **Get current coordinates**
  - Vector2 getPosition() {}

  **Get current rotation in degrees rad**
  - float getRotation() {}

  **When an object appears on the radar**
  - void onRadar(object) {}

  **Get current armor percentage**
  - float getArmor() {}

  **Get current temperature of the core**
  - float getCoreTemp() {}

  **Get max temperature of the core before exploding**
  - float getCoreMaxTemp() {}

  **Get cooldown rate**
  - float getCooldown() {}

  **Add Torque relative to frame to rotate**
  - void addTorque(float) {}

  **Add Force relative to the frame to move**
  - void addForce(Vector2) {}

}
