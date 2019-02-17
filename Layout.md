##### 現状
- AppLayout
  - MenuBar
  - props.children (DevicesWaterings)
   - DevicesSetting (props.component = DevicesWateringTab)
     - Grid Left Menu (デバイス一覧)
     - Grid Right props.component (DevicesWateringTab)
      - DeviceSettingTab (props.tabs)
        - tabHeader
        - tabContent
- AppLayout
  - MenuBar (一番左のコンポーネント)
  - this.props.children

- DeviceLayout
  - DeviceList (一番左のコンポーネント)
  - this.props.children

- DeviceInformationLayout
  - 上部タブ
  - 下部タブ内容

##### 次期
- AppLayout
  - Menubar
  - props.children (ContentLayout)
   -