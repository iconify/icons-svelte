<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xl93-fbwq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xl93-fbwq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:play-circle-bold" {...props}></Icon>
