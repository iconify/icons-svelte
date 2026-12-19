<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/s/seb3vwbru.css';
import '../../css/q/qwerqrvch.css';
import '../../css/l/lj8e57b1e.css';
import '../../css/m/m9c7tmsup.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="seb3vwbru"/><path class="qwerqrvch"/><path class="lj8e57b1e"/><path class="m9c7tmsup"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:money-send-bold" {...props}></Icon>
