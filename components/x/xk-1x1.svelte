<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/r4-uf1bww.css';
import '../../css/o/oqdse2byc.css';
import '../../css/d/dn4j981nl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="r4-uf1bww"/><path class="oqdse2byc"/><path class="dn4j981nl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:xk-1x1" {...props}></Icon>
