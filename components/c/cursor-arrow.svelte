<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e8yv5n4cm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="e8yv5n4cm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:cursor-arrow" {...props}></Icon>
