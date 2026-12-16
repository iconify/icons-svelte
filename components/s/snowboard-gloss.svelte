<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hq50c9upk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hq50c9upk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:snowboard-gloss" {...props}></Icon>
