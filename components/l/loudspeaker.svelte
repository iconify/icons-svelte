<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/e/eim9_71-m.css';
import '../../css/z/zzhc11baa.css';
import '../../css/e/eddrzt85p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="eim9_71-m"/><path class="zzhc11baa"/><line x1="4.75" x2="4.75" y1="13.5" y2="21"/><path class="eddrzt85p"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:loudspeaker" {...props}></Icon>
