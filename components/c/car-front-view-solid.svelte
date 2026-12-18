<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jolq3zbjp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="jolq3zbjp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:car-front-view-solid" {...props}></Icon>
