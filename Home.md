# Honest Profiler

Honest Profiler has two main benefits over other sampling profilers on the JVM:

1. It accurately profiles applications, avoiding an inherent bias towards places that have safepoints.
2. It profiles applications with significantly lower overhead than traditional profiling techniques, making it suitable for use in production.

NB: Honest Profiler relies on an internal API within the SUN/Oracle/OpenJDK JVM. We make no guarantees about it working on other JVMs.

## As a User

* [Why would I want to use Honest Profiler?](Motivation)
* Download from <http://insightfullogic.com/media/honest-profiler.zip> and unzip
* [How to Run](How to Run)
* [Mailing List](https://groups.google.com/forum/#!forum/honest-profiler)

## As a Contributor

* [The Profiling Approach](The Profiling Approach)
* [How to build](How to build)
* [Javascript Specific Docs](Javascript)
* [Architecture](Architecture)
