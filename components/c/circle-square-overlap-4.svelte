<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xydhfxwyq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xydhfxwyq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-square-overlap-4" {...props}></Icon>
