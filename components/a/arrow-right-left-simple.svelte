<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gvln24bcp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gvln24bcp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:arrow-right-left-simple" {...props}></Icon>
