<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e028j4bym.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="e028j4bym"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:bluecat-networks-dark" {...props}></Icon>
