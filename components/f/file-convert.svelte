<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/r/r-rt0smax.css';
import '../../css/d/d17wn-b0i.css';
import '../../css/n/neted8b1a.css';
import '../../css/l/lcq6zybhq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="r-rt0smax"/><path class="d17wn-b0i"/><path class="neted8b1a"/><path class="lcq6zybhq"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:file-convert" {...props}></Icon>
