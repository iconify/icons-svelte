<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/q_9agf84j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="q_9agf84j"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:select-dashed" {...props}></Icon>
