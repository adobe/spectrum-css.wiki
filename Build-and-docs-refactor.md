# What is needed
The overview of what we want to do is update our documentation system to rely on Storybook, as this will provide a standardized and more thorough UI for documenting the API of each component.  A benefit from this migration will be an improved ability to run visual regression tests for the components. The approach should align with how Spectrum Web Components works.

Since we will no longer need the documentation building aspects of our current build system, a parallel effort will be explore replacing Gulp with node scripts that make direct calls to postcss and file manipulation functions that produce the same output as we currently have.

# Documentation changes
Some research into this is underway by Cassondra and Patrick. They will update this wiki (including replacing this sentence) when they have findings to share and directions for how to migrate a components.

## Todo 
[ ] Share research results (here or in another document)   
[ ] Document steps to migrate a component (here or in another document)  
[ ] Implement a new VRT system based on new docs   

# Build system changes
Some research into this is underway by Cassondra and Patrick. They will update this wiki (including replacing this sentence) when they have findings to share and directions for how to migrate a components   

## Todo 
[ ] Share research results (here or in another document)   
[ ] Document steps to migrate a component (here or in another document)   
[ ] Implement a new VRT system based on new docs   


# Tool Audit Results

## bundle-builder
* The tool that grabs everything and puts it into a singular bundle.
* We shouldn’t use this going forward.
* Recommendation: deprecate and remove from build.

## component-builder
* builds everything that isn’t migrated to core tokens
* potentially needed until core tokens migration is complete
* **Recommendation**: potentially deprecate and remove if we can achieve what this does with a new build process/simpler build process

## component-builder-simple
* builds components that are being migrated to core tokens
* needed for newly migrated components
* **Recommendation**: potentially deprecate and remove if we can achieve what this does with a new build process/simpler build process

## conventional-changelog-spectrum
* builds a changelog via conventional commits
* is envoked post-merge into `main` & during the release process (probably involves Lerna)
* **Recommendation**: might need this. Maybe there’s a new/better way to use an existing 3rd party npm module instead of using/maintaining our own.

## postcss-combininator
* combines multiple blocks of custom properties
* **Recommendation**: might need this? Might not? This might be a thing that is specific to Spectrum CSS, and it might just be a nice-to-have to save ourselves when we define a custom property in Spectrum and don’t define it in Express. Let’s check with SWC.

## postcss-dropdupedvars
* de-dupes any double-defined vars.
* **Recommendation**: can probably be rewritten in a new/better way.

## postcss-droproot
* Removes the :root rules from your css
* **Recommendation**: keep until all components are migrated, remove when migration is complete. Might need this in certain cases.

## postcss-dropunusedvars
* de-dupes any double-defined vars.
* Recommendation: can probably be rewritten in a new/better way.


## postcss-remapvars
* I don’t think we necessarily need this for any components that are being migrated to core tokens
* This is necessary for old components, though.
* **Recommendation**: keep until all components are migrated, remove when migration is complete

## postcss-splitinator
* used in components that have been migrated to core tokens
* assess for any refactoring

## postcss-transformselectors
* modifies existing selectors
* doesn’t appear to actually be used anywhere
* Is this really necessary?

## postcss-varfallback
* uses the “fallback” value of any var reference
* doesn’t appear to actually be used anywhere
* feels like this is an optimization, but custom property fallbacks work without this.
* Is this really necessary?


## test-builder
* creates the visual reagression test
* **Recommendation**: keep until all components are migrated, remove when migration is complete and change to new vrt generation if being built parallely


