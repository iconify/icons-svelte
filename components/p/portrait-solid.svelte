<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bn3sltbuz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bn3sltbuz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:portrait-solid" {...props}></Icon>
