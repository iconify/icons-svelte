<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/g9plhpbwl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="g9plhpbwl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chart-waterfall-no-axes" {...props}></Icon>
