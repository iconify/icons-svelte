<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jx0p4fbya.css';
import '../../css/s/sul8xtbfm.css';
import '../../css/p/p1y900bpy.css';
import '../../css/w/wsx-phbvg.css';
import '../../css/z/zrc_zih3j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="sul8xtbfm"/><path class="p1y900bpy"/><path class="wsx-phbvg"/><path class="zrc_zih3j"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:code-square" {...props}></Icon>
