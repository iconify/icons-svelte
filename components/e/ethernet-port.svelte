<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vr2588d6f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vr2588d6f"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:ethernet-port" {...props}></Icon>
