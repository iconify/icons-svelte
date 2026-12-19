<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuahrnb9x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cuahrnb9x"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:message-square-3-dots" {...props}></Icon>
