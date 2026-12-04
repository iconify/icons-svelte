<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/adovspbal.css';
import '../../css/b/bc379ebwa.css';
import '../../css/x/xgbft6b0a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":1000.04,"height":209.153};
const content = `<g class="adovspbal"><path class="bc379ebwa"/><path class="xgbft6b0a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:canon" {...props}></Icon>
