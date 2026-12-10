# Perl

### Project Structure

Perl projects should follow the following directory structure:

```
bin/
lib/
data/
```

Executable scripts should be placed in `bin` and library files should be stored in `lib`. Each package should have its own module, and a hierarchy should be used (e.g. if a module `Project::Config` exists then two files should be present: `lib/Project.pm` and `lib/Project/Config.pm`

### Module Structure

```perl
package Project;
use strict;
use warnings;

use other_modules;


sub new {
    my ($class, %args) = @_;
    my $self = {};
    bless($class, $self);
    return $self;
}


sub method {
    my $self = shift;
    my $arg1 = shift;
    my $arg2 = shift;
}


1;
```

### Script Structure

```perl
#!/bin/env perl
use strict;
use warnings;

use Cwd qw(abs_path);
use File::Basename qw(dirname);
use lib dirname(abs_path(__FILE__)) . "/../lib"; # Assuming script is in bin/

use Getopt::Long;
use other_modules;


# Optional
my ($arg1, $arg2);
my $result = GetOptions(
    "arg1=s"        => \$arg1,
    "arg2=s"        => \$arg2,
);

```

### Conventions

Variables and class methods should be named logically in the camel-case style (e.g. `my $thisIsACamelCaseVariable`).

Constants that are exported should be all caps.

Subroutines that are exported should be named logically in snake-case style (e.g. `sub exported_routine`).  This allows quick distinction between a class method, local subroutine, and exported subroutines.

All code should have strict and warnings enforced.

Size of array: `if (@array > $N) {`

Return references to hashes or arrays rather than the actual object.

Pass references to hashes and arrays rather than pass the actual object.

Exceptions to this rule can be made where it makes sense to expand the return values or method parameters.  For example: `map { print("val: $_\n"); } method("arg");` or `join(",", method())`

All functions, including built-ins, should use parentheses.

Public methods and exported subroutines should have a section in POD at the end of the file that describes the use and function.

Private methods can optionally have a comment header describing the use and function.

