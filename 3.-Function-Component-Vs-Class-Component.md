# 1: Khai báo
**1.1 Class**
```
class ColorBox extends PureComponent {
 constructor(props) {
 super(props);

     this.state = {
         shape: 'square',
         color: 'deeppink',
     };
 }
 handleBoxClick() {
     this.setState({ color: 'green' });
 };
 render() {
     const {color} = this.state;
     return (
         <div
             className="color-box"
             style={{ backgroundColor: color }}
             onClick={this.handleBoxClick}
         ></div>
     )
 }
}
```

**1.2 Function**
```
function ColorBox() {
     const [share, setShape] = useState('square');
     const [color, setColor] = useState('deeppink');
     function handleBoxClick() {
         setColor('green');
     }

     return (
         <div
         className="color-box"
         style={{ backgroundColor: color }}
         onClick={handleBoxClick}
         ></div>
     );
}
```