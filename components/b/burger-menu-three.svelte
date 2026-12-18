<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j3l4yv3ig.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="j3l4yv3ig"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:burger-menu-three" {...props}></Icon>
