<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qd1w1ccjq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qd1w1ccjq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-music-pencil-simple" {...props}></Icon>
