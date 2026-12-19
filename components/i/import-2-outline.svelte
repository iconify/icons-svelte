<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/g/gmgdzmbib.css';
import '../../css/i/iauymmb4t.css';
import '../../css/x/xvs_zztsk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="gmgdzmbib"/><path class="iauymmb4t"/><path class="xvs_zztsk"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:import-2-outline" {...props}></Icon>
