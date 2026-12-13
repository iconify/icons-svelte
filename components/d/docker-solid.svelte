<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/c_lo5bhke.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="c_lo5bhke"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:docker-solid" {...props}></Icon>
