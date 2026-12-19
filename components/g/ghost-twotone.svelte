<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/z/zgib97-et.css';
import '../../css/a/ad2acjs6h.css';
import '../../css/j/ji6rs68gc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="zgib97-et"/><path class="ad2acjs6h"/><path class="ji6rs68gc"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:ghost-twotone" {...props}></Icon>
