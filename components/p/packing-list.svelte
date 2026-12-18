<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/z/zhjydmbjk.css';
import '../../css/t/tzkr5tmgz.css';
import '../../css/g/gtx1rbc4g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="zhjydmbjk"/><path class="tzkr5tmgz"/><line x1="13" x2="17.5" y1="11.75" y2="11.75"/><path class="gtx1rbc4g"/><line x1="13" x2="17.5" y1="16.5" y2="16.5"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:packing-list" {...props}></Icon>
