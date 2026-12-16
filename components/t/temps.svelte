<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/a50e49-8s.css';
import '../../css/y/ym4959b0e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="a50e49-8s"/><path class="ym4959b0e"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:temps" {...props}></Icon>
