<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lraa-9bvs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lraa-9bvs"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:rotate-vert-ccw" {...props}></Icon>
