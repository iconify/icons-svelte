<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/ykx43sb4v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="ykx43sb4v"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:signboard-outline-with-centered-text" {...props}></Icon>
