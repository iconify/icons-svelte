<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pwyq4u11y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pwyq4u11y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chart-pie-2" {...props}></Icon>
