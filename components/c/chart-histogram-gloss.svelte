<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n4fqk_b6o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="n4fqk_b6o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:chart-histogram-gloss" {...props}></Icon>
