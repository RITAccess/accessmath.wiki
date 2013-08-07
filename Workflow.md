```text
* (master)
|
|     * (development)
|     |
* merge release and tag
| \   | 
|  (release/version-number)
|  |  |                                        \ \      / /__  _ __| | _|  ___| | _____      __    
|  |  |                                         \ \ /\ / / _ \| '__| |/ / |_  | |/ _ \ \ /\ / / 
|  *  |                                          \ V  V / (_) | |  |   <|  _| | | (_) \ V  V /
|   \ *                                           \_/\_/ \___/|_|  |_|\_\_|   |_|\___/ \_/\_/ 
|    \|
|     *
|     |  * (bug-fix/bug-name)
|     | /     - rebase major bug fixes
|     *  
|     |  * (feature/feature-name)
|     | /     - merge major features
|     *
|     | 
|     * Small fixes in development
|     |
|     |
|     * update developent against master 
|    /|
| __/ |
|/    |
* merge hotfix into master
|\    |
| \   |    
|  *  |  
|  |  |   
|  * (hotfix/bug-name)
| /   |
|/    |
*     |
|     |
|     |
|     |
|     |
|     |
|     |
|     |
|     |

```