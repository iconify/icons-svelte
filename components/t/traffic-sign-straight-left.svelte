<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n0sy8hbeq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="n0sy8hbeq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:traffic-sign-straight-left" {...props}></Icon>
