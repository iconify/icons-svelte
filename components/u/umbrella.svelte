<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/inb18w2ey.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="inb18w2ey"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:umbrella" {...props}></Icon>
