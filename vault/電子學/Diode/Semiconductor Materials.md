# Semiconductor Materials
## Prior Knowledge

- 原子中有電子、質子、中子
![[Pasted image 20261126165701.png|293]]

- 共價鍵
	Chemical bonds formed when neighboring atoms share valence electrons
	![[Pasted image 20261126165858.png|384]]

---
## 能帶

![[Pasted image 20261126170026.png|228]]
- **Valence Band Energy ($E_v$):** Maximum energy level of the valence band.
- **Conduction Band Energy ($E_c$):** Minimum energy level of the conduction band.
- **Forbidden Bandgap ($E_g$):** The forbidden energy region between $E_v$and $E_c$, where no allowed electron states exist.
$$E_g=E_c-E_v$$
![[Pasted image 20261126170129.png|252]]
- 當電子獲得足夠多的能量時，會從價電帶跳到傳導帶

| 材料                   | Energy Gap \($E_g$) | 室溫下自由電子 | 溫度增加時             | 導電能力 |
| ------------------------ | ------------------- | ------- | ----------------- | ---- |
| **Insulators **          | 3～6 eV              | 幾乎沒有    | 電子不易躍遷至導帶         | 非常差  |
| **Semiconductors **      | 約 1 eV              | 少量      | 共價鍵斷裂，產生更多自由電子與電洞 | 中等   |
| **Conductors / Metals ** | 約 0 eV              | 大量      | 原本就有大量自由電子        | 良好   |

---
## Intrinsic Semiconductors
![[Pasted image 20261126170820.png|332]]
![[Pasted image 20261126171051.png|338]]
- 4族 : 元素半導體
- 3-5族 : 化合物半導體
> [!info] 公式
$$n_i=BT^{\frac{3}{2}}e^{\frac{-E_g}{2kT}}$$
> - $n_i$：Intrinsic carrier concentration（本質載子濃度），代表自由電子與電洞的濃度。
> - $B$：與特定半導體材料相關的係數。
> - $E_g$：Bandgap energy（能隙能量），單位為 eV。
> - $T$：Temperature（溫度），單位為 K。
> - $k$：Boltzmann's constant（波茲曼常數），$8.6 \times 10^{-5}\ \text{eV/K}$。

--- 
## Extrinsic Semiconductors
![[Pasted image 20261126171601.png|210]]

- $n_0$：熱平衡自由電子濃度（thermal equilibrium concentration of free electron） 
- $p_0$：熱平衡電洞濃度（thermal equilibrium concentration of hole） 
- $n_i$：本質載子濃度（intrinsic carrier concentration）

1. 施體雜質（Donor Impurity） 
	 - **摻雜元素**：第 V 族元素（Group V） 
	 - **常見元素**：磷（Phosphorus, $\text{P}$）、砷（Arsenic, $\text{As}$）、銻（Antimony, $\text{Sb}$） 
	 - **半導體類型**：n 型半導體（n-type semiconductor） 
	 - **載子濃度近似與關係**（設施體濃度為 $N_d$）： $$n_0 \cong N_d$$ $$p_0 = \frac{n_i^2}{N_d}$$
 2. 受體雜質（Acceptor Impurity） 
	 - **摻雜元素**：第 III 族元素（Group III） 
	 - **常見元素**：硼（Boron, $\text{B}$）、鎵（Gallium, $\text{Ga}$）、銦（Indium, $\text{In}$） 
	 - **半導體類型**：p 型半導體（p-type semiconductor） 
	 - **載子濃度近似與關係**（設受體濃度為 $N_a$）： $$p_0 \cong N_a$$ $$n_0 = \frac{n_i^2}{N_a}$$