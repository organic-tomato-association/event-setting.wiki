# Snippets

処理書くときのテンプレ的なやつ

- [PushPageする時](https://gist.github.com/WakuwakuP/b24e6e9090caccc9002999bfd4955fff)

## history

```js
  componentDidMount() {
    const { event, newEvents } = this.props;
    window.history.pushState(null, newEvents[event].name, `/event/${event}`);
  }

  componentWillUnmount() {
    window.history.pushState(null, '', '/');
  }
```