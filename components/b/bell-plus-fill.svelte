<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/v888-cbtx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="v888-cbtx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:bell-plus-fill" {...props}></Icon>
