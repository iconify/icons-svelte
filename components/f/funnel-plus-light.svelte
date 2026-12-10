<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/djs94zbtz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="djs94zbtz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:funnel-plus-light" {...props}></Icon>
