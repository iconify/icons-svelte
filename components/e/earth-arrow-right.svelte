<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pku8rzbun.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pku8rzbun"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:earth-arrow-right" {...props}></Icon>
