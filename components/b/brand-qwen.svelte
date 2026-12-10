<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/h97st8bpf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="h97st8bpf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:brand-qwen" {...props}></Icon>
