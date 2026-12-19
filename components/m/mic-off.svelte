<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/p5ypo9bgk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="p5ypo9bgk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:mic-off" {...props}></Icon>
