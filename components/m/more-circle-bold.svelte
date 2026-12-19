<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cjai2lb-t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cjai2lb-t"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:more-circle-bold" {...props}></Icon>
