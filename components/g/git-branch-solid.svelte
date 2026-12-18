<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/up9cn2bxp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="up9cn2bxp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:git-branch-solid" {...props}></Icon>
