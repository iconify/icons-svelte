<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lr7nknvqp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lr7nknvqp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:laptop" {...props}></Icon>
