<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cyjbub-_v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="cyjbub-_v"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:algosec-light" {...props}></Icon>
