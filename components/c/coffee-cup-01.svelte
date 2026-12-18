<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mbx8bbcdc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mbx8bbcdc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:coffee-cup-01" {...props}></Icon>
