<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dhdj1qb9o.css';
import '../../css/v/vdbs11b7b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dhdj1qb9o"/><path class="vdbs11b7b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:bulb-on-contrast" {...props}></Icon>
