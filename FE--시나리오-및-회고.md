# 회고
## 1주차 회고
[ButtonList.tsx - 코드링크](https://github.com/ghojeong/issue-tracker/blob/frontend/frontend/issue-cracker/src/components/common/ButtonList.tsx)


```jsx=
const ButtonList: FC<Prop> = ({ type, name, color = 'white' }: Prop) => {
  const classes = useButtonStyles();

  return {
    large: <ButtonLarge {...{ classes, name, color }} />,
    medium: <ButtonMedium {...{ classes, name, color }} />,
    smallFill: <ButtonSmallFill {...{ classes, name, color }} />,
    smallBorder: <ButtonSmallBorder {...{ classes, name, color }} />,
    mediumText: <ButtonMediumText {...{ classes, name, color }} />,
    smallText: <ButtonSmallText {...{ classes, name, color }} />,
  }[type] as JSX.Element;
};
```







