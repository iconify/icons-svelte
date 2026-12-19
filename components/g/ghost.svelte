<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/z/zgib97-et.css';
import '../../css/v/vu_1a4bdy.css';
import '../../css/o/opumabb1g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="zgib97-et"/><path class="vu_1a4bdy"/><path class="opumabb1g"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:ghost" {...props}></Icon>
