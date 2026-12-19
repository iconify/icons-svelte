<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/k355571oq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="k355571oq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:medal-ribbons" {...props}></Icon>
