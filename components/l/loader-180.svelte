<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tfkvcwbgh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tfkvcwbgh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:loader-180" {...props}></Icon>
