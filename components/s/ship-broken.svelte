<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/j/jyg7mab8v.css';
import '../../css/r/rkfae2wlq.css';
import '../../css/p/pp0iqkblu.css';
import '../../css/o/ou8_i9boj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="jyg7mab8v"/><path class="rkfae2wlq"/><path class="pp0iqkblu"/><path class="ou8_i9boj"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:ship-broken" {...props}></Icon>
