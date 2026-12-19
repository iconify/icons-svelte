<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dedby3b4j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dedby3b4j"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:stairs-up-solid" {...props}></Icon>
