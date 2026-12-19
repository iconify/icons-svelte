<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/am7rrocob.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="am7rrocob"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:archive-minus-bold" {...props}></Icon>
