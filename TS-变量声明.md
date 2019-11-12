// 定义数组1

const arr:number[]=[1];

// 定义数组2

const arr:Array<number>=[1];

// 定义元组类型: 为数组中每项指定类型

const arr:[string,number]=[123,'adf']

// 定义枚举

enum Color {blue,'red'} // 没有赋值，则值为下标

enum Erro {'null'=-2, 'undefined'=-1}
const e:Erro = Erro.null