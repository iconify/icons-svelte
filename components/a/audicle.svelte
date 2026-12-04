<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/w378eg0xs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="w378eg0xs"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:audicle" {...props}></Icon>
