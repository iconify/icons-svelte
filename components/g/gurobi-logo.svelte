<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tw4bw8x2b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tw4bw8x2b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:gurobi-logo" {...props}></Icon>
