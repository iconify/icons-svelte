<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qy4pgrrvq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qy4pgrrvq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:navigation-arrow" {...props}></Icon>
