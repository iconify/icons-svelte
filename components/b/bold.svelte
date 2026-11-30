<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/w8064db0h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="w8064db0h"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:bold" {...props}></Icon>
