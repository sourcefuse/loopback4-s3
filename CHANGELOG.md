## Release [v12.1.0](https://github.com/sourcefuse/loopback4-s3/compare/v12.0.0..v12.1.0) December 22, 2026
Welcome to the December 22, 2026 release of loopback4-s3. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-s3/issues/298) :- [feat(deps): move to loopback 8 ](https://github.com/sourcefuse/loopback4-s3/commit/8c3a5b2f3c0411fd9cde495a82d13fa6aa1e8b33) was commited on December 21, 2026 by [Piyush Singh Gaur](mailto:piyush.singh@sourcefuse.com)
    
      - Bump @loopback/core to ^8.0.0, @loopback/boot and @loopback/context to
      
      - ^9.0.0, and the dev-only @loopback/rest and @loopback/rest-explorer to
      
      - ^16.0.0 and ^9.0.0. Add dev-tree overrides for @loopback/core,
      
      - @loopback/rest and @loopback/repository because LoopBack 8 packages still 
      
      - declare LoopBack 7 peer ranges.
      
      - GH-298
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v12.0.0](https://github.com/sourcefuse/loopback4-s3/compare/v11.0.0..v12.0.0) December 14, 2026
Welcome to the December 14, 2026 release of loopback4-s3. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-s3/issues/296) :- [chore(deps)!: compile with typescript 7 and support node 26 ](https://github.com/sourcefuse/loopback4-s3/commit/6407c9d29510707ec395bd4828ce4c214a8ad45d) was commited on December 11, 2026 by [Piyush Singh Gaur](mailto:piyush.singh@sourcefuse.com)
    
      - * chore(deps): compile with typescript 7 and support node 26
      
      - move dev tooling to @loopback/build 13, testlab 9 and eslint-config 17,
      
      - @types/node 22 and typescript-eslint ~8.72.2. lb-tsc runs on @typescript/native
      
      - 7.0.2, with typescript aliased to
      
      - @typescript/typescript6 for eslint. add node 26 to engines and the ci matrix,
      
      - and ignore src/release_notes in eslint. the loopback 7 runtime and aws sdk
      
      - versions are unchanged.
      
      - GH-296
      
      - BREAKING CHANGE: Yes
      
      - * fix(deps): fix trivy
      
      - relock cross-spawn to 7.1.2 to clear CVE-2026-137199, -137197 and -137198.
      
      - GH-296
      
  
  - [](https://github.com/sourcefuse/loopback4-s3/issues/Refs 293) :- [fix(deps): override glob, minimatch and hyperid and move nyc to 18 ](https://github.com/sourcefuse/loopback4-s3/commit/a84e21bc46143efa2336a03282dbc2fc1430450c) was commited on November 19, 2026 by [Piyush Singh Gaur](mailto:piyush.singh@sourcefuse.com)
    
      - * fix(deps): override glob, minimatch and hyperid and move nyc to 18
      
      - Clears the Vantage trivy findings for glob and minimatch, plus uuid.
      
      - - overrides: glob ^14.0.2, minimatch ^11.0.1, hyperid ^4.0.0
      
      - - nyc ^17.1.0 -&gt; ^18.0.0: nyc 17 calls promisify(require(&#39;glob&#39;)) and breaks on
      
      - glob 14
      
      - Closes GH-293
      
      - * fix(deps): limit the glob and minimatch overrides to the affected ranges
      
      - The flat glob and minimatch overrides also reached packages that never asked
      
      - for those versions. commitizen was forced onto glob 14, which has no default
      
      - export, so git cz failed
      
      - (the prepare-commit-msg hook hides the error).
      
      - - glob@&gt;=9 and minimatch@&gt;=7 selector keys replace the flat keys (same target
      
      - versions)
      
      - - the keys match the advisory ranges, so commitizen and yamljs keep glob 7.2.3
      
      - - eslint and its helpers keep minimatch 3.1.5, filelist keeps 5.1.9
      
      - - mocha, rimraf, nyc, boot, build, juggler and typescript-estree move to glob
      
      - 14 or minimatch 11
      
      - Refs GH-293
      
  
  - [](https://github.com/sourcefuse/loopback4-s3/issues/Refs 0) :- [docs(chore): point developing guide link to this repo&#39;s DEVELOPING.md ](https://github.com/sourcefuse/loopback4-s3/commit/061fa2987fe7355ab34281ec8c92e8c8cb34f4b2) was commited on October 30, 2026 by [Piyush Singh Gaur](mailto:piyush.singh@sourcefuse.com)
    
      - * docs(chore): point developing guide link to this repo&#39;s DEVELOPING.md
      
      - - replace the Developing section link in README.md and docs/README.md
      
      - - the link now points to this repo&#39;s own DEVELOPING.md
      
      - Refs GH-0
      
      - * fix(deps): bump brace-expansion and msgpack5 to resolve trivy vulnerabilities
      
      - - bump brace-expansion 1.1.18 to 1.1.21 (CVE-2026-102276)
      
      - - bump brace-expansion 5.0.9 to 5.0.12 (CVE-2026-102278)
      
      - - bump msgpack5 6.0.2 to 6.1.0 (CVE-2026-107300, CVE-2026-107302)
      
      - Refs GH-0
      
  
  - [](https://github.com/sourcefuse/loopback4-s3/issues/280) :- [fix(ci-cd): bump github actions to node 24 runtimes ](https://github.com/sourcefuse/loopback4-s3/commit/959d7fa0b29ceaa3c28f468df7a27a35936ab477) was commited on August 26, 2026 by [Piyush Singh Gaur](mailto:piyush.singh@sourcefuse.com)
    
      - * fix(ci-cd): bump github actions to node 24 runtimes
      
      - - bump actions/checkout from v4 to v5 in main.yaml, release.yaml,
      
      -  sync-docs.yaml (both checkout steps) and trivy.yaml
      
      - - bump actions/setup-node from v4 to v5 in main.yaml and release.yaml
      
      - - set release.yaml node-version from &#39;22&#39; to &#39;24&#39;
      
      - - drop the stale &#34;UPDATED to v4&#34; trailing comment in release.yaml
      
      - - keep the main.yaml CI matrix at [22, 24] so node 22 coverage is retained
      
      - - leave the SHA-pinned aquasecurity/trivy-action untouched
      
      - clears the &#34;Node.js 20 is deprecated&#34; GitHub Actions annotation, since 
      
      - checkout@v4 and setup-node@v4 declare using: node20 while the v5 majors declare
      
      - using: node24.
      
      - GH-280
      
      - * fix(deps): fix trivy
      
      - Regenerate package-lock.json from scratch and apply npm audit fix to clear 
      
      - vulnerabilities reported by the Trivy scan.
      
      - GH-280
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v11.0.0](https://github.com/sourcefuse/loopback4-s3/compare/v10.1.0..v11.0.0) June 16, 2026
Welcome to the June 16, 2026 release of loopback4-s3. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-s3/issues/274) :- [refactor(chore): remove Node js 20 support ](https://github.com/sourcefuse/loopback4-s3/commit/ec3b1d61c04ad03f188c239da85a22993efe8529) was commited on June 16, 2026 by [Sourav](mailto:sourav.kashyap@sourcefuse.com)
    
      - remove Node js 20 support
      
      - BREAKING CHANGE: yes
      
      - GH-274
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v10.1.0](https://github.com/sourcefuse/loopback4-s3/compare/v10.0.0..v10.1.0) April 21, 2026
Welcome to the April 21, 2026 release of loopback4-s3. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-s3/issues/) :- [chore(deps): upgraded to latest dependencies ](https://github.com/sourcefuse/loopback4-s3/commit/14591dc38f6ead259a1ffef583ca60f452a1c162) was commited on April 21, 2026 by [Sourav](mailto:sourav.kashyap@sourcefuse.com)
    
      - * chore(deps): upgraded to latest dependencies
      
      - * chore(deps): upgraded to latest dependencies, comment resolved
      
      - * chore(deps): resolving package release issues
      
      - resolving package release issues
      
      - GH-262
      
      - ---------
      
      - Co-authored-by: Vinay Gupta &lt;vinay.gupta@sourcefuse.com&gt;
      
  
  - [](https://github.com/sourcefuse/loopback4-s3/issues/243) :- [chore(ci-cd): trusted oidc publisher ](https://github.com/sourcefuse/loopback4-s3/commit/b8ad2621c0862bdcad8407f4c32ca4ddd058a7eb) was commited on October 27, 2025 by [yeshamavani](mailto:83634146+yeshamavani@users.noreply.github.com)
    
      - update workflow and package json
      
      - GH-243
      
  
  - [](https://github.com/sourcefuse/loopback4-s3/issues/) :- [feat(ci-cd): add trivy scan ](https://github.com/sourcefuse/loopback4-s3/commit/4da4b0b93cd3547fba4538680c1ab4b5569b0079) was commited on October 27, 2025 by [Vaibhav Bhalla](mailto:vaibhav.bhalla@sourcefuse.com)
    
      - add trivy scan instead of synk
      
      - GH-241
      
      - Co-authored-by: Vaibhav  Bhalla &lt;vaibhav.bhalla@SFSupports-MacBook-Air.local&gt;
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v10.0.0](https://github.com/sourcefuse/loopback4-s3/compare/v9.0.3..v10.0.0) September 8, 2025
Welcome to the September 8, 2025 release of loopback4-s3. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-s3/issues/) :- [refactor(chore): node and loopback packages version upgrade ](https://github.com/sourcefuse/loopback4-s3/commit/537fb94a5e2d0e32991582234af6f4866652c583) was commited on September 8, 2025 by [Vaibhav Bhalla](mailto:vaibhav.bhalla@sourcefuse.com)
    
      - node and loopback packages version upgrade
      
      - BREAKING CHANGE: yes
      
      - GH-239
      
      - Co-authored-by: Vaibhav  Bhalla &lt;vaibhav.bhalla@SFSupports-MacBook-Air.local&gt;
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v9.0.3](https://github.com/sourcefuse/loopback4-s3/compare/v9.0.2..v9.0.3) December 18, 2024
Welcome to the December 18, 2024 release of loopback4-s3. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-s3/issues/) :- [chore(deps): version update ](https://github.com/sourcefuse/loopback4-s3/commit/3c5343abf5a5addd94c64a275cd21a0f10fadefe) was commited on December 18, 2024 by [Sunny Tyagi](mailto:107617248+Tyagi-Sunny@users.noreply.github.com)
    
      - * chore(deps): version update
      
      -  version update
      
      -  gh-0
      
      - * chore(deps): include updates from others prs
      
      -  include updates from others prs
      
      -  gh-0
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v9.0.2](https://github.com/sourcefuse/loopback4-s3/compare/v9.0.1..v9.0.2) June 4, 2024
Welcome to the June 4, 2024 release of loopback4-s3. There are many updates in this version that we hope you will like, the key highlights include:

  - [loopback version updates](https://github.com/sourcefuse/loopback4-s3/issues/193) :- [chore(deps): loopback version updates ](https://github.com/sourcefuse/loopback4-s3/commit/8961f1d7e060d171a6f37c839b57fba4f437310a) was commited on June 4, 2024 by [Surbhi](mailto:98279679+Surbhi-sharma1@users.noreply.github.com)
    
      - loopback version updates
      
      -  GH-193
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v9.0.1](https://github.com/sourcefuse/loopback4-s3/compare/v9.0.0..v9.0.1) May 15, 2024
Welcome to the May 15, 2024 release of loopback4-s3. There are many updates in this version that we hope you will like, the key highlights include:

  - [Generate Changelog](https://github.com/sourcefuse/loopback4-s3/issues/191) :- [fix(ci-cd): step to generate changelog ](https://github.com/sourcefuse/loopback4-s3/commit/012b5fb9d22f84b954eb8de88c92b6117cf8102e) was commited on May 15, 2024 by [yeshamavani](mailto:83634146+yeshamavani@users.noreply.github.com)
    
      - add the ci workflow for pr
      
      -  GH-191
      
  
  - [copy the Readme to root as well](https://github.com/sourcefuse/loopback4-s3/issues/189) :- [docs(chore): copy the Readme to root as well ](https://github.com/sourcefuse/loopback4-s3/commit/bc585a7389585799f0ade018ffb074592ce2b4ed) was commited on May 13, 2024 by [arpit1503khanna](mailto:108673359+arpit1503khanna@users.noreply.github.com)
    
      - copy the Readme to root as well
      
      -  GH-189
      
  
  - [](https://github.com/sourcefuse/loopback4-s3/issues/) :- [chore(core): update the readme path in sync docs workflow ](https://github.com/sourcefuse/loopback4-s3/commit/0a54ea4bdc3b3cfa2522b58fc6abc26f57f905bb) was commited on March 13, 2024 by [yeshamavani](mailto:83634146+yeshamavani@users.noreply.github.com)
    
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v7.0.1](https://github.com/sourcefuse/loopback4-s3/compare/v7.0.0..v7.0.1) July 14, 2023
Welcome to the July 14, 2023 release of loopback4-s3. There are many updates in this version that we hope you will like, the key highlights include:

  - [Add ARC Branding in README](https://github.com/sourcefuse/loopback4-s3/issues/141) :- [docs(chore): add arc branding ](https://github.com/sourcefuse/loopback4-s3/commit/6c3f299a3c002fa4bc4268b0749e854053e3f3bc) was commited on July 14, 2023 by [Surbhi](mailto:98279679+Surbhi-sharma1@users.noreply.github.com)
    
      - add arc branding
      
      -  GH-141
      
  
  - [Loopback version update](https://github.com/sourcefuse/loopback4-s3/issues/125) :- [chore(deps): update loopback versions ](https://github.com/sourcefuse/loopback4-s3/commit/09fafed65f2851b195e47b8a567f25f24e7a7456) was commited on July 14, 2023 by [Shubham P](mailto:shubham.prajapat@sourcefuse.com)
    
      - `@loopback/core@5.1.0`
      
      -  GH-125
      
  
  - [Remove &lt;code&gt;/dist&lt;/code&gt; from git](https://github.com/sourcefuse/loopback4-s3/issues/138) :- [refactor(chore): remove dist ](https://github.com/sourcefuse/loopback4-s3/commit/b48c16013310f7cd1035a29ac8cff44eeabf8033) was commited on July 11, 2023 by [Shubham P](mailto:shubham.prajapat@sourcefuse.com)
    
      - it&#39;s a build folder that doesn&#39;t need to be tracked
      
      -  GH-138
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v7.0.0](https://github.com/sourcefuse/loopback4-s3/compare/v6.1.3..v7.0.0) June 7, 2023
Welcome to the June 7, 2023 release of loopback4-s3. There are many updates in this version that we hope you will like, the key highlights include:

  - [Loopback version update](https://github.com/sourcefuse/loopback4-s3/issues/125) :- [chore(deps): loopback version update ](https://github.com/sourcefuse/loopback4-s3/commit/e8262c636adaff0f2b5da08f69fd76bf64836b6a) was commited on June 1, 2023 by [RaghavaroraSF](mailto:97958393+RaghavaroraSF@users.noreply.github.com)
    
      - loopback version update
      
      -  GH-125
      
  
  - [Remove support for node v14](https://github.com/sourcefuse/loopback4-s3/issues/129) :- [feat(chore): remove support for node v14,v12,v10 ](https://github.com/sourcefuse/loopback4-s3/commit/0ddbf874bc2966c9f1be3ad0c3afa2319ef9b5fa) was commited on May 11, 2023 by [RaghavaroraSF](mailto:97958393+RaghavaroraSF@users.noreply.github.com)
    
      - Version 14, v12, v10 of Nodejs reached its end of life
      
      -  BREAKING CHANGE:
      
      - End of life of node v14, node v12 and node v10
      
      -  GH-129
      
  
  - [License  and Copyright Headers’ Year Upgradation](https://github.com/sourcefuse/loopback4-s3/issues/127) :- [chore(maintenance): update license and copyright headers ](https://github.com/sourcefuse/loopback4-s3/commit/ae994f62aaa476651fb559cb462fbf945c0487a8) was commited on May 4, 2023 by [RaghavaroraSF](mailto:97958393+RaghavaroraSF@users.noreply.github.com)
    
      - to reflect the year change
      
      -  GH-127
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v6.1.3](https://github.com/sourcefuse/loopback4-s3/compare/v6.1.2..v6.1.3) April 24, 2023
Welcome to the April 24, 2023 release of loopback4-s3. There are many updates in this version that we hope you will like, the key highlights include:

  - [Loopback version update](https://github.com/sourcefuse/loopback4-s3/issues/125) :- [chore(deps): loopback version update ](https://github.com/sourcefuse/loopback4-s3/commit/00659c10b5a96ad04612e96e06157a16a071e927) was commited on April 24, 2023 by [RaghavaroraSF](mailto:97958393+RaghavaroraSF@users.noreply.github.com)
    
      - loopback version update
      
      -  GH-125
      
  
  - [Fix Sonar Quality Gate](https://github.com/sourcefuse/loopback4-s3/issues/110) :- [fix(chore): fixing sonar smells ](https://github.com/sourcefuse/loopback4-s3/commit/9e904b59b9beaf54ecee1d0b0cb9329d00b3abc3) was commited on April 19, 2023 by [arpit1503khanna](mailto:108673359+arpit1503khanna@users.noreply.github.com)
    
      - resolving sonar smells to improve quality gate
      
      -  GH-110
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v6.1.2](https://github.com/sourcefuse/loopback4-s3/compare/v6.1.1..v6.1.2) March 13, 2023
Welcome to the March 13, 2023 release of loopback4-s3. There are many updates in this version that we hope you will like, the key highlights include:

  - [reverting the breaking change by version update](https://github.com/sourcefuse/loopback4-s3/issues/118) :- [chore(deps): reverting the breaking change by version update ](https://github.com/sourcefuse/loopback4-s3/commit/908cc29520bbcb448a90cacdcca6c5dd41dc7009) was commited on March 13, 2023 by [Gautam Agarwal](mailto:108651274+gautam23-sf@users.noreply.github.com)
    
      - reverting the breaking change by version update
      
      -  GH-118
      
  
  - [loopback version update](https://github.com/sourcefuse/loopback4-s3/issues/116) :- [chore(deps): loopback version update ](https://github.com/sourcefuse/loopback4-s3/commit/9947bfa7415cec14760d372bbf10a911374a4686) was commited on March 13, 2023 by [Gautam Agarwal](mailto:108651274+gautam23-sf@users.noreply.github.com)
    
      - loopback version update
      
      -  GH-116
      
  
  - [Stale Bot missing in the repository](https://github.com/sourcefuse/loopback4-s3/issues/114) :- [chore(chore): add github stale bot ](https://github.com/sourcefuse/loopback4-s3/commit/ddbc2a256c3cba4e2fcb68b40cf8677cc6a551af) was commited on February 27, 2023 by [yeshamavani](mailto:83634146+yeshamavani@users.noreply.github.com)
    
      - Added stale.yml file to configure stale options
      
      -  GH-114
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v6.1.1](https://github.com/sourcefuse/loopback4-s3/compare/v6.1.0..v6.1.1) February 20, 2023
Welcome to the February 20, 2023 release of loopback4-s3. There are many updates in this version that we hope you will like, the key highlights include:

  - [Correct the changelog Format](https://github.com/sourcefuse/loopback4-s3/issues/111) :- [fix(chore): correct the changelog format ](https://github.com/sourcefuse/loopback4-s3/commit/13a3e0b919206480379b994315e2a4a4206749b2) was commited on February 20, 2023 by [yeshamavani](mailto:83634146+yeshamavani@users.noreply.github.com)
    
      - now issue description will be visible
      
      -  GH-111
      
  
  - [Package Update - loopback4-s3](https://github.com/sourcefuse/loopback4-s3/issues/107) :- [fix(chore): remove all current vilnenrability of loopback4-notifications ](https://github.com/sourcefuse/loopback4-s3/commit/b62d089a46d33922a7e0be331576f269eda6a656) was commited on February 20, 2023 by [Sunny Tyagi](mailto:107617248+Tyagi-Sunny@users.noreply.github.com)
    
      - remove all current vilnenrability of loopback4-notifications
      
      -  GH-107
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v6.1.0](https://github.com/sourcefuse/loopback4-s3/compare/v6.0.6..v6.1.0) January 11, 2023
Welcome to the January 11, 2023 release of loopback4-s3. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-s3/issues/-100) :- [fix(deps): remove vulnerabilities ](https://github.com/sourcefuse/loopback4-s3/commit/bd44e3efbda7ef7764833898f747362b6857a8b8) was commited on January 11, 2023 by [Surbhi Sharma](mailto:98279679+Surbhi-sharma1@users.noreply.github.com)
    
      - added overrides to remove vulnerabilities
      
      -  GH-100
      
  
  - [](https://github.com/sourcefuse/loopback4-s3/issues/-98) :- [feat(chore): generate detailed and informative changelog ](https://github.com/sourcefuse/loopback4-s3/commit/2f8c6997bf914bb8862f77da40088a39d034975f) was commited on January 10, 2023 by [yeshamavani](mailto:83634146+yeshamavani@users.noreply.github.com)
    
      - Using Customizable npm package to generate changelog
      
      -  GH-98
      
  
  - [](https://github.com/sourcefuse/loopback4-s3/issues/-96) :- [chore(deps): loopback version updates ](https://github.com/sourcefuse/loopback4-s3/commit/16e7a8a3f67875c553317c39ff4ce7f6bc9c9797) was commited on January 10, 2023 by [Surbhi Sharma](mailto:98279679+Surbhi-sharma1@users.noreply.github.com)
    
      - Updated version of the lb4 dependencies to the latest
      
      -  GH-96
      
  
Clink on the above links to understand the changes in detail.
  ___

## [6.0.6](https://github.com/sourcefuse/loopback4-s3/compare/v6.0.5...v6.0.6) (2022-12-05)

## [6.0.5](https://github.com/sourcefuse/loopback4-s3/compare/v6.0.4...v6.0.5) (2022-12-05)

## [6.0.4](https://github.com/sourcefuse/loopback4-s3/compare/v6.0.3...v6.0.4) (2022-11-02)

## [6.0.3](https://github.com/sourcefuse/loopback4-s3/compare/v6.0.2...v6.0.3) (2022-09-09)

## [6.0.2](https://github.com/sourcefuse/loopback4-s3/compare/v6.0.1...v6.0.2) (2022-07-11)

## [6.0.1](https://github.com/sourcefuse/loopback4-s3/compare/v6.0.0...v6.0.1) (2022-06-17)

# [6.0.0](https://github.com/sourcefuse/loopback4-s3/compare/v5.1.2...v6.0.0) (2022-06-02)


### Bug Fixes

* **provider:** support all commands for getSignedUrl ([#61](https://github.com/sourcefuse/loopback4-s3/issues/61)) ([47f50ce](https://github.com/sourcefuse/loopback4-s3/commit/47f50ce14c54f02c9b48ac17bd4af3a5330fd268)), closes [#60](https://github.com/sourcefuse/loopback4-s3/issues/60)


### BREAKING CHANGES

* **provider:** Changed type of getSignedUrl method

## [5.1.2](https://github.com/sourcefuse/loopback4-s3/compare/v5.1.1...v5.1.2) (2022-05-26)


### Bug Fixes

* **ci-cd:** changes related to semantic ([#59](https://github.com/sourcefuse/loopback4-s3/issues/59)) ([7059d4d](https://github.com/sourcefuse/loopback4-s3/commit/7059d4d8844fbc68b907fd5e4eff6629bb3a2b0d)), closes [#58](https://github.com/sourcefuse/loopback4-s3/issues/58)
* **ci-cd:** remove dist as a part of semantic ([#57](https://github.com/sourcefuse/loopback4-s3/issues/57)) ([d93d81b](https://github.com/sourcefuse/loopback4-s3/commit/d93d81b58161892a5ba17fec3917a364c1e314bc)), closes [#56](https://github.com/sourcefuse/loopback4-s3/issues/56)

## [5.1.1](https://github.com/sourcefuse/loopback4-s3/compare/v5.1.0...v5.1.1) (2022-04-25)


### Bug Fixes

* **ci-cd:** slack bot for semantic release ([#49](https://github.com/sourcefuse/loopback4-s3/issues/49)) ([37cdf97](https://github.com/sourcefuse/loopback4-s3/commit/37cdf9757770db3ef34f6bfd4a8487572577ae6e)), closes [#00](https://github.com/sourcefuse/loopback4-s3/issues/00)

# [5.1.0](https://github.com/sourcefuse/loopback4-s3/compare/v5.0.4...v5.1.0) (2022-04-19)


### Features

* **ci-cd:** semantic release ([#46](https://github.com/sourcefuse/loopback4-s3/issues/46)) ([a03a524](https://github.com/sourcefuse/loopback4-s3/commit/a03a524271ecfea4b8d76f858f6b177433fdcd29)), closes [#27](https://github.com/sourcefuse/loopback4-s3/issues/27)

## [2.2.5](https://github.com/sourcefuse/loopback4-s3/compare/v2.2.4...v2.2.5) (2021-07-24)


### Bug Fixes

* **ci-cd:** missing config added ([bad9c83](https://github.com/sourcefuse/loopback4-s3/commit/bad9c8364ba9c7bfdcfa1ca0cadb617bebb65c99)), closes [#0](https://github.com/sourcefuse/loopback4-s3/issues/0)