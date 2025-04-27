
- In `Log4J2` always add the class to `LogManager.getLogger(MyService.class)` to create the logger. With `LogManager.getLogger()` CheerpJ otherwise has problems to find the current class on the call stack
  -  https://github.com/axkr/symja_android_library/commit/e808ec44cdec87f710cf79e69b2c30bcb2eacb11
- in `Apfloat` library a system property was introduced to disable JMX:
  -  https://github.com/mtommila/apfloat/issues/61
- in the `cheerpjInit` function add `javaProperties: ["log4j2.disableJmx=true", "apfloat.disableJmx=true"]` to disable JMX