<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/an5q4ccod.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="an5q4ccod"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chart-area" {...props}></Icon>
