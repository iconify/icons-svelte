<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j-mz79bsi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="j-mz79bsi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:mood-tongue-wink-2-filled" {...props}></Icon>
