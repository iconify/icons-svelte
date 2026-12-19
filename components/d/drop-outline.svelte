<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/voj8cbqqc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="voj8cbqqc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:drop-outline" {...props}></Icon>
