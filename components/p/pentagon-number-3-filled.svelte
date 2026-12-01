<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yrapkjboy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yrapkjboy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:pentagon-number-3-filled" {...props}></Icon>
