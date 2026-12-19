<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/i/iaras6but.css';
import '../../css/u/u88txmbwk.css';
import '../../css/i/il4crybxl.css';
import '../../css/j/j4ct5m05n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="iaras6but"/><path class="u88txmbwk"/><path class="il4crybxl"/><path class="j4ct5m05n"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:search-status-twotone" {...props}></Icon>
