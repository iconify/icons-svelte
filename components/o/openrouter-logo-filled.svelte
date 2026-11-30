<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yoi02q38r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yoi02q38r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:openrouter-logo-filled" {...props}></Icon>
