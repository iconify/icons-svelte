<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j7fmnlb4r.css';
import '../../css/z/z8tghtbeo.css';
import '../../css/g/gbe94dbeu.css';
import '../../css/j/j5olosbog.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="z8tghtbeo"/><path class="gbe94dbeu"/><path class="j5olosbog"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:kyber-network-knc" {...props}></Icon>
