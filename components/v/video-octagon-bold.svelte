<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/untineb7m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="untineb7m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:video-octagon-bold" {...props}></Icon>
