```kotlin
childFragmentManager.replace {
   this.viewPager
   this.tabLayout = TAB_LAYOUT // optional
   this.pageTransformer = VIEW_PAGER.PAGE_TRANSFORMER //optional

   this.addPage(title= "TAB 1", fragment = FRAGMENT)
   this.addPage(title= "TAB 2", fragment = FRAGMENT)
   this.addPage(fragment = FRAGMENT) //title is optional if tablayout is null
}
```