<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hfwxm2obg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hfwxm2obg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:list-pen-solid" {...props}></Icon>
