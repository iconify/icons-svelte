<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/p/pfvhjjntp.css';
import '../../css/d/d2l9grwsm.css';
import '../../css/m/madytibec.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="pfvhjjntp"/><path class="d2l9grwsm"/><path class="madytibec"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:camera-broken" {...props}></Icon>
