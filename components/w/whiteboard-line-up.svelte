<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pcg0_nb3n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pcg0_nb3n"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:whiteboard-line-up" {...props}></Icon>
