<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uxnhhsbry.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="uxnhhsbry"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:send-2-filled" {...props}></Icon>
