<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/l3p_x4b3s.css';
import '../../css/v/vl_ixubzq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="l3p_x4b3s"/><path class="vl_ixubzq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:freellmapi-light" {...props}></Icon>
