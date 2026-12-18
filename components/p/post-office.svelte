<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/f/fltni6byo.css';
import '../../css/x/xp-vsvbpo.css';
import '../../css/v/v4nbibcbg.css';
import '../../css/a/ad4wjizbu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="fltni6byo"/><path class="xp-vsvbpo"/><line x1="2.75" x2="21.25" y1="21" y2="21"/><rect class="v4nbibcbg"/><path class="ad4wjizbu"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:post-office" {...props}></Icon>
