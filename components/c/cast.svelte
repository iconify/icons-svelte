<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/i45wgbw3s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="i45wgbw3s"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:cast" {...props}></Icon>
