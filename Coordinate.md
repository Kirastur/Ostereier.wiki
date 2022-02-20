To support Multiworld, we need some kind of "worldless" location. So something like a "vector". But since we use block-coordinates for our spawnpoint-definition, only integer-values are need (no double). And we need a function to calculate the neighbor block coordinates form a given coordinate. So we created our own objects to store these information:

    public record Coordinate(int x, int y, int z)
        public Vector toVector()
        public Location toLocation(World world)
        public Coordinate up()
        public Coordinate down()
        public Coordinate west()
        public Coordinate east()
        public Coordinate north()
        public Coordinate south()
        public Coordinate neighbor(BlockFace blockFace)
        public static Coordinate of(Vector vector)
        public static Coordinate of(Location location)
