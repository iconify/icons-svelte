<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nbr9v7hpm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nbr9v7hpm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:star" {...props}></Icon>
