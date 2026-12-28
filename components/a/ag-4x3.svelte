<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y5vgbcb_s.css';
import '../../css/t/t_6l1d5fy.css';
import '../../css/w/wg7jo2ikn.css';
import '../../css/l/lol2ewbdv.css';
import '../../css/n/n20d3jbif.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":640,"height":480};
const content = `<path class="y5vgbcb_s"/><path class="t_6l1d5fy"/><path class="wg7jo2ikn"/><path class="lol2ewbdv"/><path class="n20d3jbif"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:ag-4x3" {...props}></Icon>
