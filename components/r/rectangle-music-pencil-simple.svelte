<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/ojvoksbvx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ojvoksbvx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:rectangle-music-pencil-simple" {...props}></Icon>
