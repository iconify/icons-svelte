<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/o/o3oi7abqi.css';
import '../../css/c/cwv67n-ve.css';
import '../../css/q/qqk_ynb0i.css';
import '../../css/l/lgu-s5bfi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="o3oi7abqi"/><path class="cwv67n-ve"/><path class="qqk_ynb0i"/><path class="lgu-s5bfi"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:monitor-broken" {...props}></Icon>
