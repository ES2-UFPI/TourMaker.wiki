import { StatusBar } from 'expo-status-bar';
import React, { Component } from 'react';
import { StyleSheet, Text, View, TextInput, Button} from 'react-native';

// import AddNoticia from './components/addnoticia.js';

class AddNoticia extends Component{
  state = {
    textInput: ''
  }

  confirmAdd(){
    this.props.addNoticia(this.state.textInput)
    this.setState({textInput: ''})
  }

  render(){
    return(
      <View style={styles.containerAddNoticia}>
        <Text>Component addNoticia</Text>
        <TextInput value={this.state.textInput} style={{borderWidth: 1, width: 100}} onChangeText={(value)=>{
            this.setState({textInput: value})
        }}/>
        <Button title="Confirm" onPress={()=>this.confirmAdd()}/>
      </View>
    )
  }
}

class App extends Component{
  state = {
    noticias: [
      {title: 'Noticia1'},
      {title: 'Noticia2'}
    ]
  }

  addNoticia=(title)=>{
    var noticias = this.state.noticias
    noticias.push({title: title})
    this.setState({noticias: noticias})
  }

  removeNoticia=(id)=>{
    var noticias = this.state.noticias
    noticias = noticias.filter(
      (obj, index)=>{
        return id != index
      }
    )
    this.setState({noticias: noticias})
  }

  render(){
    return(
      <View style={styles.container}>
        <AddNoticia addNoticia={this.addNoticia}/>
        {
          this.state.noticias.map((obj, index)=>{
            return(
              <View key={index} style={{flexDirection: 'row', borderWidth: 1, margin: 5, padding: 5}}>
                <Text>{obj.title}</Text>
                <Text onPress={()=>this.removeNoticia(index)}> X </Text>
              </View>
            )
          })
        }
        <StatusBar style="auto" />
      </View>
    )
  }
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#fff',
    alignItems: 'center',
    justifyContent: 'center',
  },
  containerAddNoticia: {
    alignItems: 'center',
    justifyContent: 'center',
  },
});

export default App;