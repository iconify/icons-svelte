<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/m4_rs5bmq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="m4_rs5bmq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:sitewatcher-light" {...props}></Icon>
