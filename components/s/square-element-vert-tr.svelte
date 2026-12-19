<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/plu8-gb4l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="plu8-gb4l"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-element-vert-tr" {...props}></Icon>
