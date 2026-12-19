<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dyrc7zb3i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dyrc7zb3i"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-chevron-line-down" {...props}></Icon>
