<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/t_fp56b5q.css';
import '../../css/e/edjo-zvpd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="t_fp56b5q"/><path class="edjo-zvpd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:camera" {...props}></Icon>
