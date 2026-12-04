<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/d7l3vub1z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="d7l3vub1z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:hostinger-dark" {...props}></Icon>
