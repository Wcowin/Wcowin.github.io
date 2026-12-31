---
title: Groth16 动手入门：用 Go 生成并验证第一份证明
date: 2026-12-08
status: new
tags:
  - 密码学
  - 零知识证明
---

# Groth16 动手入门：用 Go 生成并验证第一份证明

把乘积 35 公开，把选中的两个数留在证明者手中。验证者拿到一份证明后，能检查证明者是否知道满足指定乘法关系的两个域元素。我们用 Go 跑完编译、设置、出证和验证，再分别改动私有输入和公开输入，看程序在哪一步拒绝。

## 摘要

本文用 gnark 的 Groth16 后端证明一条最简单的乘法关系，说明电路、公开输入、私有见证和证明之间的关系。示例使用固定版本的库，并包含两个失败用例。

**关键词**　Groth16、gnark、R1CS、公开输入、私有见证

## 一、把要验证的话写成约束

令 $a,b$ 为私有域元素，$c$ 为公开域元素。电路只约束一件事。

$$
a\cdot b=c \quad\text{于所选有限域中}.
$$

R1CS 的每条约束形式是「一个线性表达式乘另一个线性表达式，等于第三个线性表达式」。这里三个表达式就是 $a$、$b$ 和 $c$。库从代码中的 `Mul` 和 `AssertIsEqual` 生成约束。电路定义关系，输入赋值则给出这次出证的具体数据。

给定 $c=35$，$(5,7)$ 是一组有效见证。$(1,35)$ 也满足同一约束，有限域中也没有默认的整数大小关系。因此，验过这份证明只能得出证明者知道某组满足约束的值。若要表达「两个数是大于 1 的整数因子」，还需要额外规定可表示的整数范围，约束乘积在该范围语义下成立，并处理模回绕。这个乘法例子适合看流程，公开值本身就允许构造简单见证。

## 二、编译、生成密钥、出证和验证

| 步骤 | 使用的数据 | 得到的结果 |
| --- | --- | --- |
| 编译 | 电路定义、有限域、R1CS 构建器 | 约束系统 |
| 设置 | 约束系统 | 证明密钥 `pk` 和验证密钥 `vk` |
| 出证 | 约束系统、`pk`、完整赋值 | Groth16 证明 |
| 验证 | 证明、`vk`、验证者要检查的公开值 | 成功或错误 |

Groth16 原论文给出的证明由三个群元素组成，验证用到双线性配对。证明系统的零知识性质保护私有见证中超出公开陈述所蕴含的信息。验证者应使用对应预期电路的可信验证密钥，并独立确定自己要检查的公开输入。下面用本机生成的设置参数学习流程。实际部署需要为电路采用可信的参数生成流程，使设置过程中的秘密随机量在设置结束后无法被恢复。

## 三、运行示例

准备 Go 1.24 或更高版本。在空目录里将下方代码保存为 `main.go`，然后运行。

```bash
go mod init groth16-demo
go get github.com/consensys/gnark@v0.14.0
go mod tidy
go run .
```

```go
package main

import (
	"fmt"

	"github.com/consensys/gnark-crypto/ecc"
	"github.com/consensys/gnark/backend/groth16"
	"github.com/consensys/gnark/frontend"
	"github.com/consensys/gnark/frontend/cs/r1cs"
)

type ProductCircuit struct {
	A frontend.Variable
	B frontend.Variable
	C frontend.Variable `gnark:",public"`
}

func (c *ProductCircuit) Define(api frontend.API) error {
	api.AssertIsEqual(api.Mul(c.A, c.B), c.C)
	return nil
}

func main() {
	field := ecc.BN254.ScalarField()
	cs, err := frontend.Compile(field, r1cs.NewBuilder, &ProductCircuit{})
	must(err)

	pk, vk, err := groth16.Setup(cs)
	must(err)

	full, err := frontend.NewWitness(&ProductCircuit{A: 5, B: 7, C: 35}, field)
	must(err)
	proof, err := groth16.Prove(cs, pk, full)
	must(err)

	// 验证者只为自己预期的公开值构造输入。
	public35, err := frontend.NewWitness(
		&ProductCircuit{C: 35}, field, frontend.PublicOnly(),
	)
	must(err)
	must(groth16.Verify(proof, vk, public35))
	fmt.Println("通过：证明对应的公开乘积为 35")

	// 用原证明验证另一个公开值。
	public36, err := frontend.NewWitness(
		&ProductCircuit{C: 36}, field, frontend.PublicOnly(),
	)
	must(err)
	if err := groth16.Verify(proof, vk, public36); err == nil {
		panic("错误：公开乘积改为 36 后仍验证通过")
	}
	fmt.Println("拒绝：同一证明不能用于公开乘积 36")

	// 提供一组不满足原约束的私有输入。
	invalid, err := frontend.NewWitness(&ProductCircuit{A: 5, B: 8, C: 35}, field)
	must(err)
	if _, err := groth16.Prove(cs, pk, invalid); err == nil {
		panic("错误：不满足约束的见证仍出证成功")
	}
	fmt.Println("拒绝：5 × 8 = 35 的赋值无法出证")
}

func must(err error) {
	if err != nil {
		panic(err)
	}
}
```

除了 gnark 的日志，程序会输出以下三行。

```text
通过：证明对应的公开乘积为 35
拒绝：同一证明不能用于公开乘积 36
拒绝：5 × 8 = 35 的赋值无法出证
```

第二行对应验证器检查的陈述发生了变化。第三行发生在更早的出证阶段，gnark 检测到提供的赋值违反了乘法约束。两处分别检验公开输入的绑定和出证时的约束检查。

## 延伸阅读

- [Jens Groth，On the Size of Pairing-Based Non-interactive Arguments](https://eprint.iacr.org/2016/260)
- [gnark 官方文档：创建和验证证明](https://docs.gnark.consensys.com/how-to/prove)
- [zk-SNARK 原理详解](zkSNARK.md)

**版权声明：**

Wcowin原创 未经允许不得擅自转载 否则一律追究责任
