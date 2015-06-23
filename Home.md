# Welcome

Welcome to the project wikiii !

#Authors
* Thomas Abot (Triskell)
* Thibaut Charles (CromFr)

# Index

* [Why D language?](WhyD)
* [Platform-related information](Platform)
* [Environment setup](Env)
* [Building the project](Build)
* [Current status (26/06/2015)](Current-status)


# TODO
Print stacktrace on segfault (may need to be enabled)
From vibed documentation (bottom)
```d
import etc.linux.memoryerror;
static if (is(typeof(registerMemoryErrorHandler)))
	registerMemoryErrorHandler();
```