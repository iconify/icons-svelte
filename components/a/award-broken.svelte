<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/e/e9m0ztpsc.css';
import '../../css/g/gq1jjnbrf.css';
import '../../css/e/e-55ylbla.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="e9m0ztpsc"/><path class="gq1jjnbrf"/><path class="e-55ylbla"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:award-broken" {...props}></Icon>
