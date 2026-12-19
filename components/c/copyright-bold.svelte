<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ftrg8xuzw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ftrg8xuzw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:copyright-bold" {...props}></Icon>
