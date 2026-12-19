<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f2_0yu6qp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="f2_0yu6qp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-square-letter-e" {...props}></Icon>
