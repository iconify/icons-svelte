<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yw46kabsy.css';
import '../../css/u/u2x69wb5f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yw46kabsy"/><path class="u2x69wb5f"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:search-contrast" {...props}></Icon>
