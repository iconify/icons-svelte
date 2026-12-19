<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mbuf-9hri.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mbuf-9hri"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-align-vert-bc" {...props}></Icon>
