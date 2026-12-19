<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/t5z5qgbmw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="t5z5qgbmw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:activity-bold" {...props}></Icon>
