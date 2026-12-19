<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/m3qu4lb3w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="m3qu4lb3w"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:music" {...props}></Icon>
