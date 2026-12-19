<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/i57kx5bqp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="i57kx5bqp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:shape-teardrop" {...props}></Icon>
