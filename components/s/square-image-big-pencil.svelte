<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/ogh7umk5n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ogh7umk5n"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-image-big-pencil" {...props}></Icon>
