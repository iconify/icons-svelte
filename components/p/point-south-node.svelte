<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cm94p2_4l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cm94p2_4l"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="esoteric:point-south-node" {...props}></Icon>
