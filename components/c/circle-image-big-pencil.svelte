<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zfx6j51zc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zfx6j51zc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-image-big-pencil" {...props}></Icon>
