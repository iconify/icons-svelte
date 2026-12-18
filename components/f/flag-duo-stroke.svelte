<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/t3lj7_byc.css';
import '../../css/u/uad_w6bff.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="t3lj7_byc"/><path class="uad_w6bff"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:flag-duo-stroke" {...props}></Icon>
