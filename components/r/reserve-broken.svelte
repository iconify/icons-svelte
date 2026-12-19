<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/i/ig0qezqdg.css';
import '../../css/k/ka4h71ble.css';
import '../../css/e/eswtx4b2q.css';
import '../../css/b/bq4yjzble.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ig0qezqdg"/><path class="ka4h71ble"/><path class="eswtx4b2q"/><path class="bq4yjzble"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:reserve-broken" {...props}></Icon>
