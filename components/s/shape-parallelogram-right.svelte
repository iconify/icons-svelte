<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pi1vf91bm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pi1vf91bm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:shape-parallelogram-right" {...props}></Icon>
