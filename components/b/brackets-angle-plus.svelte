<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s8kp4hb9f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="s8kp4hb9f"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:brackets-angle-plus" {...props}></Icon>
