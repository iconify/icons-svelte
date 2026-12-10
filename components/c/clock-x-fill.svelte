<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/c74q2xbba.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="c74q2xbba"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:clock-x-fill" {...props}></Icon>
