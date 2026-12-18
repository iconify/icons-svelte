<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cu3y7oyyc.css';
import '../../css/e/elvgm9e2m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cu3y7oyyc"/><path class="elvgm9e2m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:piechart-01-contrast" {...props}></Icon>
