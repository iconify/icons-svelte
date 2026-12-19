<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hxal45klr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hxal45klr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:copy" {...props}></Icon>
