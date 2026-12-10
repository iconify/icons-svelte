<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/az8magbhm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="az8magbhm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:replace-bold" {...props}></Icon>
