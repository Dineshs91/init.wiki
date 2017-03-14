## Python Call Graph

    sudo pip install pycallgraph
    sudo apt-get install graphviz

#### Usage

```py
from pycallgraph import PyCallGraph
from pycallgraph import Config
from pycallgraph import GlobbingFilter
from pycallgraph.output import GraphvizOutput

config = Config()
config.trace_filter = GlobbingFilter(exclude=[
    'logging.*',
])

# The code to be profiled.
with PyCallGraph(config=config, output=GraphvizOutput()):
    code_to_profile()
```

## PDB

```
import pdb

pdb.set_trace()
```
Execution stops at `pdb.set_trace()` and a python shell is displayed. Variables in that scope can be printed and other things can be done. After you are done, type `c` and press enter to continue.