<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/z9_751dzf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="z9_751dzf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:picture-in-picture-exit" {...props}></Icon>
