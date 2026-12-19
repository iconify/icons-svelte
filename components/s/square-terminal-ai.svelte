<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cilxwbbqr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cilxwbbqr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-terminal-ai" {...props}></Icon>
