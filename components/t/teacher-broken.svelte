<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/n/nch39xb4o.css';
import '../../css/r/re4npcveg.css';
import '../../css/u/u-c5izb7p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="nch39xb4o"/><path class="re4npcveg"/><path class="u-c5izb7p"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:teacher-broken" {...props}></Icon>
