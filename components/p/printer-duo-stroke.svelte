<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/m1hqibbil.css';
import '../../css/u/ucxbq73sg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="m1hqibbil"/><path class="ucxbq73sg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:printer-duo-stroke" {...props}></Icon>
