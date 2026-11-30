<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/t1riu1b_i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="t1riu1b_i"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="esoteric:angle-imum-coeli" {...props}></Icon>
