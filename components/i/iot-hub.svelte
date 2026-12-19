<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jqhg5ob7j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jqhg5ob7j"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:iot-hub" {...props}></Icon>
