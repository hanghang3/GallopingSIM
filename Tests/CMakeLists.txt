add_test(NAME GallopingSIM.Example COMMAND Solution_main)
set_tests_properties(GallopingSIM.Example PROPERTIES
    PASS_REGULAR_EXPRESSION "Validated 3 nodes and 2 cables")
