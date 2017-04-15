React Test frameworks
=======================

<style>
	disclaimer {color:#888;font-size:0.8em}
	todo {color:#FF7755; background-color:rgba(255, 255, 186, 0.72);}
</style>

<disclaimer>

This page is in [Mark Down (MD)](https://daringfireball.net/projects/markdown/syntax) format. You can choose a chrome plugin like [Markdown Viewer](https://chrome.google.com/webstore/detail/markdown-viewer/ckkdlimhmcjmikdlpkmbgfkaikojcbjk) to view this page with formating.<br />
All content in this page is the Intellectual property of [NeuroSystems Technologies Pvt. Ltd.](http://www.neurosys.biz) Copyright 2017. You may refer to this page or keep it as long it bears this copyright.

</disclaimer>

Mocha
-------
* Performance
* Community Support
* Modular (extandabilty) 
	* Chai assertion framework works with Mocha
	* FetchMock (Mock for services)
* React Test framework
* Shallow rendering

* Karma  : Test runner (runs with Gulp) -- Useful only for Web. [See Advantages](http://stackoverflow.com/questions/23425648/what-is-the-advantage-of-running-tests-with-karma-over-mocha-standalone)

Research
---------
* Shallow rendering
* Default Test capabilities of React
* <todo>Ankush to add Sample Test using Mocha, Chai, FetchMock, use shalow rendering, Karma. Check into /skippo/wiki/reactjs/samples and then update this doc samples section and provide link to sample package</todo>
* http://phantomjs.org/

Sample(s)
---------
<todo>Ankush to add</todo>

Dropped
--------
* Sinon - Too heavy

* Enzyme - Shalow render React components.
Analysis : Works well with react to extent React Test Utils; however no major benifit. Reduces boiler plate code @ max.
Conclusion: Can adopt later once we have more experience on React Test and find need.
https://medium.com/airbnb-engineering/enzyme-javascript-testing-utilities-for-react-a417e5e5090f


Redux & Performance
=====================
http://redux.js.org/docs/faq/Performance.html