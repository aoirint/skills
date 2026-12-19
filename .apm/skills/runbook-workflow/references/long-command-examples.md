# Long Command Examples

For multiline POSIX shell commands, start with the command and subcommand.
Indent continuing lines by two spaces and end each except the last with a
backslash. Keep an option and its value on the same line. Leave command,
subcommand, and option names unquoted. Use single quotes for literals and
double quotes for shell expansions.

## Docker

Use Docker's documented long option names. Put the image on its own line,
then show the arguments passed to the container. Use `--volume './:/work'`
when mounting the entire current directory read-write at `/work`. Preserve
the intended source, destination, and access mode for other mounts.

An example with a local image that reads `input.txt` and writes `output.txt`:

```sh
docker run \
  --rm \
  --volume './:/work' \
  --workdir '/work' \
  'example-tool:local' \
  'input.txt' \
  'output.txt'
```

## FFmpeg

Use FFmpeg's documented option names, including names such as `-i` and `-vn`.
Keep input and output options in their original order, and put the output
path on its own line.

Extract audio as FLAC from `input.mp4`:

```sh
ffmpeg \
  -i 'input.mp4' \
  -vn \
  -c:a 'flac' \
  'output.flac'
```
