The easiest way to describe how the pipeline works is with an example. Here's a "standard" run, which aligns, subtracts (combining implicitly), and extracts transient candidates.

```
$ sdi read -d _/path/to/fits_dir/_ align subtract extract write -d _/path/to/output_
```

Running `sdi` alone will give you a list of commands that you can chain between `read` and `write` (you can also culminate in `display` rather than `write`, or do both in sequence).

## The Details

The pipeline is basically like a game of hot potato. The first command goes and finds a potato, and then this potato is passed from command to command, with each command making changes to the potato as necessary.

## HDULS 
Each potato is an HDUL: a list of HDUs. Each HDUL can have any number of HDUs, each of which is referred to by an 'extname'. For example, LCO fits files unpack into HDULs with a 'SCI' HDU and 'CAT' hdu. `hdul[extname]` (e.g. `hdul["CAT"]`) will give you the HDU with the corresponding extname.

## Testing
There exist unit tests for pipeline commands: fitsio (read and write), align, combine, extract, and subtract. These tests check that the outputs are valid and that click successfully invokes the respective command. To run a test for a specific command, simply run `sdi test -n commandName`. If no command name is given, all commands will be tested.

Note: "fitsio" will run both read and write. At this time, it is not possible to run tests on read and write separately.

## Specific Topics:

[AdaptiveBramich](https://github.com/ucsbdeepspace/sdi_pipeline/wiki/AdaptiveBramich)

[Git Basics](https://github.com/ucsbdeepspace/sdi_pipeline/wiki/Git-Basics)
