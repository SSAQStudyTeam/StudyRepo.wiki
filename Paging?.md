#lecture 9: memory

##1. goal
Store processes into memory in an efficient way.
Efficient in two ways
   - space efficiency : no waste of memory space
   - speed efficiency : fast access (address => physical location in memory)

##2. basic solution (paging)
- process = sequence of pages
- memory = sequence of page frames
- store the pages of a process in empty page frames of the memory
- remember the location of each page in a page table 
In default, 1 page= 1 page frame = 4K byte = 4096 byte = 0x1000 byte.

##3. process image
- 1 process = 4G byte
- the layout of a process can be shown roughly with printf/gdb or exactly with /proc/pid/map
  (do “man 5 proc” to see the explanation about /proc directory)

1) with gdb

~~~~ C
//ex3.c:
    int x; 
    int y; 
    
    main(){ 
       y=x+3; 
    } 
~~~~

Compile with –g option:
				
   	$ gcc -g -o ex3 ex3.c 

Now use gdb to look at the process image:
  ~~~~
  $ gdb ex3 
   .......... 
   (gdb) b main 
   (gdb) run 
   (gdb) info reg 
   ............. 
   eip = 0x8048433 
   ............. 
   (gdb) disass main 
   0x8048430 <main>: 
   ............ 
   0x8048433       : movl $0x4, 0x80495b4 
                      mov 0x80495b4, %eax 
                      add  $0x3, %eax 
                      mov  %eax, 0x80495b8 
~~~~
From above, we can guess

            code: 8048430 ~  
            x   : 80495b4 
            y   : 80495b8  
2) /proc/xxx/maps shows the layout of a process whose pid=xxx

example)
~~~~
$ ps 
  PID TTY          TIME CMD 
24427 pts/0    00:00:00 bash 
24464 pts/0    00:00:00 ex3 
24465 pts/0    00:00:00 ps 
$ cat /proc/24464/maps 
Start      end       perm offset    dev   inode       file
08048000-08049000 r-xp 00000000 03:06 614956     /home/linuxer/ex3 
08049000-0804a000 rw-p 00000000 03:06 614956     /home/linuxer/ex3 
40000000-40016000 r-xp 00000000 03:06 693611     /lib/ld-2.2.2.so 
40016000-40017000 rw-p 00015000 03:06 693611     /lib/ld-2.2.2.so 
40017000-40018000 rw-p 00000000 00:00 0 
40018000-40019000 rw-p 00000000 00:00 0 
40022000-40148000 r-xp 00000000 03:06 306519     /lib/i686/libc-2.2.2.so 
40148000-4014e000 rw-p 00125000 03:06 306519     /lib/i686/libc-2.2.2.so 
4014e000-40152000 rw-p 00000000 00:00 0 
bfffe000-c0000000 rwxp fffff000 00:00 0 
~~~~
The above map shows that process 24464 has
     code at 08048000-08049000 (page number 8048)
     data at  08049000-0804a000 (page number 8049)
     c library code at 40022000-40148000 (page number 40022 to 400147)
     c library data at 40148000-4014e000 (page number 40148 to 4014d)

####(hw 3-1) Try following program (ex1.cpp) and draw the process image layout for ex3.


~~~~ C
//ex3.cpp

#include <stdio.h>
int x;
int y[10000];
int main(){
   int k;
   int *pk;
   pk=new int;
   printf(“&main:%p &x:%p &y:%p &k:%p &pk:%p pk:%p\n”,
          &main,&x,&y,&k,&pk,pk);
   for(;;);
   return 0;
}
~~~~
~~~~ sh
# gpp –g –o ex3 ex3.cpp
# ./ex3 &
# cat /proc/(pid of ex3)/maps | more
~~~~


##4. similarity with file system
The goal is similar, and the basic solution is also similar. For a file, all information about a particular file is stored at the corresponding inode{}; for a process, all information is stored at the corresponding task_struct{}. For a file, the location of the blocks of this file is stored in inode->i_block[] table; for a process, the location of pages of this process is stored in task_struct->mm->pgd table.

example)
 

#####(hw 4-1) Draw process image layout for the following program. Which pages does the program access during the run time? Show the page numbers that the program accesses.

~~~~ C
//ex2.c

    int A[5][1024];
    int main(){
       int i,j;
       for(i=0;i<5;i++)
         for(j=0;j<1024;j++)
            A[j][i]=3;
    }
    
~~~~
##5. Three problems with paging
###1) Process is much bigger than a file while the memory is much smaller than a disk.
- All files can be stored in a disk.
- But not all processes can be stored in the physical memory.
- Solution: virtual memory, demand paging

###2) Page table itself is very large
- 1 page = 4KB
- 4GB = 4GB/4KB pages = 1MB pages
- 1MB page = 1MB*(4 bytes/frame number)= 4MB
- So we need 4M bytes for page table for each process in addition to the process body itself which is 4G bytes. If we have 1000 processes running in the system (which is not unusual), we need 4GB for page tables only.
- Solution: 2-level paging


###3) Address mapping is becoming slower
- logical address => physical address mapping is needed in paging system:
    -- the pages of a process are randomly stored in the memory page frames
    -- whenever we need a page x of a process, we have to find the corresponding 
physical frame y
    -- accessing a page of a process usually happens every 3 instructions
 movl $0x4, 0x80495b4        ; mov $4, x. access page 0x8049
                      mov 0x80495b4, %eax        ; mov x, eax. access page 0x8049
                      add  $0x3, %eax             ; add 3, eax
                      mov  %eax, 0x80495b8       ; mov eax, y. access page 0x8049
-Solution: TLB cache

##6. Solution
To use paging system, we need to solve the three problems in 5.
The basic solution is “virtual memory” and “caching”.

###1) process size too big
solution: Store only active pages of the process in memory. For other pages, just remember where they are in disk so that they can be fetched when needed.
assumption:
      
- locality of reference: the reference to pages are usually localized within a 
few number of pages (working set).
example:
 
- only some pages are stored in memory (assume 2 frames allowed per process)
- if a page not in memory is referred, we have a page fault (INT 14)
- when page fault happens, 
-- we have to expel one page to disk to make an empty frame
-- and bring the needed page from disk into memory
- the expelled page 
    -- is just destroyed if its copy exists in disk (e.g. code page)
    -- goes to swap space if it is a dynamically generated page
    ("swapon -s" will show the partition/file location of the swap space)
- the system needs to know which page is where in disk: VMS list for each process
(task_struct->mm->mmap)

example of VMA list:

~~~~ C
#include <stdio.h> 
#include <stdlib.h> 
int i=1; int j=10; int k[10000]; 
main(){ 
   char * x; 
   j=i+5; 
   x = (char *)(1024*1024); 
   printf("%x", x); 
   scanf("%d", &i); 
} 
~~~~
Compile above to get an executable file xx. 

~~~~ sh
$gcc -o xx xx.c 
$./xx 
40152008 
~~~~

Get the process image of xx. 

~~~~ sh
$ps -a 
.......... 
23277 .......... xx 
$cat /proc/23277/maps 
08048000-08049000 r-xp 00000000 03:06 614954     /home/kchang/xx   
08049000-0804a000 rw-p 00000000 03:06 614954     /home/kchang/xx   
0804a000-08054000 rwxp 00000000 00:00 0                -- bss(k[10000]) 
40000000-40016000 r-xp 00000000 03:06 693611    /lib/ld-2.2.2.so –-loader code 
40016000-40017000 rw-p 00015000 03:06 693611     /lib/ld-2.2.2.so -- loader data 
40017000-40018000 rw-p 00000000 00:00 0 
40018000-40019000 rw-p 00000000 00:00 0 
40019000-4001a000 rw-p 00000000 00:00 0 
40022000-40148000 r-xp 00000000 03:06 306519     /lib/i686/libc-2.2.2.so --c lib 
40148000-4014e000 rw-p 00125000 03:06 306519     /lib/i686/libc-2.2.2.so -- c lib 
4014e000-40152000 rw-p 00000000 00:00 0 
40152000-40253000 rw-p 00000000 00:00 0                   -- heap for malloc
bfffe000-c0000000 rwxp fffff000 00:00 0 

~~~~
Now the VMA list is
 

####hw 6-1) How many page faults will the program in hw4-1) generate? Explain your reasoning.

####hw 6-2) Confirm your answer in hw6-1) by defining a new system call, sys_show_pfcnt(), in mm/mmap.c, which displays the number of page faults generated so far. 
     extern int pfcnt;
     void sys_show_pfcnt(){
        printk("page fault count so far:%d\n", pfcnt);
     }
The "pfcnt" should be increased by one whenever there is a page fault. Now you call this system call before and after the double loop in hw6-1) and see the difference. 

####hw 6-3) Make a system call that prints vma information of the current process, and write a user program that displays the VMA list with it. Confirm that this result matches to those in /proc/xxxx/maps.

- Use system call 31 which is not used currently.
- Modify the system call table so that system call 31 is redirected to sys_get_VMAlist.
- Provide sys_get_VMAlist() in mm/mmap.c. This function will display all vma's of the current process.
       struct vm_area_struct *temp=current->mm->mmap;
       for(;;){
          if (temp==NULL) break; // we are done
          display temp->vm_start, temp->vm_end, 
                  temp->vm_file->f_dentry->d_name.name;
          temp=temp->vm_next;
      }
- Write a user program that invokes system call 31

####hw6-4) Count the number of page faults when you run following ex1 and ex2 by using sys_show_pfcnt(). Explain the results. Also compare the running time of each code (use gettimeofday() function) and explain why they differ. 
~~~~ C
double getUnixTime(){
   struct timeval tv;
   gettimeofday(&tv, (void *)NULL);
   return (tv.tv_sec + tv.tv_usec/1.0e6);
}
……

double stime, etime, diff;
stime=getUnixTime();
                    
 …… code …….
                     
etime=getUnixTime();
diff=etime-stime;
printf(“the elapsed time:%f\n”, diff);

 ~~~~

~~~~ C
//ex1.c
 #include <unistd.h>
 #include <sys/time.h>
 int A[8192][8192];
 double getUnixTime(){
   …………….
}
 void main(){
       int i,j;
       syscall(17);  // display pfcnt
       call getUnixTime() and remember the stime…….
       for(i=0;i<8192;i++)
         for(j=0;j<8192;j++)
            A[i][j]=3;
       call getUnixTime() and compute diff and print it…….
       syscall(17);    // display pfcnt again

//ex2.c
    same as ex1.c except
    change A[i][j]=3; to A[j][i]=3;

(If your vm dies, reduce the array size)
~~~~


###2) page table size too big
solution: two-level paging
- only the active pages of a process is stored in memory
- similarly only the active pages of the page table is stored in memory
     -- page table itself is divided into pages (we call this page a “directory”)
     -- we need a directory table which shows which directory goes to which frame
example)

Suppose we have a process which has only two pages(page 1 and 2099) that are stored in memory as below:
 
The page table should look like as the left picture in below:
 
Since storing this entire page table into memory is inefficient, we divide the page table into a number of pages(which are called directories), store only the active directories, and store the directory table which shows which directory is stored in which frame. In above, we can see only dir0 and dir2 are stored in frame 14 and frame 74 respectively. The final memory that contains our process and page table looks as below:
 

1-level paging requires 2+1024=1026 frames while 2-level paging requires only 5 frames.

###3) logical address to physical address mapping becomes slow

solution: use TLB(Translation Lookaside Buffer) cache

- TLB contains (page#, frame#) pairs for recently referred pages.
- 22 entries in Motorola68030, 32 entries in Intel 486
- 98% hit-rate in Intel 486
pg #	fr #
34	42
33	51
.......	...........
 	 
 	 
~~~~
- address mapping (logical addr => physical addr):
     1. logical addr = (page, offset) : 8195 = (page 2, offset 3)
     2. page 2 in TLB?
     3. if yes (TLB hit), return frame #
     4. else (TLB miss), go to page table
     5. page 2 has frame # in the page table?
     6. if yes (page table hit), return frame # 
     7. else (page table miss), raise interrupt 14 (page fault exception)
     8. ISR for int 14 go to disk, copy the page into a free frame, report this frame # in
       the page table and TLB, and go to step 1.

- step 1 to 7 is executed by MMU(Memory Management Unit) hardware. step 8 is
  executed by OS
~~~~
 

##7. Implementation of paging in Linux

###7.1. process image, page table, page frame

####1) process image: current->mm->mmap (VMA list)
   ~~~~ C
   struct mm_struct{
      .............
      struct vm_area_struct *mmap;
      ..........
   };
   struct vm_area_struct{
         .........
         unsigned long  vm_start;
         unsigned long  vm_end;
         struct file *     vm_file;
         struct vm_area_struct *vm_next;
         .........
   }
~~~~

###7.2) page table: current->mm->pgd 

pgd is a pointer to Page Global Directoy. 
~~~~ C
struct mm_struct{
      .............
      pgd_t * pgd;  
      ..........
};
~~~~
pgd[x] has the physical address of the frame where page table x resides.

>####hw 7-1) Make a system call, sys_get_phyloc(), which will display the physical address of main().
>1) Write a simple program that prints the address of main().
>2) Call sys_get_phyloc() in this program.
>3) sys_get_phyloc() function will perform following steps in order:

> - step1: print the value of PGDIR_SHIFT, PTRS_PER_PGD, PAGE_SHIFT, PTRS_PER_PTE
PGDIR_SHIFT=22: number of shifting to extract directory number from a logical address. Logical address 0x080484a4 = (dir 20h, page 48h, offset 4a4h)
		 pgd_index=20h, pte_index=48h
> PAGE_SHIFT=12: number of shifting to extract page number from a logical address.
> PTRS_PER_PGD=1024: number of directory entries in a directory table
> PTRS_PER_PTE=1024: number of frame pointer entries in a directory

> - step2: print the location of directory table of the current process: x
> - step3: print the location of directory table entry for main(): y
       y= (directory table location) + (directory entry index); 
       Each directory entry is 4 bytes. 
       Directory entry index for virtual address "addr" is
                addr >> PGDIR_SHIFT
> - step4: print the physical location of the directory (partial page table) for main():pdir 
       pdir= *y & 0xfffff000; // the physical address should be at frame boundary

> - step5: print the virtual address of this directory: vdir
       vdir = pdir + 0xc0000000; // physical to virtual mapping for kernel address

> - step6: print the location of the frame entry for main(): k
       k = (directory location) + (frame entry index); // each entry is 4 bytes
> - step7: print the physical location of frame for main(): pfr
       pfr = *k & 0xfffff000; // the physical address should be at frame boundary
> - step8: print the physical address of main(): pmain
 
> - step9: print the virtual address for the physical address of main(): vmain
 
> - step10: display the first 4 bytes in it and compare them with the first 4 bytes of main in the original executable file(use "objdump -d program-name" to see the first 4 bytes of main in the original program). If they are same, you have the correct physical address of main.

###7.3) page frame table: mem_map
	struct page * mem_map; // array of struct page
page{  } is a page descriptor: it has the information of the corresponding page frame.
Each descriptor is 32 bytes. For 4GB ram, we have 2\*\*32/2\*\*12=2\*\*20 frames. This means we need 2\*\*20 memory descriptors, which will require 2\*\*20 \* 32 bytes=32 MB.

virt_to_page(addr): yields the location of the page descriptor for virt address “addr”
pfn_to_page(pfn): yields the location of the page descriptor for frame number “pfn”
page_to_pfn(page); frame number for page descriptor “page”
page_address(pfn_to_page(pfn)): yields the virtual address of the frame

~~~~ C
struct page {
   unsigned long flags; // property of this frame
   atomic_t  _count;  // page frame's reference number. -1 if free
   .....
}

struct mm_struct{
   unsigned long nr_ptes; // number of page tables(directories) this process is using
   .........
}
~~~~


####hw 7-2) For the code in hw 6-4, display the number of page tables used by the code after every 1024 iterations of the outer loop.


####hw 7-3) physical_address >> PAGE_SHIFT will produce the pfn (physical frame number). pfn_to_page(pfn) will give the page descriptor location for pfn. Examine the page descriptor for address 0x8048000.
