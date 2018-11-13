#### So, to solve the section 1 of "Issues and Bugs" we will need a little bit of code.

##### 1 - In the three.jsx file, add this functions:


```
enablePointer = () => {
    this.renderer.domElement.style.pointerEvents = true;
    this.controls.enabled = true;
  };

  disablePointer = () => {
    this.renderer.domElement.style.pointerEvents = false;
    this.controls.enabled = false;
  };
``` 

Those functions disable any control from the OrbitControls and any event from pointers inside the canvas.

Now add them to the div that you return from the component:

```
      <div
        id="threeDiv"
        className="ThreeRender"
        ref={mount => {
          this.mount = mount;
        }}
        onMouseEnter={this.enablePointer}
        onMouseLeave={this.disablePointer}
       />
```
Use the "componentWillMount" function to get the dom element(The div that you modified) that will render our canvas:


``` 
 componentWillMount() {
    this.setState = { domE: this.mount };
  }

``` 

And the last thing, pass that element to the OrbitControls:


```
const controls = new THREE.OrbitControls(camera, this.state.domE);

```

## Done!

#### All your `< inputs />` should be working properly now!