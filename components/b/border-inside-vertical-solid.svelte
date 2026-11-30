<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/ed2tqqbai.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ed2tqqbai"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:border-inside-vertical-solid" {...props}></Icon>
