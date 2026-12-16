<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jb1cobc2c.css';
import '../../css/m/m7m5_dncg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="jb1cobc2c"/><path class="m7m5_dncg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:gunkly" {...props}></Icon>
