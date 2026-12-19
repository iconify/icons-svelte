<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fn9900pcf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fn9900pcf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:layout-2-blocks-vert-left" {...props}></Icon>
