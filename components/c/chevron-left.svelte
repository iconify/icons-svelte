<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e1cx24cew.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="e1cx24cew"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:chevron-left" {...props}></Icon>
