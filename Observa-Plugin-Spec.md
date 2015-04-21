<h3>This is a *DRAFT* of the Observa plugin specification for 0.x releases.</h3>

A plugin consists of a folder containing a JSON file, and then any additional resources needed.

Example: ````observa_plugin_example````

This would be a correct folder for a plugin named 'example'.

Inside ````observa_plugin_example```` we would have the following:

    example.json

We could include extra files if we needed them, like a shell script, or another Node.js executable script.

Here's the contents of ````example.json````:

````{
"plugin": "example",
"name": "Example Plugin",
"action": "wget -o"
}````

<b>Plugin</b> is the single word plugin name used by the program.

<b>Name</b> is the human-readable plugin name that is published to the UI.

<b>Action</b> is the string passed to the shell for execution. Currently, Observa expects to be able to specify the output location and then the resource desired. So, the full string that gets passed to the shell to execute might be:

````wget -o /tmp/observa/1.mp4 http://example.com/video.mp4````

<h2>UP FOR CONSIDERATION:</h2>

1. Utilize a token replacement system to allow more flexibility with the action line.

An example:

````"action" : "wget -o %observa_download_location% %observa_requested_resource%"````

or something to that effect.
