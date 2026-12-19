<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/m/m0mffgbkq.css';
import '../../css/r/ray5-95br.css';
import '../../css/x/xerjob8ee.css';
import '../../css/h/h7ee_lxar.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="m0mffgbkq"/><path class="ray5-95br"/><path class="xerjob8ee"/><path class="h7ee_lxar"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:profile-2user-bulk" {...props}></Icon>
