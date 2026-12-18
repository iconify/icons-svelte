<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o5xo1_fcp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o5xo1_fcp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:recommendation" {...props}></Icon>
