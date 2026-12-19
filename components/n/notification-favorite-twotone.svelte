<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/p/plb531jgb.css';
import '../../css/d/dd4jqlbvr.css';
import '../../css/g/giynaibux.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="plb531jgb"/><path class="dd4jqlbvr"/><path class="giynaibux"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:notification-favorite-twotone" {...props}></Icon>
