<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fdz5i1b5p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fdz5i1b5p"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:chevron-big-left-solid" {...props}></Icon>
