<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/ndwl2gjjc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="ndwl2gjjc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:silentsuite-light" {...props}></Icon>
