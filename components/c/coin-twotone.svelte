<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/m/mka2hxb3d.css';
import '../../css/p/pu565ttxl.css';
import '../../css/b/b9_8h6boy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="mka2hxb3d"/><path class="pu565ttxl"/><path class="b9_8h6boy"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:coin-twotone" {...props}></Icon>
