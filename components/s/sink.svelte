<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/x/x_85i2r7a.css';
import '../../css/u/us3rbk39v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="x_85i2r7a"/><line x1="3" x2="21" y1="10.5" y2="10.5"/><path class="us3rbk39v"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:sink" {...props}></Icon>
