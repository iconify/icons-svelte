<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ij0_bqx7n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ij0_bqx7n"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:diamond-circle-vert-line" {...props}></Icon>
