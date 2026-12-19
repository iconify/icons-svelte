<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/i/irw5ehsqm.css';
import '../../css/e/ecc2ugbos.css';
import '../../css/m/mzqjwfbpc.css';
import '../../css/g/g56bh1bhs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="irw5ehsqm"/><path class="ecc2ugbos"/><path class="mzqjwfbpc"/><path class="g56bh1bhs"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:notification-status-outline" {...props}></Icon>
