<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zev6dhjpf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zev6dhjpf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:loader-circle" {...props}></Icon>
