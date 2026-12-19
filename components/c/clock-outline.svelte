<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/g/g3i0nxcqn.css';
import '../../css/t/trg1_3bvt.css';
import '../../css/w/wrdu40azl.css';
import '../../css/p/pow82sbxc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="g3i0nxcqn"/><path class="trg1_3bvt"/><path class="wrdu40azl"/><path class="pow82sbxc"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:clock-outline" {...props}></Icon>
