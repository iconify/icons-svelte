<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e4lrfmbsh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="e4lrfmbsh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:cursor" {...props}></Icon>
