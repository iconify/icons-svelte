<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/igimg0bzk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="igimg0bzk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:disc" {...props}></Icon>
