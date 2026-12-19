<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/d87ma3bew.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="d87ma3bew"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:3-circles-connect-3" {...props}></Icon>
