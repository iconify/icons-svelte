<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mko4882fh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mko4882fh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:moon-stars" {...props}></Icon>
