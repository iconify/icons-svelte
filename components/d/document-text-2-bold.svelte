<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/esbyap29m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="esbyap29m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:document-text-2-bold" {...props}></Icon>
