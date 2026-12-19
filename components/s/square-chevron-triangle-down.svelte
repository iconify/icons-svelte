<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wmunmabxd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wmunmabxd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-chevron-triangle-down" {...props}></Icon>
