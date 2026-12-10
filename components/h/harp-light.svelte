<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/z-7a8w65v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="z-7a8w65v"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:harp-light" {...props}></Icon>
