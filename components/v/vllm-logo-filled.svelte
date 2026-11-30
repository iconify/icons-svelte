<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nprxf6b2x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nprxf6b2x"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:vllm-logo-filled" {...props}></Icon>
