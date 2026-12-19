<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/b/bxj15ctol.css';
import '../../css/o/o52lmfbzi.css';
import '../../css/j/jjep318ie.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path pathLength="100" class="bxj15ctol"/><path class="o52lmfbzi"/><path class="jjep318ie"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:terminal-broken" {...props}></Icon>
