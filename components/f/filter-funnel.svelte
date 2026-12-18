<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o3iqmwb7m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o3iqmwb7m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:filter-funnel" {...props}></Icon>
