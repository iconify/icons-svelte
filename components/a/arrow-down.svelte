<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pnd71l6wh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pnd71l6wh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:arrow-down" {...props}></Icon>
