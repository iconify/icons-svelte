<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/p5_vr9mjq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="p5_vr9mjq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:rotate-x-ccw" {...props}></Icon>
