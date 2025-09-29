1. Use [ProcessExplorer](https://learn.microsoft.com/en-us/sysinternals/downloads/process-explorer) to dump a full dump.

2. create `ree-path-search.txt` to include all the files.  
Sample Content of txt:
    ```
    C:\Program Files (x86)\Steam\steamapps\common\MonsterHunterWilds\re_chunk_000.pak
    C:\Program Files (x86)\Steam\steamapps\common\MonsterHunterWilds\re_chunk_000.pak.sub_000.pak
    C:\Program Files (x86)\Steam\steamapps\common\MonsterHunterWilds\re_chunk_000.pak.patch_001.pak
    C:\Program Files (x86)\Steam\steamapps\common\MonsterHunterWilds\re_chunk_000.pak.sub_000.pak.patch_001.pak
    C:\Program Files (x86)\Steam\steamapps\common\MonsterHunterWilds\re_chunk_000.pak.patch_002.pak
    C:\Program Files (x86)\Steam\steamapps\common\MonsterHunterWilds\re_chunk_000.pak.sub_000.pak.patch_002.pak
    C:\Program Files (x86)\Steam\steamapps\common\MonsterHunterWilds\dlc\re_dlc_stm_3308900.pak
    C:\Program Files (x86)\Steam\steamapps\common\MonsterHunterWilds\dlc\re_dlc_stm_3308900.pak.sub_000.pak
    ```

3. grab the [ree-path-searcher](https://github.com/eigeen/ree-path-searcher) and run:
    ```
    ree-path-searcher.exe --pak-list ree-path-search.txt --dmp MonsterHunterWilds.dmp
    ```

4. Get `output.list` and `output_raw.list`.  
    You might want to do some brute force search base on the `output_raw.list` (with Ando's [tutoral](https://gist.github.com/Andoryuuta/2b60053ffa15d50312821a46b93598ee) to get the file extension).  
    Or just use the `output.list` which should contain almost all important files you need.

> [!IMPORTANT]  
> When you get the updated list, remember to remove the duplicated entry.  
> The entry should be case **insensitive**.  
> It is possible we found the path from raw data has different cases.  
> We should always remove the same entry with different case in the updated list before merge into the old list.