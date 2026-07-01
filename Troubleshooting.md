Rucola is running slow! Here are some things you can do...

- Check that you are opening rucola in your note folder, not your entire home directory or rucola will attempt to index your entire file system. 
  Run rucola in the proper folder or set a `vault_path` in the [[Configuration]] file
- Are you storing a large amount of nodes? Consider enabling `cache_index` in the options to reduce the time needed for rucola to index your notes on start-up. See [[Configuration#File management]] for more information.
- Is rucola in a git repository, particularly a very large one that encompasses more than just your note repository? Consider disabling git information in the [[Configuration]] file.