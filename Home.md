Welcome to the SWorld-lib wiki!

```java
    /**
     * Create an instance of SWorld-lib.
     *
     * @param world - The world object of the world you'd like to assign.
     */
    public SWorldLib(World world);

    /**
     * Create an instance of SWorld-li.
     *
     * @param worldName - The name of the world you'd like to assign.
     */
    public SWorldLib(String worldName);

    /**
     * This method will delete all files in the world assigned to the SWorld-lib instance's folder(s).
     *
     * @return true if success, false if fail.
     */
    public boolean deleteWorld();

    /**
     * If the "name" parameter doesn't already exist as a world, this method will then create one.
     *
     * @param name - Name of the world.
     * @return the existing world OR the world created.
     */
    public World createWorld(String name);

    /**
     * Unload the world assigned to the SWorld-lib instance.
     * This method loops through loaded chunks while saving and unloading them.
     *
     * @return true if success, false if fail.
     */
    public boolean unloadWorld();

    /**
     * Get the world assigned to the SWorld-lib instance.
     *
     * @return Bukkit World
     */
    public World getAssignedWorld();
```