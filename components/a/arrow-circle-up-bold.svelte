<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/si2oh57xa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="si2oh57xa"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:arrow-circle-up-bold" {...props}></Icon>
