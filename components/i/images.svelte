<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xny23ikxf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xny23ikxf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:images" {...props}></Icon>
