<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zp43zb1wy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="primary zp43zb1wy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:huggingface-duotone" {...props}></Icon>
