<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cabl_qbth.css';
import '../../css/l/l5q2_tnoc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cabl_qbth"/><path class="l5q2_tnoc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:dribbble-contrast" {...props}></Icon>
