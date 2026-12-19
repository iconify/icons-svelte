<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yxo8qk9wb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yxo8qk9wb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:personalcard-bold" {...props}></Icon>
