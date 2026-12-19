<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tbalvsb7q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tbalvsb7q"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-download" {...props}></Icon>
