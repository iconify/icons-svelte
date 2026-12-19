<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/k45ag79qc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="k45ag79qc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-chevron-line-right" {...props}></Icon>
