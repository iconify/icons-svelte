<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/h9r6qybdi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="h9r6qybdi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:passwork-bridge-dark" {...props}></Icon>
