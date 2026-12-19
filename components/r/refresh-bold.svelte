<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/v/vbs30mbob.css';
import '../../css/g/g0vhqbc9v.css';
import '../../css/w/wzxz80t2b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="vbs30mbob"/><path class="g0vhqbc9v"/><path class="wzxz80t2b"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:refresh-bold" {...props}></Icon>
