<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/q8vjiub2o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="q8vjiub2o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:camera-off" {...props}></Icon>
