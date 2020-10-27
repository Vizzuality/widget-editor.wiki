Deploying the widget editor is easy, just follow the steps below. 

1. First step is to create a release note in our drive. This is shared with clients and developers working on the editor. You append your release note [here](https://docs.google.com/document/d/1vvT1qRbe18tvfZzqG_9YnB-fCz7McIWwMjSygQz1wdE/edit) with the proper version number.

2. Check [here](https://github.com/Vizzuality/widget-editor/labels/notify-release) if there is any closed pr with the tag `notify-release` these contain breaking changes or notes important to include in the release notes. These are important so we have a good communication with developers integrating the new release in their applications. 

3. Checkout `main` and pull in `develop`. **note** anything that is in develop is considered production-ready. 

4. run `yarn deploy`. this will ask you what version you want. mayor, minor, patch. If you don't have access to our npm package ask in the widget editor dev channel and we will give the rights to you. 

5. After a deployment you can update the playground by running `yarn deploy:playground`. 

6. Notify in the main widget editor channel that a new release is deployed and specify version number.
