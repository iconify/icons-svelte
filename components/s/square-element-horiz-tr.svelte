<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/k8k_lokci.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="k8k_lokci"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-element-horiz-tr" {...props}></Icon>
