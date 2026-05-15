<img align="left" width="80" height="80" src="https://raw.githubusercontent.com/Hydro74000/ngPost/master/src/resources/icons/ngPost.png" alt="ngPost">

# ngPost

## Command Line Usage

<pre>
Syntax: ngPost (options)* (-i <file or folder> | --auto <folder> | --monitor <folder>)+
        --help             : Help: display syntax
        -v or --version    : app version
        -c or --conf       : use configuration file (if not provided, we try to load $HOME/.ngPost)
        --disp_progress    : display cmd progressbar: NONE (default), BAR or FILES
        -d or --debug      : display extra information
        --fulldebug        : display full debug information
        -l or --lang       : application language
        --check            : check nzb file (if articles are available on Usenet)
        -q or --quiet      : quiet mode (no output on stdout)

// automated posting (scanning and/or monitoring)
        --auto             : parse directory and post every file/folder separately. You must use --compress, should add --gen_par2, --gen_name and --gen_pass
        --monitor          : monitor directory and post every new file/folder. You must use --compress, should add --gen_par2, --gen_name and --gen_pass
        --rm_posted        : delete file/folder once posted. You must use --auto or --monitor with this option.

// quick posting (several files/folders)
        -i or --input      : input file to upload (single file or directory), you can use it multiple times
        -o or --output     : output file path (nzb)
        -x or --obfuscate  : obfuscate the subjects of the articles (CAREFUL you won't find your post if you lose the nzb file)
        -g or --groups     : newsgroups where to post the files (coma separated without space)
        -m or --meta       : extra meta data in header (typically "password=qwerty42")
        -f or --from       : poster email (random one if not provided)
        -a or --article_size: article size (default one: 716800)
        -z or --msg_id     : msg id signature, after the @ (default one: ngPost)
        -r or --retry      : number of time we retry to an Article that failed (default: 5)
        -t or --thread     : number of Threads (the connections will be distributed amongs them)
        --gen_from         : generate a new random email for each Post (--auto or --monitor)

// for compression and par2 support
        --tmp_dir          : temporary folder where the compressed files and par2 will be stored
        --rar_path         : RAR absolute file path (external application)
        --rar_size         : size in MB of the RAR volumes (0 by default meaning NO split)
        --rar_max          : maximum number of archive volumes
        --par2_pct         : par2 redundancy percentage (0 by default meaning NO par2 generation)
        --par2_path        : par2 absolute file path
        --pack             : Pack posts using config PACK definition (subset of COMPRESS, GEN_NAME, GEN_PASS, GEN_PAR2)
        --auto_compress    : alias of --pack: enable auto-packing using the config PACK definition
        --compress         : compress inputs using RAR or 7z
        --gen_par2         : generate par2 (to be used with --compress)
        --rar_name         : provide the RAR file name (to be used with --compress)
        --rar_pass         : provide the RAR password (to be used with --compress)
        --gen_name         : generate random RAR name (to be used with --compress)
        --gen_pass         : generate random RAR password (to be used with --compress)
        --length_name      : length of the random RAR name (to be used with --gen_name), default: 17
        --length_pass      : length of the random RAR password (to be used with --gen_pass), default: 13
        --rar_no_root_folder: Remove root (parent) folder when compressing Folders using RAR

// NFO options
        --keep_nfo_extension: Keep the .nfo extension visible when obfuscating file names
        --nzb_copy_nfo     : Copy the original .nfo file next to the generated nzb

// VPN overrides (one-shot for this run, not saved to config)
        --vpn              : Force all NNTP connections through the configured VPN (master switch ON)
        --no_vpn           : Disable VPN for this run (master switch OFF, per-server useVpn ignored)
        --vpn_profile      : Select the active VPN profile by name (must exist in config)

// you can provide servers in one string using -S and/or split the parameters for ONE SINGLE server
        -S or --server     : NNTP server following the format (&lt;user&gt;:&lt;pass&gt;@@@)?&lt;host&gt;:&lt;port&gt;:&lt;nbCons&gt;:(no)?ssl
        -h or --host       : NNTP server hostname (or IP)
        -P or --port       : NNTP server port
        -s or --ssl        : use SSL
        -u or --user       : NNTP server username
        -p or --pass       : NNTP server password
        -n or --connection : number of NNTP connections

Examples:
  - with VPN override: ngPost-v5.2.0-x86_64.AppImage -i /data/myPost --pack --vpn --vpn_profile Mullvad-NL
  - with monitoring: ngPost-v5.2.0-x86_64.AppImage --monitor /data/folder1 --auto_compress --rm_posted --disp_progress files
  - with auto post: ngPost-v5.2.0-x86_64.AppImage --auto /data/folder1 --compress --gen_par2 --gen_name --gen_pass --rar_size 42 --disp_progress files
  - with NFO options: ngPost-v5.2.0-x86_64.AppImage -i /data/myPost --auto_compress --keep_nfo_extension --nzb_copy_nfo
</pre>
